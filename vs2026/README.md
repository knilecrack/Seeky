# SeekyVS — Visual Studio 2026 port spike

Spike port of the [Seeky](../README.md) VS Code extension to Visual Studio 2026, built with the
**VisualStudio.Extensibility (out-of-proc) SDK**.

**Status: VERIFIED WORKING on VS 2026 (Insiders), experimental instance.** The extension loads,
the command opens a Win32+WebView2 modal, and two-way messaging between the page and the managed
host is proven end-to-end. Since then the dummy echo was replaced with the real stack: **native
fff-c FFI search backend (incl. fuzzy grep + frecency) + Telescope-style UI** (find files / live
grep, preview pane, open-in-VS at the match line). The new stack builds clean; its F5
verification is pending — see "How to run".

## Architecture (chosen path)

**Own-process raw Win32 window + WebView2 Core (no WPF/WinForms).** The VisualStudio.Extensibility
extension runs in its own .NET process (`ServiceHub.Host.Extensibility.x64`), but that host runs
on plain `Microsoft.NETCore.App` — WPF and WinForms cannot load there (see "Why not WPF" below).
`Microsoft.Web.WebView2.Core` has no such dependency:
`CoreWebView2Environment.CreateCoreWebView2ControllerAsync(IntPtr hwnd)` hosts the browser on any
HWND. So `SeekyModalWindowManager`:

- Runs a dedicated STA thread with a **classic Win32 message loop**
  (`GetMessage`/`TranslateMessage`/`DispatchMessage` P/Invoke) plus a `ConcurrentQueue<Action>`
  work queue drained on `WM_APP`; `ShowAsync` enqueues work and wakes the loop with
  `PostThreadMessage`. A minimal `SynchronizationContext` on that thread posts continuations to
  the queue, so WebView2's async APIs resume on the UI thread (never `.Result`-block them — that
  deadlocks a single-threaded message loop).
- Creates the window with `RegisterClassEx` + `CreateWindowEx` (`WS_POPUP | WS_VISIBLE`,
  `WS_EX_TOPMOST`, ~860x520, dark class background brush), centered over the devenv main window
  (foreground-window devenv preferred, then first devenv, then primary-screen center), passing
  the devenv HWND as owner. No chrome — WebView2 covers the whole client area.
- Then: `CoreWebView2Environment.CreateAsync(userDataFolder: %LOCALAPPDATA%\SeekyVS\UserData)` →
  `CreateCoreWebView2ControllerAsync(hwnd)` → `controller.Bounds` = client rect (updated on
  `WM_SIZE`), `IsVisible = true` → `SetVirtualHostNameToFolderMapping("seeky.vs", <deployed WebUI
  folder>, Allow)` → `WebMessageReceived` dispatch (`search` → native fff via `FffNativeClient`;
  `preview` → capped file read; `open` → open the document in VS at the match line, then destroy
  the window; `close` → destroy the window) → navigate to `https://seeky.vs/index.html`.
- Lifecycle: singleton HWND; `WM_DESTROY` closes/disposes the controller and clears state so the
  command recreates the window next time; the message loop runs for the extension lifetime. Every
  step is logged (`SeekyLog`); any exception is logged with full stack **and** shown in a topmost
  Win32 `MessageBox` — failures are never silent.

The "Seeky: Open Search" command (Tools menu) triggers all this and otherwise just activates the
already-open window.

### Why not WPF in the extension host (ruled out — test result)

The previous attempt created a WPF `Window` on an own-process STA thread. The instrumented F5
test showed: the extension loads fine in host process `ServiceHub.Host.Extensibility.x64`, the
command fires, the STA UI thread starts — then `new SeekyModalWindow()` throws
`System.IO.FileNotFoundException: Could not load file or assembly 'System.Windows.Extensions,
Version=8.0.0.0'` from inside `PresentationFramework` (`SystemResources.LoadThemedDictionary`).
The out-of-proc extension host runs on plain `Microsoft.NETCore.App` and cannot resolve the full
WindowsDesktop shared framework — **WPF (and WinForms) are unusable in this host**. (The WPF
fallback error window died the same way, which is why nothing was visible.) Shipping framework
assemblies or editing runtimeconfig was considered and rejected as whack-a-mole; the Win32-HWND
route above needs no desktop framework at all.

### Why not Remote UI (ruled out — test results)

The first spike attempt used a VisualStudio.Extensibility **ToolWindow** with Remote UI XAML
embedding `<wv2:WebView2>`. Tested on a real VS 2026 machine:

1. XAML with `wv2:WebView2` **and** `wv2core:CoreWebView2CreationProperties` failed with
   `XamlParseException: Cannot create unknown type '{clr-namespace:Microsoft.Web.WebView2.Core;assembly=Microsoft.Web.WebView2.Core}CoreWebView2CreationProperties'`
   — the VS-process XAML parser cannot resolve the WebView2 **Core** assembly.
2. Removing CreationProperties (bare `<wv2:WebView2 Source="…">`): **no exception — the XAML
   parsed and the tool window opened, but the WebView2 content was blank**. Diagnosis: the WPF
   assembly resolves, but the control cannot initialize because its default user-data folder
   would be created next to `devenv.exe` (not writable), and from an out-of-proc extension there
   is no way to configure the WebView2 environment inside the VS process.

Conclusion: **Remote UI + WebView2 is a dead end for Seeky.** The tool window classes
(`SeekyToolWindow`, `SeekyToolWindowContent`, `SeekyToolWindowCommand`'s old body) are kept in
the codebase as documentation of the experiment; the command no longer opens the tool window.

## Pitfalls found (and fixes)

Everything below was hit on real hardware while getting WebView2 to work inside a
VisualStudio.Extensibility out-of-proc extension. Written up for anyone else attempting the
same — these failures are all silent or cryptic without instrumentation.

**Dead ends (architectural):**

1. **Remote UI XAML cannot host a usable WebView2.** Tool-window content is parsed and
   instantiated *inside devenv.exe*. Referencing `Microsoft.Web.WebView2.Core` types (e.g.
   `CoreWebView2CreationProperties`) fails with
   `XamlParseException: Cannot create unknown type '{clr-namespace:Microsoft.Web.WebView2.Core;assembly=Microsoft.Web.WebView2.Core}…'`
   — only `Microsoft.Web.WebView2.Wpf` resolves there. With a bare `<wv2:WebView2 Source="…">`
   the XAML parses and the tool window opens, but the control stays **blank**: it cannot
   initialize because its default user-data folder would be created next to `devenv.exe` (not
   writable), and an out-of-proc extension has no way to configure the WebView2 environment in
   the VS process.
2. **WPF (and WinForms) cannot load in the out-of-proc extension host.** The extension runs in
   `ServiceHub.Host.Extensibility.x64` on plain `Microsoft.NETCore.App`. The first WPF type
   throws `System.IO.FileNotFoundException: Could not load file or assembly
   'System.Windows.Extensions, Version=8.0.0.0'` from inside `PresentationFramework`
   (`SystemResources.LoadThemedDictionary`) — the WindowsDesktop shared framework is not
   resolvable there. Don't fight this by shipping framework assemblies or editing runtimeconfig;
   host WebView2 Core directly on a raw HWND instead (that's what this spike does).

**Bugs in the Win32 implementation (all fixed in code):**

3. **`RegisterClassEx` needs `CharSet.Unicode` in the DllImport.** The `WNDCLASSEX` struct was
   marshaled Unicode (`StructLayout(CharSet = CharSet.Unicode)`) but the `RegisterClassEx` import
   lacked the charset, so the class registered under a garbage name and `CreateWindowEx` failed
   with win32 error **1407 (ERROR_CANNOT_FIND_WND_CLASS)**. Symptom: message box "CreateWindowEx
   failed" right after a successful-looking register step.
4. **`WebView2Loader.dll` is not probed from the extension's `runtimes/` layout.** The
   NuGet-copied `runtimes/win-<arch>/native/WebView2Loader.dll` layout works for normal apps, but
   the ServiceHub extension host doesn't probe it → `DllNotFoundException: WebView2Loader`.
   Fix: `NativeLibrary.SetDllImportResolver` on the `Microsoft.Web.WebView2.Core` assembly,
   resolving the loader to the absolute path inside the deployed extension dir (under
   `%LOCALAPPDATA%\Microsoft\VisualStudio\18.0_*Exp\VSExtensions\knilecrack\Seeky\<version>\`).
5. **`AppContext.BaseDirectory` is NOT the extension folder.** In the ServiceHub host it points at
   Microsoft's host directory, so building the WebUI path from it made
   `SetVirtualHostNameToFolderMapping` throw `DirectoryNotFoundException`. Fix: anchor all
   extension-relative paths at `typeof(...).Assembly.Location`. Related cleanup: the WebView2
   user-data folder is now `%LOCALAPPDATA%\SeekyVS\UserData` — the runtime creates its `EBWebView`
   data dir inside whatever UDF it gets, and it was polluting the folder next to the log file.
6. **Roslyn/`MSBuildWorkspace` in the out-of-proc host: abandoned.** A symbols mode hit three
   packaging failures in a row; the last was an MSBuild `TypeInitializationException` inside
   Roslyn's BuildHost — our compile-time Microsoft.Build 17.14 vs the locator-registered VS 2026
   MSBuild 18.x. Not worth fighting. The shipped Symbols mode classifies declarations on the C#
   side instead (`SymbolClassifier`); see "Symbol search: why not Roslyn/LSP" below.
7. **fff's `page_limit` counts FILES SEARCHED, not matches.** `GrepAsync` passed its
   `maxResults` (100) straight through as `page_limit`, so live grep searched only the first 100
   files of the workspace and reported the truncated result as complete — invisible on this repo
   (51 content-indexed files), silently wrong on any real solution. fff reports where to resume in
   `next_file_offset`; `GrepAsync`/`GrepPageAsync` now page until enough matches or the files run
   out. Note the page also stops on an internal match cap (~600), so pages advance by as few as
   6 files: a full msbuild sweep is 130 pages.
8. **Extensibility RPC deadlocks the custom UI thread (the "installed build hangs" bug).** The
   symptom: first search never returns, then the popup never re-shows, while Esc/WebView2 events
   keep working. `dotnet-stack report -p <host pid>` (run elevated — the host inherits VS's
   elevation) caught the pump thread here:
   `DrainWorkQueue → HandleSearchAsync → extensibility.Editor() → AsyncLazy.GetValue →
   Task.InternalWait` — the SDK lazy-creates the editor host service with sync-over-async, and
   the host's main thread was itself blocked, forming a cycle. **Rule: no extensibility RPC on
   the pump thread.** Searches, workspace refresh, and history run via `Task.Run`; all page
   posts are marshaled back through the pump's work queue (`PostJson`). The pump/fff watchdogs
   (heartbeat + 5s native-call hang detector) stay in the build to localize any future stall.
9. **An install-scoped copy silently shadows F5 (the "my changes do nothing" bug).** Symptom: F5
   builds, deploys and launches, but the running extension is the previous build — breakpoints do
   not bind and edits have no effect, with no error anywhere. Cause: a copy in
   `<VS install>\Common7\IDE\VSExtensions` loads into *every* hive and outranks the one F5
   registers in `…Exp`. **Double-clicking the VSIX puts it there** — the shell routes `.vsix` to
   the elevated VS Setup engine, which installs it as a `Component.SeekyVS.…` setup package (see
   "Installing"). Use `deploy.ps1`, which is hive-scoped and coexists with F5, and which aborts if
   it finds an install-scoped copy of this extension.

## What was built and verified

- `SeekyVS.slnx` + `SeekyVS/SeekyVS.csproj` — `net10.0-windows10.0.19041.0` (C# 14; VS 2026
  ships net10 extension hosts), **no `UseWPF`** (deliberate — see "Why not WPF"),
  `AllowUnsafeBlocks` for `LibraryImport`, referencing
  `Microsoft.VisualStudio.Extensibility.Sdk` **17.14.40608** (+ matching `.Build`) and
  `Microsoft.Web.WebView2` **1.0.4078.44** (only the Core assembly is used; the Wpf/WinForms
  DLLs ship inertly in the VSIX and are never loaded).
- `SeekyVSExtension.cs` — extension entrypoint; metadata id `SeekyVS.3f6b2d8a-…`, display name "Seeky".
- `SeekyFindFilesCommand.cs` / `SeekyLiveGrepCommand.cs` / `SeekySymbolsCommand.cs` /
  `SeekyGrepWordCommand.cs` — "Seeky: Find Files" (Ctrl+Shift+Alt+O) / "Seeky: Live Grep"
  (Ctrl+Shift+Alt+I) / "Seeky: Symbols" (Ctrl+Shift+Alt+,) / "Seeky: Grep Word Under Cursor"
  (Ctrl+Shift+Alt+G), Tools menu → `SeekyModalWindowManager.ShowAsync(Extensibility, context,
  mode, initialQuery)`. `SeekySearchCurrentFileCommand.cs` — "Seeky: Search Current File"
  (Ctrl+Shift+Alt+F) opens the same popup in `buffer` mode. `SeekyResumeCommand.cs` — "Seeky:
  Resume Last Search" (Ctrl+Shift+Alt+W) re-shows the popup exactly as it was left (mode, query,
  rows, selection, scroll): `ShowAsync(…, "resume")` skips the `reset`/`setMode` posts, and the
  page — only ever hidden between uses — still holds everything.
- `RecentFiles.cs` / `RecentFilesListener.cs` — what Find Files lists on an **empty prompt**:
  most-recently-used files, the active document left off so the top row is the previous file.
  fff can't supply this — its access frecency is only fed by `track_access`, which the C API
  doesn't export, so every access score is 0 from VS. Fed by Seeky picks, every document VS opens
  (`ITextViewOpenClosedListener`), and the active document when Find Files opens (the SDK has no
  tab-switch event). One global list in `%LOCALAPPDATA%\SeekyVS\recent.json`, filtered to the
  workspace on read.
- `BufferSearch.cs` — the Current File (`buffer`) mode: Live Grep's plain / regex / fuzzy
  matching run in-process over the active editor's lines (so unsaved edits are searched too;
  fff only sees disk). Plain/regex are smart-case and return hits in line order, fuzzy uses
  `FuzzyMatcher` best-first. The document is read once per popup via the command's client
  context (on the thread pool — editor RPC deadlocks the pump) and cached until the next show.
  (The original `SeekyToolWindowCommand` opened the dead-end Remote UI tool window; see git
  history.)
- `EditorWord.cs` — the term Grep Word Under Cursor searches for: the editor selection if there is
  one, else the identifier spanning the caret (`Selection.InsertionPosition` →
  `GetContainingLine()` → expand over letters/digits/underscore). Caret on whitespace yields
  nothing and the popup opens with an empty prompt, matching VS's own Ctrl+F3.
- `SeekyState.cs` — popup state that outlives a close (font size, grep sub-mode, defs filter,
  window size, theme). Layered: `<workspace>\.vs\seeky\state.json` over
  `%LOCALAPPDATA%\SeekyVS\settings.json` over built-in defaults. Written on hide, merged into the
  target file so hand-edited keys (`fontFamily`, `opacity`) survive. The theme is global: read
  from and written to `settings.json` only.
- `SeekyModalWindowManager.cs` — the whole modal window: dedicated STA thread with a Win32 message
  loop + work queue + minimal `SynchronizationContext`; `RegisterClassEx`/`CreateWindowEx` window;
  WebView2 Core controller on the HWND (env, bounds on `WM_SIZE`, virtual host mapping anchored at
  the extension assembly location, `NativeLibrary.SetDllImportResolver` for `WebView2Loader.dll`,
  two-way messaging); devenv owner/centering; `MessageBox` error surfacing. Also the webview
  message dispatch: `search` → native fff query (stale results discarded via a generation
  counter), `preview` → capped file read, `open` → `fff_track_query` (frecency) +
  `OpenTextDocumentAsync` with caret on the match line (0-based
  `RpcContracts.Utilities.Range`), workspace resolution via
  `Workspaces().QuerySolutionAsync` with active-document fallback.
- `FffNativeClient.cs` — the search backend over the native fff C FFI (`Tools/fff_c.dll`):
  `LibraryImport` P/Invoke against `fff.h`, accessor-based result reads, strict
  free-exactly-once discipline for `FffResult` envelopes and payloads, one instance per
  workspace (`fff_restart_index` on change), `fff_wait_for_scan` with progress status,
  frecency LMDB under `<workspace>/.vs/seeky/`, `fff_track_query` on open. Replaces the deleted
  `FffMcpClient.cs` (MCP stdio sidecar).
- `SymbolClassifier.cs` / `SymbolIndex.cs` / `FuzzyMatcher.cs` — the **Symbols** picker.
  `SymbolClassifier` decides whether one source line declares a symbol and extracts its kind and
  name (C#/VB/C++/TS/JS/Python/Rust/Go; the C-family rule is gated on a leading modifier, which is
  what keeps call sites out). `SymbolIndex` sweeps the workspace once with a paged regex grep over
  declaration-shaped lines, classifies the results, caches them per workspace, and fuzzy-filters
  in-process per keystroke — a stale index is served immediately while it re-sweeps behind it.
  `FuzzyMatcher` ranks names camel-hump-first (`shwcr` → `ShowCoreAsync`); its boundary-preferring
  pass is greedy, so a failed pass retries plain left-to-right, which is complete for subsequence
  detection (without that, `targetresult` did not match `TargetResult`).
- `Tools/fff_c.dll` — the native fff search library (sha256-verified, shipped in the VSIX as
  content next to the extension assembly).
- `SeekyLog.cs` — thread-safe file logger (`%LOCALAPPDATA%\SeekyVS\seekyvs.log`); every step of
  the extension/command/window/WebView2/fff path is logged, plus `AppDomain.UnhandledException`
  and `TaskScheduler.UnobservedTaskException`. See "Troubleshooting / diagnostics" below.
- `RemoteControlServer.cs` — named-pipe remote control (`\\.\pipe\seekyvs-<devenvPid>`) so
  in-proc extensions (NeoVS) can show the picker: out-of-proc commands never surface in
  `DTE.Commands`. DI singleton started at command activation; one `mode|query` line per
  request. See "Remote control (NeoVS integration)".
- `SeekyToolWindow.cs` / `SeekyToolWindowContent.cs` / `.xaml` — **dead-end Remote UI experiment,
  kept for documentation only** (see above).
- `WebUI/index.html` — **Telescope-style search UI** (plain JS/CSS, no build step): prompt row
  (`Find Files (fuzzy)> ` / `Live Grep (fuzzy)> ` / `Current File (fuzzy)> ` / `Symbols> ` /
  `Git Modified> ` / `Files & Folders> `) at the bottom,
  results left + preview pane right (~50/50), status line above the prompt. Modes cycle with
  **Tab** or **Ctrl+G** (back with **Shift+Tab** / **Ctrl+Shift+G**): files → grep → current file → symbols → git → files & folders. Current
  File behaves like Live Grep scoped to the active document (same rows, Ctrl+R sub-modes and
  Ctrl+D filter). Files & Folders is one fuzzy list over both (`fff_search_mixed`). A Find Files
  or Files & Folders query ending in `:line[:col]` (`SeekyModalWindowManager.cs:1052:9`) opens
  the pick at that position — fff parses the suffix off the fuzzy text and returns it on the
  result header. Symbols is the only mode that searches on an empty query — it lists the workspace's symbols, so the picker is useful before the first
  keystroke; its rows render `kind  Name  path:line` with the fuzzy highlight on the **name**
  (`nameRanges`), not the source line. Other keys: **Ctrl+R** cycles grep sub-mode
  plain → regex → **fuzzy** (default — fff's signature mode) → **any** (`TODO|FIXME *.cs`:
  lines matching any `|`-separated literal, via `fff_multi_grep`); in Find Files it cycles
  **fuzzy** (default, `fff_search`) → **plain** (the query as a literal piece of the path, smart
  case) → **glob** (`fff_glob`, `**/*Test*.cs`), saved per solution like the grep sub-mode. **Ctrl+D** toggles a
  definitions-only filter on grep results (shown with a `def` badge; Live Grep filters the whole
  workspace, not just the first hundred matches), **Ctrl+F** on a Find Files / Files & Folders / Git Modified row switches to Live
  Grep scoped to it (`folder/ ` or `**/path/file.cs ` — v0.10.1 ignores a bare file path as a grep
  constraint but honours the glob), **Ctrl+T** cycles the colour theme (see "Settings file"),
  **↑/↓** (and
  **Ctrl+J/K**, **Ctrl+N/P** readline-style) move — and **↑ in an empty prompt with no results listed cycles past
  queries** (fff's history LMDB, populated by frecency picks), **Enter** opens at the match
  line (directories open in Windows Explorer), **Esc** closes; search is debounced 150ms;
  selection drives the preview. Result rows carry git-status badges (`M`, `??`) from fff;
  binary files show a "no preview" note instead of being read; directory previews list the
  folder's entries. All workspace text enters the DOM via `textContent` only (never
  `innerHTML`) — same hard rule as the VS Code Seeky. Keeps the `acquireVsCodeApi()` shim
  comment for the future `media/main.js` reuse.
- `global.json` pins .NET SDK 10.0.302 (stable; preview SDKs are installed on this machine).

**Verified:** `dotnet build` from `vs2026/` succeeds with **0 warnings, 0 errors**, producing
`SeekyVS.vsix`. The VSIX was inspected: it contains `WebUI/index.html` and all WebView2 assemblies
(`Microsoft.Web.WebView2.{Core,Wpf,WinForms}.dll` + native `WebView2Loader.dll` for
x64/arm64/x86). The `extension.vsixmanifest` targets `[17.14,)` — per
[Microsoft's VS 2026 compatibility announcement](https://devblogs.microsoft.com/visualstudio/modernizing-visual-studio-extension-compatibility-effortless-migration-for-extension-developers-and-users/),
"Visual Studio 2026 supports API version 17.x, and we determine API compatibility using only the
lower bound", so this package targets VS 2026 without an 18.x SDK.

**Verified working on real hardware (VS 2026 Insiders, experimental instance):** the full healthy
log sequence was observed — extension loads in `ServiceHub.Host.Extensibility.x64` → command → UI
thread → window created → WebView2 loader resolver → environment → controller → WebUI mapped →
navigated → `WebMessageReceived: search` per keystroke → dummy results rendered in the page →
`close` on double-Esc → `WM_DESTROY` cleanup. **Two-way messaging is proven.** Getting there took
three bug fixes — see "Pitfalls found (and fixes)". The fff-c backend + Telescope UI added
after that run builds clean but is **pending its own F5 verification** — see "How to run".

## Backend: native fff-c FFI (current)

The search backend is the **native fff C FFI library** (`Tools/fff_c.dll`, from
[dmtrKovalenko/fff](https://github.com/dmtrKovalenko/fff) release v0.12.1, asset
`c-lib-x86_64-pc-windows-msvc.dll`, sha256-verified — the same Rust engine that powers the VS
Code Seeky via `@ff-labs/fff-node`). It replaced the earlier fff-mcp stdio sidecar (MCP server,
deleted — its probe scripts `vs2026/probe-fff-mcp*.mjs` remain as historical dev tools). Going
native removes the child process, the JSON-RPC layer, and the text-result parsing, and unlocks
fff's signature **fuzzy grep** mode plus frecency learning. `FffNativeClient` implements it:

- **Interop**: C# `LibraryImport` source-generated P/Invoke (UTF-8 string marshaling) against
  [`fff.h`](https://raw.githubusercontent.com/dmtrKovalenko/fff/main/crates/fff-c/include/fff.h).
  Every function returns a heap `FffResult*` envelope — freed with `fff_free_result`; the
  payload (`handle`) is freed separately per type (`fff_free_search_result`,
  `fff_free_grep_result`, `fff_free_scan_progress`, `fff_destroy`). All fields are pulled
  through the accessor functions (no struct marshaling except the tiny blittable
  `FffCreateOptions`/`FffScanProgress`). All native calls are serialized through one lock.
- **Loading**: the extension host doesn't probe the extension folder, so
  `NativeLibrary.SetDllImportResolver` resolves `fff_c.dll` from the deployed extension dir
  (same pattern as the WebView2Loader resolver — see "Pitfalls").
- **Lifecycle**: `fff_create_instance_with` (versioned `FffCreateOptions`, `watch=true`,
  content indexing on, engine log at `%LOCALAPPDATA%\SeekyVS\fff.log`) once per workspace;
  workspace changes call `fff_restart_index`; `fff_destroy` on extension unload. Initial scan
  via `fff_wait_for_scan` (with `fff_get_scan_progress` progress into the status line), replacing
  the MCP warmup polling.
- **Frecency**: LMDB paths at `<workspace>/.vs/seeky/{frecency.db,history.db}`; `fff_track_query`
  is called on every open (frecency learning improves file ranking over time).
- **Search**: `fff_search` for fuzzy files; `fff_live_grep` for content with native modes
  **0 = plain (true literal SIMD), 1 = regex, 2 = fuzzy** — the query is passed raw; fff parses
  `*.cs pattern`-style constraints itself. (The MCP build needed manual regex-escaping for plain
  mode; native mode 0 made that code unnecessary and it was deleted.)
- **Git integration**: file/grep items carry fff's `git_status` (rendered as row badges);
  `fff_refresh_git_status` runs on every popup show. "Git Modified" mode lists/searches only
  files with a non-empty status — the normal fuzzy search filtered client-side, with an
  `fff_glob '*'` fallback for the empty query (all modified files, ranked by frecency).
- **Definitions**: a line is a definition when either `SymbolClassifier` (C# side) or fff's
  `is_definition` bit says so — declaration lines get a `def` badge and pass the **Ctrl+D**
  definitions-only filter. Neither covers the other: fff (v0.12) marks the line that declares the
  name that matched and knows languages `SymbolClassifier` has no rule for (Lua), but no C#
  property or field; `SymbolClassifier` knows those. That is also why fff's own definition-only
  mode (`classify_definitions` 2) is not used: Ctrl+D in Live Grep sends `defsOnly` with the
  search and `FffNativeClient.GrepAsync` drops the other lines itself, page by page, so the
  result cap counts definitions. (v0.10.1 reported the bit `false` for every match; the
  workspace symbol index still asks `SymbolClassifier` alone.)
- **Symbols**: a paged `fff_live_grep` regex sweep over declaration-shaped lines feeds
  `SymbolClassifier`; the result is cached per workspace and fuzzy-filtered in-process. Full sweep
  cost measured against the shipped DLL: **2.6s / 36 899 symbols** on msbuild (2692 indexed files,
  76 212 candidate lines), 0.55s on VsVim, 0.44s on eShop; per-keystroke filtering is ~20ms over
  37k symbols.
- **Binary guard**: items carry `is_binary`; binary files are never read for preview — the
  page shows a neutral note instead.
- **Current-file deprioritization**: file/dir searches pass VS's active document as fff's
  `current_file`, so the file you're already in ranks lower (alternate-file workflow).
- **Query history**: `fff_get_historical_query` reads past queries from the history LMDB
  (populated by `fff_track_query` picks); posted to the page on every show, cycled with ↑ in
  an empty prompt.
- **Files & Folders**: `fff_search_mixed` powers the `mixed` mode (it replaced the hidden
  `fff_search_directories` "Directories" mode). v0.10.1 exports no count or per-field accessors
  for it, so the `FffMixedSearchResult` header and `FffMixedItem` are read as structs. Folder
  previews list their entries, and opening a folder reveals it in Windows Explorer.
- **Query location**: `Foo.cs:42:9` in Find Files and Files & Folders — `FffLocation` is read
  off the `FffSearchResult` / `FffMixedSearchResult` header (no accessor in v0.10.1) and
  attached to every file row.
- **Multi-pattern grep** (`any` sub-mode): `fff_multi_grep` takes the patterns (`\n`-joined) and
  the file constraints as separate arguments, so `SplitMultiGrepQuery` moves constraint-shaped
  tokens (`*.cs`, `src/`, `./x`, `!test/`, `git:…`) to the constraints and splits the rest on `|`.
- **Match highlighting**: per-match `FffMatchRange` spans (`fff_grep_match_get_match_ranges_count`
  / `_get_match_range`) are read for grep results. They arrive as **byte offsets into the UTF-8
  line** and are converted in C# to UTF-16 char indices (re-encode the line with
  `Encoding.UTF8.GetBytes`, map each offset with `Encoding.UTF8.GetCharCount` on the prefix,
  clamp defensively) before being posted as `ranges` — the page wraps them in `.mhl` highlight
  spans in result rows and on the preview's match line. File-search results carry no ranges.
- **Workspace resolution** (unchanged): open solution's directory via
  `Workspaces().QuerySolutionAsync`, 'Open Folder' root, active document's directory; with
  neither, the UI shows "no workspace open".

### Message contract (page ↔ host)

Page → host:

```json
{ "type": "search",  "query": "foo", "mode": "grep", "grepMode": "fuzzy" }
                                                    // mode: "files" | "grep" | "buffer" | "git"
                                                    //     | "mixed" | "symbols"
                                                    // grepMode: "plain" | "regex" | "fuzzy" | "any"
                                                    // symbols is the only mode sent with an empty
                                                    //   query (it lists the workspace's symbols)
{ "type": "preview", "path": "src/a.cs", "line": 42, "binary": false }
                                                    // line optional; binary=true asks the host
                                                    // to skip reading the file
{ "type": "open",    "path": "src/a.cs", "line": 42 }          // line optional
{ "type": "close" }
```

Host → page:

```json
{ "type": "results", "items": [ { "name": "…", "path": "src/a.cs", "line": 42, "col": 7,
                                  "text": "…", "frecency": 3,
                                  "gitStatus": "M ", "isBinary": false,
                                  "isDefinition": true,
                                  "ranges": [[4, 9], [12, 16]] } ],
  "done": true, "capped": false, "duration": 12 }
                                                    // files/git mode: name=path, frecency,
                                                    //   gitStatus, isBinary
                                                    // grep mode: +line/col/text, isDefinition,
                                                    //   and `ranges`: [start,end) UTF-16 char
                                                    //   indices into `text` (may be [])
                                                    // symbols mode: name=symbol name, +kind
                                                    //   ("class"/"method"/"property"/"field"/…)
                                                    //   and `nameRanges`: [start,end) indices
                                                    //   into `name`, not `text`
{ "type": "preview", "path": "src/a.cs", "content": "…file text (capped 200KB/2000 lines)…",
  "line": 42 }                                      // line optional (null for files mode)
{ "type": "preview", "path": "src/a.dll", "binary": true }
                                                    // binary files: no content, page shows a note
{ "type": "status",  "message": "indexing…" }       // status-line text: indexing, errors, etc.
{ "type": "setQuery", "query": "…" }                // pre-fills the prompt, selects it, searches;
                                                    //   sent by Grep Word Under Cursor
{ "type": "setMode",  "mode": "files" }             // sent on show (Find Files / Live Grep /
                                                    //   Symbols commands)
{ "type": "history",  "queries": ["foo", "bar"] }   // past queries, most recent first;
                                                    // ↑ in an empty prompt cycles them
```

Stale search responses are discarded with a generation counter (new keystroke wins).

## Remote control (NeoVS integration)

> **Note:** current NeoVS builds no longer use this pipe — they **embed the Seeky core
> in-proc** (same `WebUI/index.html`, same fff backend, same symbol/fuzzy code, same
> frecency/history LMDBs and settings file). This repo is **upstream** for the shared
> files; NeoVS keeps copy-synced ports under `VSNeo_Extension/Seeky/`:
> `FffNativeClient.cs` (ported to net472 DllImport), `SymbolClassifier.cs`,
> `SymbolIndex.cs`, `FuzzyMatcher.cs`, `SeekyState.cs`, `SeekyRange.cs`, `WebUI/`.
> Keep changes to these files diff-friendly; the pipe server below stays for older
> NeoVS builds and other clients.

VisualStudio.Extensibility commands live in the out-of-proc host and **never surface in
`DTE.Commands`** (verified against a running instance), so an in-proc extension cannot
`ExecuteCommand` its way to the picker — NeoVS's `dte.ExecuteCommand` bridge cannot see
"Seeky: Find Files" at all. `RemoteControlServer.cs` is the deterministic bridge: a
named-pipe control channel, `\\.\pipe\seekyvs-<devenvPid>`, started at extension load.

- **Owner pid**: the pipe is named after the devenv that loaded the extension, found by
  walking the extension host's ancestors with `NtQueryInformationProcess` — the ServiceHub
  spawn chain ends at exactly one devenv (verified: host → devenv directly). The
  foreground/first-devenv heuristics from the popup's owner-window logic are the fallback
  when a parent is unreadable. One pipe per VS instance; a NeoVS running in that instance
  computes the same name from its own process id.
- **Startup**: registered as a DI singleton in `InitializeServices`; every command
  declares it as a constructor dependency, so it is created when the shell activates the
  commands while building the command table at startup — not on first command use.
  `Extension` itself cannot reach the `VisualStudioExtensibility` object (no such member
  in this SDK), which is why the server is a graph service and not an extension field.
- **Protocol**: one UTF-8 line per request over a long-lived connection — `mode` or
  `mode|query`, split on the first `|` (a grep query may itself contain `|`); an empty
  query behaves like none. Modes are `ShowAsync`'s whitelist (`files`, `grep`, `buffer`,
  `git`, `mixed`, `symbols`; `dirs` is still accepted as an alias for `mixed`; anything else
  falls back to `files` — `buffer` needs a client context for the active editor, so over the
  pipe it reports "no editor was active"). Each request is answered `ok` or `err <message>`. Dispatch is `SeekyModalWindowManager.ShowAsync` with a **null client
  context** (there is no command behind a pipe request) — workspace resolution then skips
  the active-document fallback and uses the solution directory.

NeoVS consumes this as `vsneo.seeky(mode, query)` in its companion script (NeoVS hands
nvim the pipe name as the `VSNEO_SEEKY_PIPE` environment variable when it spawns the
process), so a normal-mode mapping like `<leader>sf` opens this picker straight from Vim.

### Settings file

User settings live in **`%LOCALAPPDATA%\SeekyVS\settings.json`**, re-read on **every popup
show** (edit it, reopen the popup — no VS restart needed):

```json
{
  "fontFamily": "mono",
  "opacity": 92,
  "theme": "tokyo-night"
}
```

- `"fontFamily"`: `"mono"` (or missing) → `'Cascadia Code', Consolas, 'Courier New', monospace` —
  the default; `"system"` → `'Segoe UI', system-ui, sans-serif` — the Windows system UI font
  stack; any other string is used verbatim as the CSS `font-family` value, e.g.
  `{ "fontFamily": "'JetBrains Mono', 'Cascadia Code', monospace" }`. Values containing
  `;{}<>"'` or control characters are rejected (CSS-injection guard, logged) and the default is
  used.
- `"opacity"`: whole-window opacity in percent, clamped 30–100, default 100 (opaque). Applied
  via `WS_EX_LAYERED` + `SetLayeredWindowAttributes` — true per-pixel see-through isn't possible
  because WebView2 composites its own child window. The popup also requests rounded corners via
  the Windows 11 DWM corner attribute (no-op elsewhere).
- `"theme"`: `"phosphor"` (default — green CRT with scanlines and glow), `"dark"` (neutral
  black/white), `"light"`, `"tokyo-night"`, `"cyberpunk"` (neon magenta/cyan with glow), or a
  Catppuccin flavour: `"catppuccin-latte"` (light), `"catppuccin-frappe"`,
  `"catppuccin-macchiato"`, `"catppuccin-mocha"`.
  **Ctrl+T** in the popup cycles them live and writes the choice here on close. Each theme is a
  block of CSS variables on `<html data-theme="…">` in `WebUI/index.html`; adding one means a
  new block there plus the name in the page's `THEMES` list and `SeekyState.NormalizeTheme`.

If the file doesn't exist, a default `{ "fontFamily": "mono" }` is written once so the file is
discoverable. Malformed JSON is logged and ignored (defaults apply). The resolved font is
posted to the page as `{ "type": "setFont", "fontFamily": "…" }`.

## Open questions

Resolved by testing/research: WebView2 assembly resolution in the VS process (WPF resolves, Core
doesn't — and the route is dead anyway), WPF user-control hosting in tool windows (doesn't exist
in the SDK), WPF in the out-of-proc extension host (dead — WindowsDesktop framework unavailable),
raw Win32 window + WebView2 Core in the extension host (**works**), devenv owner selection and
keyboard focus (both work in the verified run: the popup centers on the experimental instance and
typing reaches the page immediately).

Remaining:

1. **Theme bridging.** The page ships its own themes (phosphor CRT by default, plus dark, light,
   tokyo-night, cyberpunk and the four Catppuccin flavours — see "Settings file") rather than VS's colors, and the popup's
   window-class border brush is swapped to match each one (`ApplyFrameColor`:
   `SetClassLongPtr(GCLP_HBRBACKGROUND)`; COLORREF is `0x00BBGGRR`). Following VS's
   actual theme instead would need the theme color APIs (`IThemingService`/`EnvironmentColors`
   equivalents in the out-of-proc SDK) pushed into the page as CSS variables — mirrors what
   `media/style.css` does with VS Code theme variables — it would fit as one more theme.
2. **Chromeless UX details.** No drag move and no *mouse* resize. Both would need `WS_THICKFRAME`
   plus `WM_NCHITTEST` handling, and the grab region is the problem: the WebView2 child covers the
   client area inset by `BorderWidth` (2px), and mouse messages over a child never reach the
   parent's hit-test — so the only grabbable strip is the 2px accent ring. Sizing is therefore
   keyboard-only (Ctrl+Shift+±/0, persisted per solution). The window inherits the host process's
   DPI awareness (likely system-aware); per-monitor V2 would need a manifest we don't control or
   `SetProcessDpiAwarenessContext` — untested on multi-DPI setups.
3. **Focus corner cases.** The verified run had focus land correctly, but `SetForegroundWindow`
   from a non-foreground process is restricted by Windows — re-show/activation when VS was not
   foreground may still flash instead of focusing. Watch for it in real use.
4. **VS 2026 runtime for extensions.** The project targets `net10.0-windows10.0.19041.0` (VS 2026
   ships net10 extension hosts; previously net8.0, which the host also loaded fine). No action
   needed unless a future VS changes the host runtime lineup.

## How to build

```bash
cd vs2026
dotnet build          # restore + build; emits SeekyVS/bin/Debug/net10.0-windows10.0.19041.0/SeekyVS.vsix
dotnet build -c Release
```

Requires only a .NET SDK (8+; repo pins 10.0.302 via `global.json`). No Visual Studio needed.

## Installing (daily use) — scope is the only thing that matters

Out-of-proc VS 2026 extensions are installed by unzipping the VSIX into a hive and registering it
with `Microsoft.VisualStudio.Extensibility.Finalizer.exe` — which is exactly what VS's own Deploy
does (watch the Output → Build pane during F5). **Where** it lands is what decides whether your
daily copy and F5 collide:

| scope | lands in | effect |
| --- | --- | --- |
| hive-scoped, main | `%LOCALAPPDATA%\…\18.0_<id>\VSExtensions` | daily use — **safe alongside F5** |
| hive-scoped, Exp | `…\18.0_<id>Exp\VSExtensions` | **F5 owns this; it wipes it** |
| install-scoped | `<VS install>\Common7\IDE\VSExtensions` | loads into **every** hive — **the trap** |

**The trap: an install-scoped copy outranks the hive-scoped one F5 registers**, so F5 deploys your
new build to the experimental hive, VS loads the per-machine copy instead, and you debug code that
is not the code you just built. There is no error anywhere — breakpoints simply behave as though
your changes never happened. Hive-scoped copies do *not* shadow each other: a main-hive install and
an F5 deploy to `…Exp` coexist fine, which is why `deploy.ps1` below is safe to leave installed.

### Double-clicking the VSIX installs it install-scoped

It **works** — but it is the trap. Double-click does not go through `VSIXInstaller`; the shell
hands `.vsix` to `VSLauncher.exe`, which routes to the **VS Setup engine**, elevated. From
`%TEMP%\dd_installer_elevated_*.log` on a real run:

```
setup.exe elevate --installPath "C:\Program Files\Microsoft Visual Studio\18\Community"
Added extension 'Component.SeekyVS.3f6b2d8a-…,version=1.6.0.0'
  to product 'Microsoft.VisualStudio.Product.Community,version=18.8.12021.73'
```

So it registers as a **VS setup component**, per-machine, unpacked into
`<VS install>\Common7\IDE\VSExtensions\<opaque-name>` (the setup engine assigns names like
`5ngh5dlq.0g0`; anything in there that is not `Microsoft` is install-scoped). `vswhere -include
packages` then lists it as `Component.SeekyVS.…`, and `deploy.ps1` refuses to run.

Double-click is therefore fine for **daily use on a machine where you are not developing Seeky**,
and wrong everywhere else. Use `deploy.ps1` instead — same result, hive-scoped, no elevation, and
it coexists with F5.

> An older note here claimed `VSIXInstaller.exe` refuses this extension type with *"Cannot install
> a VisualStudio.Extensibility extension using the install call. Must unzip and call the finalizer
> instead."* That error is real for a direct `VSIXInstaller.exe` invocation, but it is **not** what
> double-click does, and it does not mean the VSIX cannot be installed by hand. Scope, not
> installability, is the thing to reason about.

### Recovering from an install-scoped copy

Symptom: F5 deploys and launches, but your changes have no effect and breakpoints do not bind.

```powershell
# 1. Is it there?
Get-ChildItem 'C:\Program Files\Microsoft Visual Studio\18\*\Common7\IDE\VSExtensions' -Directory |
    Where-Object Name -ne 'Microsoft'
& "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe" -prerelease -all `
    -format json -include packages | ConvertFrom-Json |
    ForEach-Object { $_.packages | Where-Object id -like '*SeekyVS*' }

# 2. Remove it — elevated, VS closed. Either the VS Installer UI (Modify -> uncheck the
#    component), or the finalizer directly:
& '<VS install>\Common7\IDE\Microsoft.VisualStudio.Extensibility.Finalizer.exe' `
    --ExtensionOperations '<that opaque dir>;uninstall' --PerMachine
```

Then re-deploy hive-scoped with `deploy.ps1`.

### Use `deploy.ps1` (close all VS instances first, and do not elevate)

```powershell
cd vs2026
.\deploy.ps1                                  # build Release + install into every VS 2026 instance
.\deploy.ps1 -InstanceId cfa335b4 -NoBuild    # current build, Insiders only
.\deploy.ps1 -Uninstall                       # remove every installed version
```

or off a build, which is the same thing via MSBuild:

```bash
dotnet build SeekyVS/SeekyVS.csproj -c Release -t:Deploy
```

The `Deploy` target is deliberately **not** hooked to `AfterTargets="Build"`. F5 builds this
project too, and rewriting the main hive in the middle of a debug session is precisely the kind of
surprise this section exists to prevent.

`deploy.ps1` reads the version, publisher and display name out of the built VSIX's
`extension.vsixmanifest`, so **a version bump needs no edit anywhere** — the install path is
`VSExtensions\<Publisher>\<DisplayName>\<Version>`. It also:

- refuses to run while `devenv` is alive (the finalizer writes into hives VS has open);
- **aborts if it finds an install-scoped copy** in `<VS>\Common7\IDE\VSExtensions`, because that
  shadows F5 (see the trap above) and no deployment on top of it will behave;
- **unregisters every previously installed version**, not just the one being replaced. This is the
  step a plain re-extract cannot do: a version bump changes the directory name, so the old version
  stays registered next to the new one. `1.6.0.0` and `1.7.0.0` both live under
  `…\VSExtensions\knilecrack\Seeky\` unless the old one is explicitly uninstalled;
- prints the scope check at the end — hive-scoped populated, install-scoped empty.

### Doing it by hand

Same three moves, if you would rather not run the script. Uninstall each existing version, extract,
register:

```powershell
$instance = 'cfa335b4'                     # see: vswhere -prerelease -all -format json
$ide  = 'C:\Program Files\Microsoft Visual Studio\18\Insiders\Common7\IDE'
$root = "$env:LOCALAPPDATA\Microsoft\VisualStudio\18.0_$instance\VSExtensions\knilecrack\Seeky"
$vsix = "O:\repos\knilecrack\Seeky\vs2026\SeekyVS\bin\Release\net10.0-windows10.0.19041.0\SeekyVS.vsix"
$version = '1.7.0.0'                       # 4-part, matches <Version> in SeekyVS.csproj

if (Get-Process devenv -ErrorAction SilentlyContinue) { throw 'Close Visual Studio first.' }

# Every installed version, or the old one stays registered beside the new one.
Get-ChildItem $root -Directory -ErrorAction SilentlyContinue | ForEach-Object {
    & "$ide\Microsoft.VisualStudio.Extensibility.Finalizer.exe" `
        --ExtensionOperations "$($_.FullName);uninstall" --InstanceId $instance
    [IO.Directory]::Delete($_.FullName, $true)
}

$dest = Join-Path $root $version
[IO.Directory]::CreateDirectory($dest) | Out-Null
Add-Type -AssemblyName System.IO.Compression.FileSystem
[IO.Compression.ZipFile]::ExtractToDirectory($vsix, $dest)

& "$ide\Microsoft.VisualStudio.Extensibility.Finalizer.exe" `
    --ExtensionOperations "$dest;install" --InstanceId $instance
```

To verify scope afterwards, this must list the extension under the main hive and print nothing
under the VS install directory:

```powershell
Get-ChildItem $root -Directory
Get-ChildItem "$ide\VSExtensions" -Directory | Where-Object Name -ne 'Microsoft'
```

## How to run (confirmed working on VS 2026 Insiders)

1. Install **Visual Studio 2026** (any edition; VS 2022 17.14+ should also work per the manifest).
   The WebView2 Runtime is already present on any machine with VS.
2. Open `vs2026/SeekyVS.slnx`, set `SeekyVS` as startup project, and set the **Debug Target**
   (the dropdown next to the Start button) to the VS install by name — e.g. *Visual Studio
   Community 2026 Insiders*. Do **not** pick the `SeekyVS` entry (that is a launch profile: F5
   then runs without deploying anything) or *Current Instance* (deploys into the IDE you are
   editing in). The choice persists in `SeekyVS.csproj.user` as `DeployTargetInstanceId`; if that
   file is missing, F5 has no target and does nothing useful.
3. Press **F5** — VS builds, deploys to the experimental hive, launches it, and attaches.
4. In the experimental instance: **Tools → Seeky: Find Files / Live Grep / Symbols**.

**F5 deploys a hotload, not an install.** Deploy unzips to
`…\18.0_<id>Exp\VSExtensions\knilecrack\Seeky\<version>` and writes that path into
`…\18.0_<id>Exp\Extensions\HotloadRegistration.txt`; the extension manager gets no registration at
all (`privateregistry.bin` contains no trace of the extension id). Deploy also **uninstalls any
real installation in that hive first** — so keeping a daily-use copy in the experimental hive
means every F5 removes it. Keep daily use in the main instance (above) and leave Exp to F5.

Breakpoints need `SeekyVS.pdb` inside the VSIX; VSSDK omits it by default, so the csproj sets
`IncludeDebugSymbolsInVSIXContainer` for Debug. Without it the debugger reports "you are debugging
a Release build" and silently binds nothing.

If nothing appears at all, check `%LOCALAPPDATA%\SeekyVS\seekyvs.log` against the healthy sequence
in "Troubleshooting / diagnostics" below — it pinpoints the failing step. (The WebView2 runtime
data lives in `%LOCALAPPDATA%\SeekyVS\UserData`; delete the whole `SeekyVS` folder for a clean
slate.)

Expected result — a floating, borderless, dark 860x520 popup appears, centered over (and owned by)
the VS main window, showing the Telescope-style search UI (`https://seeky.vs/index.html`):

- Prompt row at top reads **"Find Files> "** with a query box; the status line at the bottom
  shows "type to search — Tab toggles Find Files / Live Grep, Ctrl+R cycles plain → regex →
  fuzzy", then "indexing… N files" while fff scans, then "index ready — N files".
- **Find files:** type — after ~150ms debounce the results list (left) fills with
  workspace-relative paths from fff; the first result is selected and its file content shows
  in the preview pane (right).
- **Live Grep:** press **Tab** (or Ctrl+G) — the prompt label switches to "Live Grep (fuzzy)> ";
  typing shows `path:line: matched text` rows with the matched span burned in near-white phosphor;
  the preview highlights the match line and scrolls to it, with the matched span also
  highlighted inside the line. **Ctrl+R** cycles the sub-mode: plain (literal) → regex → fuzzy (default). Fuzzy demo:
  searching `shwcr` should match `ShowCoreAsync`-style identifiers that plain/regex would miss —
  with the matched letters/span highlighted in the row and in the preview.
- **Navigation:** ↑/↓ or Ctrl+J/K moves the selection (preview follows); **Enter** opens the file
  in VS at the match line and closes the popup; **Esc** closes the popup (single Esc now).
- Re-running the command reopens the window; running it while open just activates/focuses it.
- The extension host stays alive across window close/reopen; debugging continues in VS.

If anything fails, a topmost Win32 **MessageBox** with the full exception stack pops up — that
text (plus the log) is the diagnostic to report.

## Troubleshooting / diagnostics

Every step of the extension is logged to **`%LOCALAPPDATA%\SeekyVS\seekyvs.log`** (one timestamped
line per step, with thread id; never throws). If "nothing is displayed", this log says exactly
where it died. Note the log is written by the *extension host* process, not devenv.

Healthy log sequence for one successful open (F5, then Tools → Seeky: Open Search). The
window/WebView2 half of this sequence was confirmed on VS 2026 Insiders; the fff lines are the
expected output of the new native backend (pending its F5 run):

```
SeekyVSExtension ctor — extension loaded (pid …, process 'ServiceHub.Host.Extensibility.x64')
InitializeServices
'Seeky: Open Search' command invoked                              ← command reached
Starting dedicated UI thread
UI thread message loop starting (tid …)
ShowAsync: enqueueing ShowCore on UI thread
ShowCore entered
Owner candidate: foreground devenv (pid …, title '…')             ← owner/positioning
ShowCore: positioned over devenv at (…,…)
ShowCore: window created (hwnd 0x…) at (…,…), owner 0x…
WebView2 loader path: <extension dir>\runtimes\win-x64\native\WebView2Loader.dll (exists: True)
ShowCore: WebView2 environment created
ShowCore: WebView2 controller created
WebUI dir: <extension dir>\WebUI (exists: True)
ShowCore: navigated to https://seeky.vs/index.html (mapped to '<extension dir>\WebUI')
Workspace: resolved '<solution dir>' (was '(none)')             ← fff backend
fff loader path: <extension dir>\Tools\fff_c.dll (exists: True)
fff: creating instance for '<solution dir>' (dll '<extension dir>\Tools\fff_c.dll')
fff: instance created
fff: scan complete in ~Nms (M files)                            ← fff_wait_for_scan + progress
ShowCore completed
ShowAsync completed
WebMessageReceived: search mode=files grepMode=fuzzy query='…'  ← one per debounced keystroke
Search '…' (files/plain): N results in Xms
WebMessageReceived: open '<path>' line L
fff track_query('<query>', '<path>'): ok                        ← frecency learning
WebMessageReceived: close — destroying window                   ← on Esc
WndProc: WM_DESTROY — closing WebView2 controller
Shutdown: disposing fff native client                           ← on extension unload
```

Reading the log when something is missing:

- **Log file empty/does not exist after F5** → the extension never loaded in the out-of-proc
  host. Check VS's own diagnostics: `%APPDATA%\Microsoft\VisualStudio\<version>\ActivityLog.xml`,
  and that the extension appears under Extensions → Manage Extensions in the experimental
  instance. (This would be an SDK/deployment issue, not our window code.)
- **`ctor` line present, but no `command invoked`** → the command contribution isn't wired
  (check the Tools menu actually shows "Seeky: Open Search") or the click isn't reaching the
  extension.
- **Stops between `command invoked` and `UI thread message loop starting`** → STA thread startup
  problem (look for an ERROR line with the stack).
- **Stops inside `ShowCore` before `window created`** → `RegisterClassEx`/`CreateWindowEx`
  failure; an ERROR line has the stack and a topmost MessageBox should also have appeared.
- **`window created` but stops before `navigated`** → WebView2 problem (loader DLL missing in the
  deployed extension folder, runtime blocked); ERROR line + MessageBox have the details.
- **`navigated` present but nothing visible** → check the `Owner candidate` line — if the owner
  pid/title is the *wrong* devenv (e.g. your main instance instead of the experimental one), the
  popup may be behind that window; Alt+Tab through all windows. Also check for off-screen
  coordinates in the `positioned over devenv at` line.
- **`navigated` present, window visible but page blank** → content issue: check the mapped WebUI
  path in the `navigated` line exists next to the deployed extension, and whether
  `WebMessageReceived` lines appear when typing (if yes, messaging works and it's a page issue).
- **Status line stuck on "indexing…"** → the scan never completed: look for `fff loader path:`
  (does `Tools\fff_c.dll` exist in the deployed extension dir?), `fff: creating instance`,
  `fff: instance created`, and any `fff <op> failed: …` line carrying the native error string.
  A missing dll or a create ERROR means the VSIX content item didn't deploy or the resolver
  failed. The engine's own log is at `%LOCALAPPDATA%\SeekyVS\fff.log`.
- **Status "no workspace open"** → no solution AND no active document: `Workspace: resolved
  '(none)'` in the log; open a solution or any file and re-run the command.
- **Searches return 0 results for everything** → fff indexed the wrong directory: check the
  `Workspace: resolved '…'` line — it should be your solution's directory, not the extension or
  VS install dir. (The historical `fff-mcp.exe` probe scripts `vs2026/probe-fff-mcp*.mjs` verify
  the old sidecar's behavior standalone; they don't apply to the native library.)
- **Any `AppDomain unhandled exception` / `Unobserved task exception` / `UI thread died` /
  `Work item failed` lines** → paste them; they carry full stacks.

When reporting a test run, paste the whole `seekyvs.log` (it is small) plus what you saw on
screen.

## Next steps

Done: extension shell, command, modal window, WebView2 hosting, two-way messaging — verified on
VS 2026 Insiders. Built since (pending F5 verification): native fff-c backend (LibraryImport FFI,
fuzzy files + plain/regex/fuzzy grep, frecency tracking, wait-for-scan warmup), Telescope-style
UI (find files / live grep, preview pane, open-in-VS at the match line), match highlighting from
fff match ranges, settings-file font configuration, and the **Symbols** picker
(`SymbolClassifier`/`SymbolIndex`/`FuzzyMatcher` — see below; the classifier and matcher are
covered by a scratch test harness: 41 classification cases, plus a property test asserting that
200 000 generated true subsequences all match).

**Attempted and abandoned:** a Roslyn/`MSBuildWorkspace` C# workspace-symbols mode (three
packaging-related runtime failures in a row, the last being an MSBuild
`TypeInitializationException` in Roslyn's BuildHost — a version clash between our compile-time
Microsoft.Build 17.14 and the locator-registered VS 2026 MSBuild 18.x in the out-of-proc host).

### Symbol search: why not Roslyn/LSP

The Symbols mode is grep + a line classifier, not semantic analysis. That is a deliberate choice,
and the alternatives were checked against the SDK rather than assumed:

- **The Extensibility SDK has no consumer-side symbol API.** `VisualStudioExtensibility` exposes
  `Workspaces()`, `Editor()`, `Documents()`, `Views()`, `Shell()`, `Settings()`, `Configuration()`,
  `OutputWindow()` — and `Workspaces()` is the project-system query model (projects, files,
  properties, references). Nothing returns symbols. The SDK's `LanguageServer` namespace is
  `LanguageServerProvider`: you *ship* a server for your own language, you cannot query VS's.
- **Roslyn's own OOP services are not callable from a third party.** VS 18 registers
  `Microsoft.VisualStudio.LanguageServices.NavigateToSearchCore64` / `…SymbolFinderCore64` /
  `…FindUsagesCore64` (the Ctrl+T backend), but they are Roslyn-internal ServiceHub services driven
  by Roslyn's `RemoteHostClient` with pinned solution checksums. `VisualStudioExtensibility
  .ServiceBroker` *is* public, so the transport exists — there is just no supported moniker.
- **Remaining real options, if semantic symbols are ever wanted:** spawn the standalone
  `Microsoft.CodeAnalysis.LanguageServer` (the C# Dev Kit server, ~166 MB) and speak
  `workspace/symbol` — it runs its own BuildHost, which sidesteps the MSBuild clash above, at the
  cost of a second process holding a second copy of the solution; or a small in-proc VSSDK shim
  MEF-importing Roslyn's live `VisualStudioWorkspace` and proffering results as a brokered service
  (best fidelity, but puts code back in devenv).

What Symbols gives up: inherited members, partials resolved as one type, generated code, and any
declaration no keyword introduces (TypeScript class members, modifier-less C++ methods). What it
buys: no second process, no compilation, every language at once, and a sweep measured in seconds.

### Remaining, in rough order

1. **F5-verify the fff-c + Telescope-UI stack** (steps in "How to run"; fuzzy grep demo: `shwcr`
   should match `ShowCoreAsync`).
2. **Swap in the real Seeky UI:** copy `media/main.js`, `media/style.css`, codicons/fonts into
   the VSIX and add the `acquireVsCodeApi()` shim described in `index.html`, replacing the
   spike UI.
3. **Theme bridging** (open question 1) — push VS theme colors into the page as CSS variables.
4. Add modes (recent/buffers/git-modified — fff exposes more primitives worth binding,
   e.g. `fff_glob`, `fff_multi_grep`, directory search).
5. Live preview via the VS editor instead of raw file reads; honor `.gitignore`-style excludes
   consistently with the VS Code Seeky.
6. Delete the dead-end Remote UI tool window classes (kept for now as documentation).
