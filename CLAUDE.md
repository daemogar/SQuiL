# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SQuiL is a C# source generator that converts SQL files into strongly-typed C# code. It processes SQL files with specific naming conventions for variables and generates:
- Data context classes for executing queries
- Request/Response models based on SQL parameters
- Dependency injection extensions
- Enum types for queries and tables

## TODO list — where it lives

The TODO list is NOT in this file. It is in Claude's project memory for this repo:
`project_master_todo.md` (index, sequence, next pickup) plus one `project_todo_<slug>.md` per item,
listed in that memory's `MEMORY.md`. TODOs are numbered (`TODO #N`; take the next free number).
To log a new bug or TODO, add a `project_todo_*.md` file, a `MEMORY.md` line, and an entry in the
master TODO. Paul sets the sequence, so a new item stays unsequenced until he rules on it.

## Editor extensions (VS Code + SSMS 22.6)

This repo ships two editor extensions that provide syntax highlighting and a
writing guide for SQuiL `.squil` files. They share canonical editor assets
via a third folder:

```
SQuiL/
├── SQuiL.Editor.Shared/             ← CANONICAL grammar, language config, guide.html
│   ├── squil.tmLanguage.json
│   ├── language-configuration.json
│   ├── guide.html                   ← SQuiL writing guide TEMPLATE (#if markers), rendered per host, CSS-fallback'd for all IDEs
│   └── README.md
│
├── SQuiL.VSCodeExtension/           ← TypeScript / vscode API
│   ├── src/                         ← all the providers (completion, diagnostics, hover, preview…)
│   ├── scripts/sync-shared.js       ← copies from Editor.Shared into syntaxes/ and root
│   └── package.json                 ← scripts run sync-shared before compile/package
│
└── SQuiL.SsmsExtension/             ← C# / VS SDK 17.x / WebView2 (SSMS 22.6 — VS 2026 shell)
    ├── ContentType/                 ← .squil → "SQL" mapping helper (IsSquilBuffer)
    ├── Classification/              ← syntax overlay (20 SQuiL-specific scopes)
    ├── Completion/                  ← IntelliSense, @-trigger filter, Ctrl+Space backup
    ├── QuickInfo/                   ← async hover info
    ├── Tagging/                     ← IErrorTag squigglies (parser diagnostics + lints)
    ├── Commands/                    ← Preview Generated C#, Build SQuiL Project, Open Guide, Insert Sample Data
    ├── Preview/                     ← C# preview generator
    ├── Parsing/                     ← parser, linter, SQL→C# type map
    ├── SampleData/                  ← INSERT-block generator + row-count dialog
    ├── Guide/                       ← WebView2 tool window
    ├── VSPackage/                   ← VSCT + resx (commands, menu placements)
    ├── Resources/                   ← icons, writing guide, LICENSE
    ├── SQuiL.Bindings.pkgdef        ← binds .squil to SSMS's SQL Query Editor factory
    ├── SQuiLPackage.cs              ← AsyncPackage, background load
    └── source.extension.vsixmanifest ← targets Microsoft.VisualStudio.Ssms [22.0,) amd64
```

### SSMS architecture notes (hard-won — don't relearn)

1. **SSMS's `.sql` editor is the legacy `IVsEditorFactory`**
   `{B5A506EB-11BE-4782-9A18-21265C2CA0B4}` — declared in `SQLEditors.pkgdef`.
   NOT a MEF content-type-based editor. To make `.squil` get F5 / connection
   picker / results pane, bind the extension to that factory via a
   supplementary `.pkgdef` (`SQuiL.Bindings.pkgdef` in this repo). Modern
   MEF content type registration alone is not enough.

2. **The SQL Query Editor pins content type `SQL` on every buffer it opens.**
   SSMS's Execute (F5) command does a **strict equality check** on the
   content type name. Swapping the buffer to a child type (e.g., `squil`
   inheriting from `SQL`) **disables F5**. The right pattern is: leave the
   buffer as `SQL`, subscribe every SQuiL MEF component to `SQL`, and call
   `SQuiLContentTypeDefinition.IsSquilBuffer(buffer)` (which file-extension-
   checks `.squil`) to short-circuit on non-SQuiL buffers. Keeps SSMS's
   commands happy, keeps SQuiL overlays scoped.

3. **VSIX install target for SSMS 22 is `Microsoft.VisualStudio.Ssms [22.0,) amd64`**
   — NOT `Microsoft.VisualStudio.Community`. SSMS's bundled
   `Application/extension.vsixmanifest` is the reference. Use `vswhere
   -products * -all -property installationName` to enumerate. SSMS's
   instanceId for our test machine is `f16a3f6a`; productId is
   `Microsoft.VisualStudio.Product.Ssms`.

4. **`VSIXInstaller.exe` quirks.**
   `/admin` requires elevation we don't have. `/instanceIds:<id>` scopes
   the install to a specific VS/SSMS instance (use vswhere to enumerate).
   The installer lives at:
   `C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\VSIXInstaller.exe`
   but delegates to the VS installer engine, so it picks up all
   VS/SSMS instances on the machine unless you scope with `/instanceIds`.

5. **After many install/uninstall cycles SSMS can land in a stale state.**
   Symptom: `.squil` opens as plain text, no colours, no F5, nothing works.
   Recovery: kill SSMS → `VSIXInstaller /uninstall:<identity-guid>` →
   delete `%LOCALAPPDATA%\Microsoft\SSMS\22.0_f16a3f6a\ComponentModelCache\*`
   → delete `%LOCALAPPDATA%\Microsoft\SSMS\22.0_f16a3f6a\privateregistry.bin`
   → reinstall → `Ssms.exe /setup` → relaunch. Don't skip `/setup` after
   pkgdef changes.

6. **Layered classifiers + colour priority.**
   SSMS's SQL classifier tags `SELECT`/`FROM`/`int`/`varchar`/etc. as
   "keyword". Our classifier overlays SQuiL-specific scopes. By default,
   both fire and SSMS's wins on the SQL keywords. To force a colour for
   a span (e.g., teal for SQL types), set
   `[Order(After = Priority.High)]` on the `ClassificationFormatDefinition`
   — `Priority.Default` is not enough to override SSMS.

7. **`Completion` (legacy) has no SortText.** The dropdown is sorted
   alphabetically by `DisplayText`. If you need a specific item to filter
   in on `@`, its DisplayText must START with `@`. Workaround for "sort
   this item first": rewrite the DisplayText so the desired position
   matches alphabetical order (we lead the sample-data entry with the
   variable name: `@Params_X    ⊕ insert sample data`, which sorts
   adjacent to `@Params_X`).

8. **SSMS's SQL editor right-click menu is NOT third-party-extensible.**
   The context menu is owned by package `{4058755A-8FBE-41C7-BC99-3DBF5C74BA62}`
   (SqlEditorsPackage in `SQLEditors.dll`); its menu IDs are private and
   compiled into the package's `.cto` resource — not published in any
   `vsshlids.h`-equivalent header.  Parenting commands to the standard
   `IDM_VS_CTXT_CODEWIN` group does not surface them in the SQL editor —
   that ID is honoured only by the modern WPF code editor, which is not
   what opens .sql/.squil files.  Use the **Tools menu** (the convention
   for SSMS extensions — SqlQueryStress, ErikEJ's gallery, etc.) and/or
   `.vsct` keyboard bindings.  Don't waste time chasing the SQL editor's
   right-click.

9. **Tool windows from `InitializeAsync` deadlock.**
   Calling `FindToolWindow(create: true)` from package init (even after
   `SwitchToMainThreadAsync`) hangs SSMS startup. First-run auto-open of
   the writing guide currently disabled for this reason. Workaround for
   later: hook `IVsShell::AdviseShellPropertyChanges` on
   `VSSPROPID_Zombie=false` and do tool-window work from that callback.

10. **WebView2 `Loaded` fires multiple times.**
    WPF re-fires `Loaded` every time a control is reattached to the
    visual tree (re-docking a tool window etc.). `EnsureCoreWebView2Async`
    throws on re-call with a different environment. Guard with a
    `_initStarted` flag.

11. **VSSDK build pipeline notes** (so the VSIX actually packages):
    - SDK-style csproj using `<Project Sdk="Microsoft.NET.Sdk">` doesn't
      automatically wire VSSDK targets. Use the split-Sdk pattern:
      `<Import Project="Sdk.props" Sdk="Microsoft.NET.Sdk" />` at the top,
      `<Import Project="Sdk.targets" Sdk="Microsoft.NET.Sdk" />` near the
      bottom, then explicit `<Import Project="$(VSToolsPath)\VSSDK\Microsoft.VsSDK.targets" />`
      AFTER Sdk.targets. Otherwise VSSDK's extensions to `PrepareForRunDependsOn`
      are wiped and `CreateVsixContainer` never runs.
    - `<AppendTargetFrameworkToIntermediateOutputPath>false</AppendTargetFrameworkToIntermediateOutputPath>`
      + pin `IntermediateOutputPath=obj\$(Configuration)\` so VSSDK
      (parse-time path resolution) and the SDK (target-time path
      resolution) agree on a single `obj\Debug\` folder.
    - `<EmbeddedResource Update="VSPackage\VSPackage.resx">` (not Include)
      — the SDK already auto-includes it.
    - `ProductArchitecture` in the manifest must be `amd64` (enum value);
      `x64` is rejected by the manifest schema even though SSMS's product
      `chip` reports `x64`.
    - The VSIX itself must contain `LICENSE.txt` at archive root; the
      manifest's `<License>` element points at that path.
    - For supplementary pkgdef registrations (e.g. binding .squil to the
      SQL Query Editor factory), drop a `.pkgdef` file at the archive
      root via `<Content Include="…" IncludeInVSIX="true">`. VSIXInstaller
      merges every `.pkgdef` it finds.
    - **Build the two extensions one at a time (`-m:1`).** Both
      `SyncSharedEditorAssets` targets shell out to
      `dotnet run --project tools/GuideRenderer`. In a parallel build they
      collide on `tools/GuideRenderer/obj/…/GuideRenderer.dll`, failing with
      CS2012 + MSB3073. After editing `guide.html`, regenerate ALL THREE
      rendered copies (both extension builds plus `npm run compile`) and commit
      them. A missed copy stays stale silently.

12. **Keep whole-document work off the UI thread.** `SQuiLLinter.Lint` with a
    file path runs the context-resolver pass (SP0023–SP0028), which reads and
    regex-masks every `.cs` file in the owning project. Resolve it ONCE per lint
    and share the `ResolvedContext`. `SQuiLErrorTagger` runs the lint on a
    background thread and applies tags on the UI thread. Before #86 it resolved
    three times per lint on the UI thread, a 25–210 ms freeze at every typing
    pause. Parsing is cheap (<1 ms on real files); the filesystem is not.
    Measure with real `.squil` files on `net472` before blaming the parser.

### Editing rules

- **Grammar / language-config / guide content** — edit only in
  `SQuiL.Editor.Shared/`. The per-extension copies are overwritten on each
  build's sync step (`npm run sync-shared` for VS Code, MSBuild target
  `SyncSharedEditorAssets` for SSMS/VS). Grammar + language-configuration are
  copied **verbatim** (still byte-identical / hash-match across consumers).
  `guide.html`, however, is a **template** with `<!--#if env-->` markers
  (env tokens `vscode`, `ssms`, `visualstudio`; space-separated list = OR,
  e.g. `<!--#if ssms visualstudio-->`). It is **rendered per environment** by
  `tools/GuideRenderer` — invoked from the `SyncSharedEditorAssets` targets
  (env `ssms` / `visualstudio`) and from `sync-shared.js` (env `vscode`).
  A malformed template (unbalanced / nested / unknown token) **fails the
  build**. The resulting per-extension `guide.html` outputs are **tailored
  and NO LONGER hash-match** the canonical source (or each other).
- **Claude Code plugin** (`plugins/squil/`, marketplace manifest at
  `.claude-plugin/marketplace.json`) — the plugin's
  `skills/squil/squil.tmLanguage.json` is a copy of the Editor.Shared
  grammar with NO build-time sync; re-copy it manually whenever the grammar
  changes. The repo `plugins/squil/skills/squil/SKILL.md` is canonical for
  the published skill; Paul's machine-local `~/.claude/skills/squil/` is a
  personal install — when editing one, mirror the other (hash-verify).
  Consumers install via `/plugin marketplace add daemogar/SQuiL` +
  `/plugin install squil@squil`.
  - **KEEP SKILL.md IN SYNC WITH THE GENERATED SURFACE.** `SKILL.md`
    documents the *consumer-facing* generated API by example, so any change
    to what the generator emits can silently invalidate it. Whenever you
    touch the generator's emitted names, signatures, return types, DI
    helpers, type map, or authoring rules, re-verify SKILL.md against the
    `SQuiL.Tests/**/*.verified.cs` snapshots (snapshots are ground truth) and
    update both SKILL.md copies (repo + `~/.claude/skills/squil/`,
    hash-verify). Facts SKILL.md must keep correct:
    - method = `Process<QueryName>Async`, request = `<QueryName>Request`,
      response = `<QueryName>Response` (NO `Process` prefix on the models);
      `<QueryName>` is the `QueryFiles` enum member: the path with extension and
      separators removed, counted from the nearest enclosing folder that holds a `.cs`
      file (no case changes; `--Name:` is ignored by the build — it only names
      inline test queries in `SQuiL.Tests`).
    - methods return `Task<SQuiLResultType<TResponse>>` (or non-generic
      `Task<SQuiLResultType>` when the query declares no `@Return*`); the
      caller unwraps with `result.TryGetValue(out var value, out var errors)`.
      The error path is RESULT-based (errors returned), not exception-based —
      `SQuiLException`/`SQuiLAggregateException` are NOT thrown by generated
      code.
    - row records are `<Name>` (NO `Table`/`Object` suffix), emitted into
      `<ContextNamespace>.Models` by default; auto-generated records are
      referenced as e.g. `List<<Ctx>.Models.Person>?`; response list
      collections have **no** `= []` (null when absent, `[]` when empty,
      `[...]` when populated); input request lists keep `= []`; object
      returns are `<Ctx>.Models.Name?` with `= default!`.
      `[SQuiLQuery]` accepts a `Namespace` property (default `"Models"`,
      `""` = top-level) to override: `[SQuiLQuery(QueryFiles.X, Namespace: "Dto")]`
      → `<Ctx>.Dto.<Name>`. `[SQuiLTable]`-mapped records stay in `<Ctx>` (top-level).
    - DI: every project with a context or a SQuiL reference gets an `internal` `[Embedded]`
      `services.AddSQuiL()` (namespace `Microsoft.Extensions.DependencyInjection`) that registers
      every context it can see (its own + every referenced SQuiL project's) as singletons. Each
      project with contexts also gets a public `AddSQuiL<Asm>()` (`<Asm>` = assembly name with
      non-identifier characters removed) and an `[assembly: SQuiL.SQuiLRegistration]` marker.
    - a non-nullable reference-type request scalar with no default (`string`/`byte[]`) is
      `required` (no CS8618; CS9035 if the caller omits it); value types and responses are not.
    - authoring features that exist: unified nullability rule (scalars via
      `= null` initializer, table columns via `null`/`not null` marker,
      non-nullable by default; SP0010 editor-only Hint for unmarked declares;
      SP0037 build error for an invalid scalar `null`/`not null` marker),
      table-column defaults (any-position hybrid record),
      `datetimeoffset`→`DateTimeOffset` + the SQL→C# type map,
      undeclared-variable validation (SP0013) and special-placement (SP0016).
    - `[SQuiLQueryTransaction]` attribute: same generated surface as `[SQuiLQuery]`
      (same `Process…Async` method, same request/response models, same
      `SQuiLResultType` return); adds `enabled` + `debugRollback` parameters;
      one-to-one mapping rule (SP0027/SP0029); dry-run-still-returns-response
      semantics when `@Debug` is declared and `debugRollback:true`.
- **Provider logic ported to both surfaces.** `parser.ts` ↔ `SQuiLParser.cs`,
  `previewGenerator.ts` ↔ `SQuiLPreviewGenerator.cs`,
  `sampleDataGenerator.ts` ↔ `SampleDataGenerator.cs`,
  `hoverProvider.ts` ↔ `SQuiLQuickInfoSource.cs`,
  `diagnosticsProvider.ts` ↔ `SQuiLLinter.cs` + `SQuiLErrorTagger.cs`,
  `completionProvider.ts` ↔ `SQuiLCompletionSource.cs`,
  `updateChecker.ts` ↔ `SQuiLUpdateChecker.cs` (+ shared pure logic
  `versionInfo.ts` ↔ `SQuiLVersion.cs`, baked tag `buildInfo.ts` ↔ `BuildInfo.cs`),
  `variableValidator.ts` ↔ `SQuiLVariableValidator.cs` (source generator,
  emits SP0013 undeclared-variable + SP0016 special-placement diagnostics)
  ↔ `SQuiLLinter.LintUndeclaredVariables` (SSMS + VisualStudio extensions —
  the two SQuiLLinter.cs copies differ only by namespace; sync them whole-file).
  Change one side, change the other.

### Variable validity rules (Paul's ruling, 2026-06-11)

- A SQuiL file must be **valid T-SQL as written**: every `@variable` reference
  requires a textually-preceding `Declare` for that exact name. No remapping,
  no implicit specials — `@Debug`/`@EnvironmentName` must be declared too.
- `@Debug` and `@EnvironmentName` must be declared **before the `Use` statement**
  (error) and **preferably first in the header** (warning).
- Enforced at build time by `SQuiLVariableValidator` (SP0013 error / SP0016
  error+warning) and as editor squigglies in all three extensions.
- **GUIDs** in the SSMS extension link C# to the `.vsct`:
  | C# location | .vsct location |
  |---|---|
  | `SQuiLPackageGuids.PackageGuidString`         | `guidSQuiLPackage` |
  | `SQuiLPackageGuids.CmdSetGuidString`          | `guidSQuiLCmdSet` |
  | `SQuiLPackageGuids.GuideToolWindowGuidString` | (used directly via `[Guid(...)]` on tool window) |
  | `SQuiLPackageGuids.CmdIdCheckForUpdates`      | `cmdidCheckForUpdates` |
  If any GUID changes, update both sides.

### SQuiL naming conventions (must follow in snippets, examples, docs)

- **ID always all caps** — never `Id`. Applies to `@Param_UserID`, `UserID`,
  `NewID()`, etc. Sole exception: VS Code API identifiers like
  `document.languageId` are framework-defined and stay as-is.
- **Generated record naming** — table-valued and single-object vars both produce `<Name>`
  records (NO `Table`/`Object` suffix). Never `<Name>Table`/`<Name>Object`/`<Name>Item`
  (all legacy; do not use). Auto-generated row records are emitted into the
  `<ContextNamespace>.Models` sub-namespace by default; override with
  `[SQuiLQuery(..., Namespace: "Dto")]` (sets sub-namespace to `Dto`) or
  `[SQuiLQuery(..., Namespace: "")]` (top-level `<ContextNamespace>`).
  `[SQuiLTable]`-mapped records stay in `<ContextNamespace>` (not moved to `.Models`).
  Same-name table + single-object sharing is legitimate ONLY when the two declarations land on different models — i.e. cross-file, or cross-side (one `@Param_…`/`@Params_…` input, one `@Return_…`/`@Returns_…` output). Declaring both cardinalities on the SAME side within ONE file (e.g. `@Returns_X` + `@Return_X`) is a cardinality collision and a build error (SP0022).
- **Special variables — all OPT-IN.** Nothing is emitted implicitly; a
  special affects the generated code only when the SQL declares it.
  - `@Debug` → `bool Debug` on `*Request` ONLY when declared. (The old
    "@Debug is ALWAYS on Request" rule is REVERSED, and the old `DebugOnly`
    property is REMOVED.)
  - `@SuppressDebug` (replaces `DebugOnly`) → `bool SuppressDebug` on
    `*Request` when declared; REQUIRES `@Debug` to also be declared —
    declaring it alone is a build error (**SP0019**). Gates the auto-debug
    expression `!request.SuppressDebug && (request.Debug || EnvironmentName != "Production")`.
  - `@AsOfDate` → caller-supplied point-in-time; emitted as a NULLABLE typed
    `*Request` property (type follows the SQL type map, e.g. `date` →
    `System.DateOnly?`). Must be declared BARE — an ordinary `@Param_AsOfDate`
    is a normal scalar, not special. When the caller leaves it null, the
    current time is substituted at execution (`request.AsOfDate ?? <Now>`);
    the SQL initializer is ignored at runtime.
  - `@EnvironmentName` → sent as a SQL parameter ONLY when declared; not a
    `*Request` property.
  - **Note:** `@Error`/`@Errors` in-SQL error-collection variables have been
    **removed**. SQL errors now surface solely via the result-based path
    (`SQuiLResultType` / `result.TryGetValue(out value, out errors)`). The
    `SQuiLError`/`SQuiLException`/`SQuiLAggregateException` types are unchanged.
  - **Placement (all four input specials — `@Debug`/`@SuppressDebug`/
    `@EnvironmentName`/`@AsOfDate`):** declaring one after the `Use`
    statement is an error (SP0016); after other header declarations, a
    warning. Prefer first in the header.
  - **Diagnostic IDs:** assign the lowest FREE id, **reusing ids that were
    retired and are no longer referenced** (Paul's ruling 2026-06-19). Currently
    taken: SP0000–SP0021. **SP0010 is now TAKEN** — it is the editor-only
    nullability-hint diagnostic. For scalars: "No `= null` — generated C# is
    non-nullable; add `= null` to make it nullable." For table columns
    (unchanged): "no null/not null marker — generated C# is non-nullable; add
    `not null` to confirm, or `null` to make it nullable." It is editor-only;
    it is NOT emitted by the source generator at build time.
    **SP0020 is now TAKEN** — editor-only Hint when two differently-named table
    variables share an identical column signature ("similar shape — consider
    naming them the same to share one record"). NOT a build/generator diagnostic.
    **SP0021 is now TAKEN** — build error when two contexts that share a row
    record declare conflicting `Namespace` overrides.
    **SP0022 is now TAKEN** — build error (generator) + editor squiggles (warning on the first declaration, error on the rest) when one base name is declared as both a table (list) and a single object on the same side within one file (cardinality collision); see `SQuiLCardinalityValidator.cs` + `lintCardinalityCollision` + `LintCardinalityCollision`.
    **SP0023 is now TAKEN** — Warning: `[SQuiLQuery]` or `enabled:false` body has a persistent (real-table) mutation; suggests `[SQuiLQueryTransaction]`.
    **SP0024 is now TAKEN** — Warning: `[SQuiLQueryTransaction]` (enabled) wraps a provably read-only body; suggests `[SQuiLQuery]`.
    **SP0025 is now TAKEN** — Error: `[SQuiLQueryTransaction(enabled:true)]` body has its own `Begin Tran` (double-transaction).
    **SP0026 is now TAKEN** — editor-only Hint/Info: `debugRollback` is set but no `@Debug` is declared (the option has no effect).
    **SP0027 is now TAKEN** — Error: a query file is registered by more than one data context (duplicate mapping, one-to-one violation).
    **SP0028 is now TAKEN** — editor-only Warning: a `.squil` file no data context registers (orphan file).
    **SP0029 is now TAKEN** — Error: both `[SQuiLQuery]` and `[SQuiLQueryTransaction]` appear on one class.
    **SP0030 is now TAKEN** — build error (generator): within one query file, two
    `@Return`/`@Returns` outputs share an identical ordered canonical signature
    (same column names, order, and C# types — length/precision do not
    differentiate); result sets can't be routed apart at runtime.
    **SP0031 is now TAKEN** — editor-only Warning: a standalone `Select <col-list>
    From …` in the query body matches no declared `@Returns_`/`@Return_` output
    signature. NOT a build/generator diagnostic. **Extended (implicit-scalar-alias
    feature) to scalar outputs too:** a scalar select carrying a *written* alias
    that doesn't match its declared base name (e.g. `Select @Return_Count As Foo;`)
    now also warns SP0031. A *bare* scalar select (no alias — SP0042's territory)
    and the assignment form (`Select @X = …`) never trigger it; only a resolvable,
    mismatched alias does. See `lintUnmatchedSelect` (`parser.ts`) and
    `LintUnmatchedSelect` (both `SQuiLLinter.cs`).
    **SP0032 is now TAKEN** — build error (generator): a `timestamp`/`rowversion`
    column or scalar is declared on an input (`@Param_`/`@Params_`); timestamp is
    server-generated and read-only, so it may only appear on outputs
    (`@Return_`/`@Returns_`).
    **SP0033 is now TAKEN — REUSED (containment-direction feature).** No longer
    "ambiguous parent"; R3 (below) makes every multi-container shape legal, so
    that case can no longer fire. Reused per the repo's lowest-free-id policy
    for the R0 invariant instead: build error (generator) when two table/object
    blocks in one file both declare `Primary Key` on the same key name — a key
    name must have exactly one PK owner. Applies to BOTH the OUTPUT and INPUT
    graphs. See `SQuiLKeyGraph.Errors` (`Kind == "duplicate-pk"`) +
    `DiagnosticsMessages.ReportDuplicatePrimaryKey`.
    **SP0034 is now TAKEN** — build error (generator): within one query file's
    nested-object key graph (OUTPUT or INPUT, same two-graph split as SP0033),
    following Primary-Key/Foreign-Key links from a table returns to that same
    table (cycle). Raw edges always point from an earlier declaration to a
    later one, but R3's multi-container resolution (below) can invert edges, and
    a cascade of inversions can close a loop in a valid-looking 4+-block file
    (see `KeyGraphTests.MultiContainerResolutionCanCascadeIntoACycle`). So
    SP0034 IS a reachable authoring error; its message says the cycle can come
    from multi-container resolution and that reordering the declarations fixes
    it. R3 is deliberately not cycle-aware (see the SQuiL.SourceGenerator
    `README.md`, "Nested objects: key graph"). See `SQuiLKeyGraph.Errors`
    (`Kind == "cycle"`) + `DiagnosticsMessages.ReportKeyCycle`. Both
    SP0033/SP0034 suppress code emission entirely for the offending query file
    (no flat-path fallback).
    **SP0035 is now TAKEN** — editor-only Hint/Info (VS Code `Hint`, C# `Info` —
    NOT a build/generator diagnostic): a table/object's Primary Key that no
    other table/object IN THE SAME GRAPH links to, surfaced ONLY when nesting
    is already in play elsewhere in that graph (at least one real link exists
    — mirrors `SQuiLKeyGraph.Hints`'s `HasLinks` gate). **Counts an edge in
    EITHER direction** — a PK owner embedded into a container (see "Nested
    objects" below) is linked, so it is never falsely flagged as orphaned; a
    key is orphaned only when it is on no edge at all. Applies independently
    to BOTH the OUTPUT and INPUT graphs. A deliberately-flat file with
    unrelated Primary Keys stays silent. See `keyGraph.ts` +
    `nestedObjectHints.ts` (VS Code) and `SQuiLLinter.LintKeyGraph` (SSMS +
    Visual Studio — the two C# copies stay byte-identical modulo namespace).
    **SP0036 is now TAKEN** — build error (generator) + editor squiggle (all 3
    editors, Error): **child-direction only** — within the nested-INPUT key
    graph, a CHILD (FK-carrier) link column's declared type is neither
    integer-family (`int`/`bigint`/`smallint`) nor `uniqueidentifier`, so the
    generator cannot synthesize a join key for it (see "Nested objects (input)"
    below). Embed edges are skipped entirely: an embed's key is always
    caller-supplied, never synthesized, so e.g. a `varchar` lookup key is
    fine. So are classic children of an embedded lookup, which receive that
    caller-supplied key (see `EmbeddedLookupWithVarcharChildInput`). See
    `FileGenerator.cs`'s `IsSynthesizableKeyType` +
    `DiagnosticsMessages.ReportUnsupportedKeyType`, and the editor mirrors
    `lintUnsupportedInputKeyType`/`lintKeyGraph` (`parser.ts`, VS Code) and
    `LintUnsupportedInputKeyType` (`SQuiLLinter.cs`, SSMS + Visual Studio).
    **SP0037 is now TAKEN** — build error (generator) + editor squiggle (all 3
    editors, Error): a scalar `Declare` carries a `null` / `not null` marker,
    which is invalid T-SQL on a scalar (only `= null` / `= value` initializers
    are legal). Use `= null` for nullable, or remove the marker. Table-column
    markers are unaffected. See `SQuiLScalarMarkerValidator.cs` +
    `DiagnosticsMessages.ReportScalarNullabilityMarker`, and the editor
    mirrors (`lintScalarNullMarker` in `parser.ts`; `LintScalarNullMarker` in
    both `SQuiLLinter.cs`).
    **SP0038 is now TAKEN** — build error (generator): a data context resolves
    to a dialect (explicit `[SQuiLDialect]`, or the SqlServer default — see
    "Dialect selection" below) whose provider runtime base type (e.g.
    `SQuiL.SqlServerDataContext`) is not referenced by the compilation — the
    consumer referenced `SQuiL.Core` but not the matching provider package
    (`SQuiL.SqlServer`, etc.). See `DialectRegistry.IsProviderReferenced` +
    `DiagnosticsMessages.ReportMissingProvider`; the offending context's
    constructor/base-class file is skipped so only SP0038 shows (no cascade).
    **SP0039 is now TAKEN** — build error (generator, Phase 3B): a data context's
    compilation references **2+** SQuiL provider packages (e.g. both
    `SQuiL.SqlServer` and `SQuiL.Sqlite`) and the context carries no
    `[SQuiLDialect]` to disambiguate — the dialect is ambiguous. Add
    `[SQuiLDialect(...)]` to the context. See `DialectRegistry.ResolveId`
    (returns the `Ambiguous` sentinel `-1`) + `DiagnosticsMessages.ReportAmbiguousDialect`.
    **SP0040 is now TAKEN** — params-before-returns ordering (Phase 3B, doc
    corrected in Phase 3D — see note below): all inputs (`Param_`/`Params_`)
    must be declared before any output (`Return_`/`Returns_`). Severity is
    dialect-dependent: an **error** for **temp-table dialects** (SQLite and
    PostgreSQL — the header order is structural there), a **warning** for
    SQL Server / other dialects (a norm, non-breaking). Editor squiggle in all
    three surfaces. See `SQuiLOrderingValidator.cs` + `DiagnosticsMessages`, and
    the editor mirrors (`lintParamsBeforeReturns` in `parser.ts`;
    `LintParamsBeforeReturns` in both `SQuiLLinter.cs`).
    Note: **SP0025** (double-transaction) now also recognizes SQLite
    `Begin`/`Begin Transaction` in the editors, and **SP0023** (mutation scanner)
    treats a query's own declared SQLite temp-table inserts as non-persistent (no
    false positive).
    **PostgreSQL (Phase 3D) reuses SP0038/SP0039/SP0040 unchanged — no new
    diagnostic id.** PostgreSQL is dialect id 2 and is a temp-table-header
    dialect exactly like SQLite (see `ITempTableHeaderDialect` below); the
    SP0040 bullet above was corrected from "SQLite" to "temp-table dialects
    (SQLite and PostgreSQL)" to reflect this (doc-lag fix flagged during Task 8
    / Phase 3B).
    **SP0041 is now TAKEN** — build error (generator), every dialect: a `Select`
    whose top-level column list is 2+ output scalars (e.g.
    `Select @Return_A, @Return_B;`) cannot be routed — its runtime shape key is
    a multi-column signature that matches no generated per-scalar case.
    Aliasing does not help; the fix is one `Select` per scalar. Mirrored as a
    squiggle (Error) in all three editors — no quick-fix. See
    `SQuiLMultiScalarSelectValidator.cs` +
    `DiagnosticsMessages.ReportMultiScalarSelect`, and the editor mirrors
    (`lintMultiScalarSelect` in `parser.ts`; `LintMultiScalarSelect` in both
    `SQuiLLinter.cs`).
    **SP0042 is now TAKEN** — **editor-only** Hint (VS Code) / Info (the two C#
    extensions), **NOT a build/generator diagnostic**: a bare single-scalar
    `Select @Return_X;` on a SQL Server query, surfaced so the author can see —
    and, via its quick-fix, accept — the bracketed alias
    (`As [<DeclaredName>]`) the generator supplies automatically at build time
    (see `ISqlDialect.RewriteOutputSelects` below). SQLite/PostgreSQL never
    trigger it (their scalars are already named columns). See
    `scalarAliasHints.ts` (VS Code) and `LintScalarAliasHint` (both
    `SQuiLLinter.cs`); the generator-side rewrite lives in
    `ScalarSelectAliaser.cs`, not in a diagnostic.
    **SP0042 is BODY-SCOPED on all three surfaces**: the generator applies
    `RewriteOutputSelects` to the post-`Use` body only, so the hint is suppressed for
    anything before the `Use` line (and entirely when the file has no `Use`) — a header
    `Declare` is never rewritten and must never be hinted. Contrast SP0041/SP0044, which
    scan the WHOLE file and are document-absolute.
    **SP0043 is now TAKEN** — build error (generator) + editor squiggle (all 3 editors,
    Error): a plural direction prefix (`@Params_`/`@Returns_`) on a declare with no
    `table(...)` type. A plural prefix means a list; declaring it as a scalar was accepted
    silently and then never routed at runtime (the implicit-alias lookup is keyed on the
    SINGULAR spelling, so a bare `Select @Returns_X` got no alias and its result set was
    dropped). Applies to both the input and the output side. SQL Server only,
    structurally — a temp-table dialect's plural declaration always carries columns, since
    only the SINGULAR single-column form collapses to a scalar. See
    `SQuiLPluralScalarValidator.cs` + `DiagnosticsMessages.ReportPluralScalarDeclare`, and
    the editor mirrors (`lintPluralScalarDeclare` in `parser.ts`;
    `LintPluralScalarDeclare` in both `SQuiLLinter.cs`).
    **SP0044 is now TAKEN** — build error (generator) + editor squiggle (all 3 editors,
    Error): a bare output-scalar `Select` followed by `throw` or `go`. Both are statement
    starters AND legal AS-less column aliases (they are the only non-reserved members of
    the scanner's statement-starter set), so `Select @Return_Count Throw;` is genuinely
    ambiguous — T-SQL reads `Throw` as the alias, the scanner read it as a statement break
    and appended `As [Count]`, emitting SQL that does not parse.
    `ScalarSelectAliaser.FindBareSelects` now DECLINES these (so the body is never
    corrupted) and `SQuiLAmbiguousAliasValidator` reports them. Whole-file and
    document-absolute, like SP0041 — unlike the body-scoped SP0042. No quick-fix: the
    remedy is a choice between two intents. See `SQuiLAmbiguousAliasValidator.cs` +
    `DiagnosticsMessages.ReportAmbiguousScalarAlias`, and the editor mirrors
    (`lintAmbiguousScalarAlias` in `parser.ts`; `LintAmbiguousScalarAlias` in both
    `SQuiLLinter.cs`).
    **SP0045 is now TAKEN** — editor-only Hint (VS Code) / Info (both C#
    extensions), NOT a build/generator diagnostic: fires once per key-graph
    edge, anchored on the nested variable's declaration, explaining which way
    it nests and why — declaration order (R1) for a normal edge ("`Contact`
    nests inside `Structure` as a single object, because `Structure` is
    declared first. Reorder the declarations to swap the containment."), or
    for an R3-inverted junction edge, the container's own reference to the
    nested variable's Primary Key ("… because `Enrollment` references its
    Primary Key `CourseID` as a lookup."). Applies to BOTH the OUTPUT and
    INPUT graphs. See `nestedObjectHints.ts` (VS Code, `containmentHints`) and
    `SQuiLLinter.LintContainmentHint` (SSMS + Visual Studio); the generator never
    produces it.
    **SP0046 is now TAKEN** — build error (generator only; editors don't see references): two
    SQuiL assemblies (two references, or a reference and the project itself) reduce to the same
    `SQuiL<Asm>Extensions` registration class, so `AddSQuiL()` can't call them apart. See
    `SQuiLRegistrations.cs` + `DiagnosticsMessages.ReportRegistrationNameCollision`.
    Next free: **SP0047**. (Verify an id is truly unreferenced with a repo-wide grep
    before reusing it.)
- **`[SQuiLQueryTransaction]` attribute** — a sibling to `[SQuiLQuery]` for mutation queries that need automatic transaction management. Produces the same `Process…Async` / `*Request` / `*Response` / `SQuiLResultType` surface as `[SQuiLQuery]`, but wraps the SQL execution in a C# `DbTransaction`.
  - Signature: `[SQuiLQueryTransaction(QueryFiles type, string setting = "SQuiLDatabase", bool enabled = true, bool debugRollback = true)]`
  - `enabled` (default `true`): inject `connection.BeginTransaction()`; commit when `errors.Count == 0`, else roll back. `enabled:false` = caller owns the transaction externally; no injection.
  - `debugRollback` (default `true`): when the query declares `@Debug` and the debug expression is true (`request.Debug || EnvironmentName != "Production"`), roll back instead of commit — but **still return the response** that was read (dry-run semantics). `debugRollback:false` → always commit even in debug.
  - **One-to-one mapping rule**: each query file maps to exactly one data context. Registering the same `QueryFiles` member on two contexts is build error SP0027. A class may carry `[SQuiLQuery]` or `[SQuiLQueryTransaction]` attributes, but not both — mixing them is build error SP0029.
  - `[SQuiLQuery]` NEVER wraps in a transaction (unchanged behavior).
- **Sample data detection** — the extension detects an existing sample-data
  block by the `Insert Into @Param_…` statement itself; NO comment markers.
  `@Params_` (list) prompts for row count; `@Param_…Table(...)` (single
  object) auto-inserts exactly one row.
- **`@AsOfDate`** — IMPLEMENTED. The source generator's `IsSpecial()` now
  recognizes `Debug`, `SuppressDebug`, `EnvironmentName`, and `AsOfDate`;
  `IsInputSpecial()` covers the same four input-side specials. (`Error` and
  `Errors` were removed — they are no longer special variables.) See the opt-in
  semantics above and document `@AsOfDate` as a special variable everywhere.

### SSMS extension testing workflow (SSMS 22.6)

There is no "F5 → experimental hive" loop for the SSMS extension — SSMS 22
doesn't support the experimental-instance pattern the way VS does. The
iteration cycle is build → uninstall → install → restart SSMS:

**Check before you kill.** The first step force-stops SSMS. If its window title
carries a `*` (an unsaved query), ask Paul to close SSMS himself instead —
`Stop-Process -Force` discards the unsaved work.

```powershell
$proj    = 'C:\dev\projects\SQuiL\SQuiL.SsmsExtension\SQuiL.SsmsExtension.csproj'
$msbuild = 'C:\Program Files\Microsoft Visual Studio\18\Enterprise\MSBuild\Current\Bin\MSBuild.exe'
$install = 'C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\VSIXInstaller.exe'
$ssms    = 'C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\Ssms.exe'
$vsix    = 'C:\dev\projects\SQuiL\SQuiL.SsmsExtension\bin\Debug\SQuiL.SsmsExtension.vsix'
$id      = 'SQuiL.SsmsExtension.5b1e9a6e-3c4f-4c1f-9a3e-2a8f8c1e7d20'

Get-Process ssms -ErrorAction SilentlyContinue | Stop-Process -Force
& $msbuild $proj /t:Rebuild /v:m /nologo
& $install /quiet /uninstall:$id
& $install /quiet $vsix
Get-ChildItem "$env:LOCALAPPDATA\Microsoft\SSMS\22.0_f16a3f6a\ComponentModelCache" -File |
  ForEach-Object { Remove-Item $_.FullName -Force }
Start-Process $ssms -ArgumentList "/log"
```

If a build seems to install cleanly but SSMS still shows stale behaviour
(no colours, F5 disabled, etc.), do a **full reset**: also delete
`%LOCALAPPDATA%\Microsoft\SSMS\22.0_f16a3f6a\privateregistry.bin` and run
`Ssms.exe /setup` before relaunching.

**Bump `<Identity Version="…">` in `source.extension.vsixmanifest` on every
build** — VSIXInstaller skips re-installation if it sees the same version
already installed, which silently masks broken builds.

## Building and Testing

### Build Commands
```bash
# Restore dependencies
dotnet restore

# Build the source generator
dotnet build -c Release SQuiL.SourceGenerator/SQuiL.SourceGenerator.csproj

# Build the entire solution
dotnet build SQuiL.sln

# Build a specific project
dotnet build SQuiL.Tests/SQuiL.Tests.csproj
```

### Running Tests
```bash
# Run all tests
dotnet test SQuiL.Tests/SQuiL.Tests.csproj

# Run a specific test
dotnet test SQuiL.Tests/SQuiL.Tests.csproj --filter "FullyQualifiedName~BasicIODeclareTests"
```

Tests target `net10.0`, plus `net11.0` when the SDK is 11 or later. CI also builds and tests
on a pinned 10.0.1xx SDK, because an unpinned build uses the newest SDK on the machine.

Tests run on **Microsoft.Testing.Platform** (xunit.v3 4.x), opted in by the `test.runner` key in
the root `global.json`. The test project is an `Exe` with no `Microsoft.NET.Test.Sdk`,
`xunit.runner.visualstudio` or coverlet collector; don't re-add them. `--project <csproj>` is the
documented spelling (CI uses it), and xunit's own `--filter-class` / `--filter-method` work next
to the VSTest-style `--filter`. List them with `dotnet test --project SQuiL.Tests --help`.

The live PostgreSQL tests (`PostgresRoundTripTests`, `PostgresKeyParityTests`) start a `postgres:17`
container through Testcontainers and skip when no Docker/Podman is reachable. On a machine without
a container runtime, set `SQUIL_TEST_POSTGRES` to the connection string of a running server instead
(e.g. `Host=127.0.0.1;Port=55432;Username=postgres;Database=postgres`); they only use temp tables.

Tests use SGSnap (`SGSnap.SourceGenerators`, source at `c:/dev/projects/sgsnap`) for snapshot testing. Each test generates C# code from SQL input and compares it against verified snapshots in subdirectories.

### Example Application
```bash
# Run the example application
dotnet run --project SQuiL.Simple/SQuiL.Application.csproj
```

## Architecture

### Three-Stage Pipeline

1. **Tokenization** (`SQuiL/Tokenizer/SQuiLTokenizer.cs`)
   - Converts SQL text into tokens
   - Handles SQL keywords, identifiers, literals, comments, and special constructs
   - Token types are defined in `TokenType.cs`

2. **Parsing** (`SQuiL/Parser/SQuiLParser.cs`)
   - Transforms tokens into CodeBlocks
   - Identifies variable naming patterns to determine input/output semantics
   - Recognizes DECLARE statements, USE statements, and SQL body

3. **Code Generation** (`SQuiL/Generator/SQuiLGenerator.cs`)
   - Implements `IIncrementalGenerator` for Roslyn source generation
   - Generates C# classes from CodeBlocks
   - Creates data context methods, request/response models, and DI extensions

### SQL Variable Naming Conventions

The parser recognizes specific naming patterns in SQL `DECLARE` statements:

- `@Param_<name>` → Input scalar parameter
- `@Params_<name>` → Input table-valued parameter (list)
- `@Param_<name> table(...)` → Input object parameter
- `@Return_<name>` → Output scalar variable
- `@Returns_<name>` → Output table (list)
- `@Return_<name> table(...)` → Output object
- `@Debug` / `@SuppressDebug` / `@EnvironmentName` / `@AsOfDate` → Input special
  variables (all opt-in; see the special-variables rules above)

These conventions determine the signature of generated C# methods.

### Generated Code Structure

For a SQL file `MyQuery.sql`, the generator creates:
- `<Namespace>.<Context>DataContext.MyQueryDataContext.g.cs` - Main method to execute query
- `<Namespace>.<Context>DataContext.MyQueryRequest.g.cs` - Request model from `@Param*` variables
- `<Namespace>.<Context>DataContext.MyQueryResponse.g.cs` - Response model from `@Return*` variables
- `<Namespace>.<Context>DataContext.Constructor.g.cs` - Base class inheritance + `IConfiguration` constructor (emitted only when no constructor is declared on the context class; see Optional Inheritance below)
- Partial classes for custom tables if `[SQuiLTable]` attributes are used

The attributes plus `QueryFiles`/`TableType` are `[Embedded] internal`, so they never leak into
a referencing project (no CS0436, even with `InternalsVisibleTo`). The analyzer DOES reach a
project that only `ProjectReference`s a SQuiL library. A compilation with no SQL files and no
query/transaction context therefore gets no SP0005/7/8/9 (TODO #28). Registration across
assemblies (TODO #30, `ConsumerProjectTests`): each project with contexts emits a public
`SQuiL<Asm>Extensions.AddSQuiL<Asm>()` plus `[assembly: SQuiLRegistration]` (runtime type in
`SQuiL.Core`); every project with contexts or a marked reference emits an `internal`,
`[Embedded]` `AddSQuiL()` that calls them all by fully qualified name. `[Embedded]` matters: with
`InternalsVisibleTo`, two internal `AddSQuiL()`s would be CS0121. `SQuiLRegistrations.Scan` reads
markers from `ReferencedAssemblySymbols`, which include transitive references by default (not under
`DisableTransitiveProjectReferences=true`; SKILL.md "DI registration" documents that caveat). SP0046 =
two assemblies reduce to one `<Asm>`.

### Key Components

- **SQuiLDefinition** (`SQuiL/Generator/SQuiLDefinition.cs`): Represents a class with `[SQuiLQuery]` or `[SQuiLTable]` attributes
- **SQuiLDataContext** (`SQuiL/Models/SQuiLDataContext.cs`): Model representing a data context with its queries
- **SQuiLBaseDataContext** (`SQuiL.Core`): provider-neutral base class (environment resolution only). Each provider supplies its own runtime base — **SqlServerDataContext** (`SQuiL.SqlServer`) `: SQuiLBaseDataContext` adds the connection/parameter helpers and the `CreateError` seam — which generated data contexts actually inherit; see "Optional inheritance + dialect selection" below.
- **CodeBlock/CodeItem** (`SQuiL/Parser/`): Intermediate representation of parsed SQL
- **SQuiLTableMap**: Tracks custom table type mappings from `[SQuiLTable]` attributes

### Test Structure

Tests in `SQuiL.Tests/` follow a pattern:
1. Each test class (e.g., `BasicIODeclareTests.cs`) contains multiple test methods
2. Tests call `TestHelper.Verify()` with C# source and SQL query strings
3. The source generator runs on the inputs
4. Output is verified against snapshots in `<TestClass>/<TestMethod>/` subdirectories
5. Use `dotnet test` to run tests, which will fail if generated code doesn't match snapshots

To accept new snapshots after intentional changes, rename each `.received.*` file to `.verified.*` (the failure message prints the command), or re-run with `SGSNAP_ACCEPT=1` and review the git diff. Deleting a `.verified.cs` does NOT regenerate it — the next run writes a `.received` file and fails as Missing.

## SQL File Requirements

SQL files must be marked as `AdditionalFiles` in the `.csproj`:
```xml
<ItemGroup>
    <AdditionalFiles Include="**\Queries\*.sql" />
</ItemGroup>
```

SQL files should contain:
1. A `--Name: <QueryName>` comment (optional, for inline test queries)
2. `DECLARE` statements following naming conventions
3. A `USE [DatabaseName];` statement
4. SQL query body

Example:
```sql
Declare @Param_Name varchar(100);
Declare @Return_Count int;
Use MyDatabase;
Set @Return_Count = (Select Count(*) From Users Where Name = @Param_Name);
Select @Return_Count;
```

## Dependencies

Required NuGet packages, split by which package now carries them:
- `SQuiL.Core` (generator + provider-neutral runtime): `Microsoft.CodeAnalysis.CSharp`
  (build-only, via the `SQuiL.SourceGenerator` project it packs) - Roslyn APIs
  for source generation. **Pinned to 5.0.0**, the compiler in SDK 10.0.100: a newer
  reference stops older SDKs loading the generator (CS9057, no generated code); `Microsoft.Extensions.Configuration` - connection-string
  lookup; `System.Text.Json` - the param-sharding JSON shred (`SQuiLJson`).
- `SQuiL.SqlServer` (SQL Server provider, depends on `SQuiL.Core`):
  `Microsoft.Data.SqlClient` - SQL Server connectivity.
- `SQuiL.Sqlite` (SQLite provider, depends on `SQuiL.Core`):
  `Microsoft.Data.Sqlite` - SQLite connectivity. Targets `net10.0` only: Microsoft.Data.Sqlite 11
  ships no `netstandard2.0` build.
- `SQuiL.Postgres` (PostgreSQL provider, depends on `SQuiL.Core`): `Npgsql` -
  PostgreSQL connectivity. Targets `net10.0` only (TODO #25): Npgsql 7+ ships
  no `netstandard2.0` build, and a conditioned per-TFM pin was invisible to
  Renovate, which bumped it every run and broke restore with NU1202.
- `Microsoft.Extensions.DependencyInjection` - DI support (consumer-side, for
  the generated `AddSQuiL()` extension's registration).

### Package structure (`SQuiL.Core` + `SQuiL.SqlServer` split)

**Phase 3A (multi-DB via `ISqlDialect`) retired the single-package
`SQuiL.SourceGenerator` NuGet.** The distribution is now two packages:

- **`SQuiL.Core`** — packs the generator DLL (built from the
  `SQuiL.SourceGenerator` project) into `analyzers/dotnet/cs`, **and** its own
  runtime DLL (`IncludeBuildOutput`, the SDK default) into
  `lib/netstandard2.0` — the provider-neutral attributes, `SQuiLBaseDataContext`,
  `SQuiLResultType`, `SQuiLError`/`SQuiLException`/`SQuiLAggregateException`,
  and `SQuiLDialect`/`SQuiLDialectAttribute`.
- **`SQuiL.SqlServer`** — packs `SqlServerDataContext` and the
  `Microsoft.Data.SqlClient` plumbing. References `SQuiL.Core` via a packable
  `ProjectReference` (no `PrivateAssets="all"`), so installing `SQuiL.SqlServer`
  alone pulls `SQuiL.Core`'s **runtime DLL** in transitively like any normal
  NuGet dependency.

**The analyzer reaches every downstream project.** Measured 2026-10-12 (SQuiL.Core
1.0.0-beta.198, SDK 10.0.401), by checking `obj/generated` and the compiler's `/analyzer:` line:
the generator ran in App → LibB → LibA (two ProjectReference hops), in an App that only
PackageReferences a packed LibA whose nuspec says `exclude="Build,Analyzers"`, and in a project
referencing only `SQuiL.SqlServer`. The 2026-07-20 note that a transitive analyzer is never
loaded was wrong. Consumers should still reference `SQuiL.Core` directly, since that's the
documented setup, but nothing breaks if they don't. Everything SQuiL generates must therefore be
safe to emit in a project that merely references a SQuiL project: hence `[Embedded] internal`
(#28) and the internal `AddSQuiL()` (#30).

**Runtime deps are now normal NuGet dependencies — no manual mirroring.**
Every `PackageReference` on `SQuiL.Core.csproj` / `SQuiL.SqlServer.csproj` is a
real `<dependency>` in the packed nuspec and flows to consumers through the
ordinary NuGet dependency graph. (The old rule — "mirror any runtime
`PackageReference` from `SQuiL.Library.csproj` into `SQuiL.SourceGenerator.csproj`
by hand, because the library DLL was embedded rather than referenced" — no
longer applies; there is no more embedded-library packaging in this repo.)
The one thing that still needs care is the analyzer DLL itself
(`SQuiL.SourceGenerator.dll`/`.pdb`), which `SQuiL.Core.csproj` still packs
manually into `analyzers/dotnet/cs` via `<None Pack="true" PackagePath="...">`
entries, because analyzer content is never a `PackageReference`-driven
transitive dependency by design.

Test dependencies:
- `xunit.v3` (4.x) - Test framework, running on Microsoft.Testing.Platform
- `SGSnap.SourceGenerators` - Snapshot testing for generated code (built-in line diff; opens VS Code on a mismatch)

## Debugging

The source generator includes debugger launch code in `SQuiLGenerator.cs`:
```csharp
#if DEBUG
    if (!System.Diagnostics.Debugger.IsAttached)
        System.Diagnostics.Debugger.Launch();
#endif
```

This is commented out by default but can be enabled for debugging generation issues.

## Connection String Configuration

Generated data contexts expect connection strings in `IConfiguration`:
```json
{
  "ConnectionStrings": {
    "SQuiLDatabase": "...",
    "CustomName": "..."
  }
}
```

The `[SQuiLQuery]` attribute accepts an optional `setting` parameter to specify which connection string to use:
```csharp
[SQuiLQuery(QueryFiles.MyQuery, setting: "CustomName")]
public partial class MyDataContext { }
```

### Optional inheritance + dialect selection (`[SQuiLDialect]`, runtime base split)

**Runtime base split (Phase 3A, multi-DB via `ISqlDialect`):** `SQuiLBaseDataContext`
(`SQuiL.Core`) is now provider-neutral — it holds only `EnvironmentName`
resolution. Each provider package supplies its own runtime base class that
inherits from it and adds the ADO.NET plumbing: `SqlServerDataContext`
(`SQuiL.SqlServer`) `: SQuiLBaseDataContext` carries `ConnectionStringBuilder`,
`CreateConnection`, parameter construction, and the `CreateError(SqlException)`
seam (see "Error handling" below). Generated data contexts inherit the
*provider's* base class, not `SQuiLBaseDataContext` directly.

**Dialect selection — `[SQuiLDialect(SQuiLDialect.Sqlite)]`:** optional,
class-level attribute (`SQuiL.Core`) that picks which provider a data context
targets. `DialectRegistry.ResolveId`/`Resolve` (shipped, Phase 3B) implements
**provider-inference** resolution:
1. An explicit `[SQuiLDialect(...)]` on the class wins.
2. Otherwise, the **single referenced provider** package decides — scan
   `ReferencedProviderIds` (each dialect's `ProviderMetadataName` probed via
   `compilation.GetTypeByMetadataName`); exactly one provider ⇒ that dialect.
3. Otherwise (zero providers referenced), `SQuiLDialect.SqlServer` (dialect 0)
   is the default — **SP0038** then fires because that provider's base type is
   absent.
4. **2+ providers referenced with no `[SQuiLDialect]` ⇒ `Ambiguous` (`-1`) ⇒
   SP0039** ("specify `[SQuiLDialect(...)]`").

`SQuiLDialect` (enum) has two members: **`SqlServer` = dialect id 0**,
**`Sqlite` = dialect id 1**. `DialectRegistry`
(`SQuiL.SourceGenerator/SQuiL/Dialects/DialectRegistry.cs`) maps each id to its
generator-side `ISqlDialect` (`SqlServerDialect` / `SqliteDialect`), its
`ProviderMetadataName` (`SQuiL.SqlServerDataContext` / `SQuiL.SqliteDataContext`),
its `RuntimeBaseType()` (`SqlServerDataContext` / `SqliteDataContext`), and its
NuGet package id (`SQuiL.SqlServer` / `SQuiL.Sqlite`). If the resolved dialect's
runtime base type isn't referenced by the compilation, the generator reports
**SP0038** instead of letting a missing-base-type error surface as a cryptic
"type not found" (the context's constructor/base-class file is skipped so only
SP0038 shows).

**`ISqlDialect.RewriteOutputSelects` — the implicit scalar select alias
(SQL Server only).** This is the ONE transformation the generator applies
INSIDE the author's own query body (every other dialect seam only changes the
header/shred/type-map scaffolding around it). `SqlServerDialect.RewriteOutputSelects`
calls `ScalarSelectAliaser.Rewrite`, which scans the body text for a bare
single-scalar select — `Select @Return_Count;`, with no `As` alias, no
expression, no `From`, and not the assignment form (`Select @X = …`) — and
inserts a bracketed `As [<DeclaredName>]` right after the variable token (e.g.
`Select @Return_Count As [Count];`). Bracketing is unconditional (not just for
keyword collisions): `reader.GetName` strips brackets either way, so the
runtime shape key is unaffected, and it keeps the rewrite idempotent against
an author-written bracketed alias. Reason: a bare `@Return_X` reference
returns an UNNAMED column, so `SQuiLBaseDataContext.ShapeKey` (built from
`reader.GetName(i)`) can't match any generated `case "x:int":` label without
this. The rewrite also fires when the bare select is followed by another
statement or ends the file (semicolon is optional). `SqliteDialect`/
`PostgresDialect.RewriteOutputSelects` are no-ops — their scalars are
single-column temp tables selected by a real column name, so there is nothing
to alias. See `ScalarSelectAliaser.cs` + `SqlServerDialect.RewriteOutputSelects`
+ `SQuiLDataContext.cs`'s call site; ported to the editors as
`scalarAliasHints.ts` (SP0042 hint) / `lintMultiScalarSelect` (SP0041) in
`parser.ts`, and `LintScalarAliasHint`/`LintMultiScalarSelect` in both
`SQuiLLinter.cs` copies.

**SQLite dialect (Phase 3B) — `SqliteDialect` + `SQuiL.Sqlite`.** A consumer
references BOTH `SQuiL.Core` AND `SQuiL.Sqlite` (EF-Core reference-both model;
analyzers don't flow transitively). `SqliteDataContext : SQuiLBaseDataContext`
(package `SQuiL.Sqlite`, depends on `Microsoft.Data.Sqlite`) carries the
provider plumbing and `CreateError(SqliteException)`. The generated surface is
**identical in shape** across dialects (`Process<Query>Async` →
`SQuiLResultType<Response>`; `<Query>Request`/`<Query>Response`; row records in
`<Ctx>.Models`; `AddSQuiL()`); only the emitted SQL, base class, `using`
(`Microsoft.Data.Sqlite`), and exception (`SqliteException`) differ.

- **`ISqlDialect` reshaping** — SQLite drives per-dialect members
  (`SQuiL.SourceGenerator/SQuiL/Dialects/ISqlDialect.cs`,
  `SqliteDialect.cs`): declaration form (`Create Temp Table x (...)` +
  `Drop Table If Exists` vs T-SQL `Declare @x table(...)`); body boundary
  (positional first-non-header statement; `DatabaseDirective(catalog)` → empty,
  no `Use`); header/sample detection (bare-name param-table DML vs `@`-prefixed);
  input shred (`json_each`/`json_extract` vs `OpenJson … With(...)`); the whole
  type map; exception type; usings; runtime base. The CLR half is per-dialect
  too (SQLite `INTEGER` → `long` ≠ T-SQL `int` → `int`) — this supersedes the
  3A "CLR half stays neutral" note; `ISqlDialect` was left unfrozen for exactly
  this.
- **Option-4 header model** — the header is a leading run of native
  `Create Temp Table <Prefix>_<Name> ( ... )` statements; the `@`-prefix
  direction/cardinality convention carries onto the temp-table NAME
  (`Params_`/`Param_` inputs, `Returns_`/`Return_` outputs; singular =
  object/scalar, plural = list; a **single-column** temp table ⇒ a scalar).
  Native SQLite column constraints (`Primary Key`, `null`/`not null`,
  `default`) — no invented markers; nullability + nested-object-key rules carry
  over unchanged. **Params (inputs) must precede Returns (outputs)** — SP0040
  (error in SQLite). Special variables are single-column temp tables named
  exactly `Debug`/`EnvironmentName`/`AsOfDate`/`SuppressDebug`.
- **Body boundary + sample-DML stripping** — the body boundary is the first
  statement that is neither a `Create Temp Table` nor a population
  (`Insert`/`Update`/`Delete`) of a declared **param** temp table; everything
  from there is emitted verbatim. Sample DML into a param temp table is
  **stripped** at generation and replaced by the `json_each` shred (symmetric
  with the SQL Server `@Var`-DML → `OPENJSON` strip). The file runs as-is in a
  SQLite shell. See `SqliteDialect.TableVariableDeclaration`/`ScalarVariableDeclaration`/
  `ShredStatement`/`ShredParamName` and the tokenizer's `SqliteCreateTempTable`/
  `SqliteParamTableDmlStatement`/`SqliteBodyBoundary`.
- **SQLite type map** (`SqliteDialect` owns the whole map; reader accessor +
  `SqliteType.*` param + CLR type):

  | SQLite declare | C# | Reader | Param |
  |---|---|---|---|
  | `INTEGER` | `long` | `GetInt64` | `SqliteType.Integer` |
  | `TEXT` | `string` | `GetString` | `SqliteType.Text` |
  | `REAL` | `double` | `GetDouble` | `SqliteType.Real` |
  | `BLOB` | `byte[]` | `GetFieldValue<byte[]>` | `SqliteType.Blob` |
  | `NUMERIC` / `DECIMAL` | `decimal` | `GetDecimal` | `SqliteType.Text` |
  | `BOOLEAN` | `bool` | `GetBoolean` | `SqliteType.Integer` |
  | `DATE` / `DATETIME` | `System.DateTime` | `GetFieldValue<DateTime>` | `SqliteType.Text` |
  | `GUID` / `UNIQUEIDENTIFIER` | `System.Guid` | `GetFieldValue<Guid>` | `SqliteType.Text` |

  Nullability follows the unified rule. `byte[]`/`BLOB` round-trips through the
  JSON shred as bare uppercase hex (shared `SQuiLBinaryJsonConverter`), decoded
  with SQLite's `unhex()` (SQLite ≥ 3.41; Microsoft.Data.Sqlite bundles 3.49.1).
  A per-dialect `KeyParity` test guards build==runtime `NormalizeType`.
- **Editors are dialect-aware** — each editor discovers a `.squil` file's
  dialect from the owning `.csproj`'s SQuiL provider `PackageReference`
  (`SQuiL.Sqlite` vs `SQuiL.SqlServer`), with `[SQuiLDialect]` as the override
  in multi-provider projects. **SSMS** opens `.squil` standalone with no project,
  so it **defaults to the SqlServer vocabulary** (SSMS is a SQL Server tool;
  SQLite authoring happens in VS Code / VS). The type recognizer, hover, "Invalid
  Type" diagnostics, completion, and the SP0040 ordering squiggle all switch on
  the resolved dialect. The Insert-Sample-Data command emits dialect-appropriate
  DML (`Insert Into <ParamTable> Values(...)` for SQLite).

**PostgreSQL dialect (Phase 3D) — `PostgresDialect` + `SQuiL.Postgres`, dialect
id 2.** A near-twin of SQLite: same `Create Temp Table` Option-4 header, same
positional body boundary, same sample-DML-stripped-and-replaced-by-a-shred
model. Rather than duplicating the SQLite header machinery, the tokenizer's
SQLite-specific recognition (`SqliteCreateTempTable`/
`SqliteParamTableDmlStatement`/`SqliteBodyBoundary`) was generalized to fire
for any dialect implementing the marker interface `ITempTableHeaderDialect :
ISqlDialect` (`SQuiL.SourceGenerator/SQuiL/Dialects/ITempTableHeaderDialect.cs`)
— both `SqliteDialect` and `PostgresDialect` implement it — so one code path
serves two dialects; only the emitted leaf strings (types, shred, casing)
differ per dialect via `ISqlDialect`.

- A consumer references BOTH `SQuiL.Core` AND `SQuiL.Postgres` (same
  reference-both model). `PostgresDataContext : SQuiLBaseDataContext`
  (package `SQuiL.Postgres`, depends on `Npgsql`) carries the provider
  plumbing and `CreateError(NpgsqlException)`. `SQuiL.Postgres` **targets
  `net10.0` only** (one unconditioned Npgsql pin), unlike `SQuiL.Core`/
  `SQuiL.SqlServer`, which target `netstandard2.0`. Do not
  re-add a `netstandard2.0` leg: Npgsql dropped it after 6.0.
- **Input shred — `json_to_recordset`, not `json_each`.** Unlike SQLite's
  untyped `json_each`, PostgreSQL's `json_to_recordset(@json) AS x(col type,
  …)` needs an explicit TYPED column list to shred a JSON array into rows —
  structurally the OPENJSON-WITH analogue, not the SQLite analogue. Shape:
  `Insert Into <TempTable>(Col1, Col2, …) Select x."Col1", x."Col2", … From
  json_to_recordset(@__json_<Name>) AS x("Col1" <pgtype1>, "Col2" <pgtype2>,
  …);`. A `bytea` column is declared `text` in the `AS` list (it arrives as a
  hex string) and decoded in the `SELECT` with `decode(x."Col", 'hex')` — the
  PG analogue of SQL Server's `Convert(varbinary(N), col, 2)` and SQLite's
  `unhex(…)`.
- **Identifier casing — Option B (bare + normalize), Paul's ruling
  2026-08-01.** PostgreSQL folds unquoted identifiers to lowercase; SQuiL
  still emits everything **bare** (temp-table DDL, insert target, the whole
  author-facing body) so a PostgreSQL `.squil` reads identically to a SQL
  Server/SQLite one — no quoting in the author's hands. The **one** place
  SQuiL quotes an identifier is the `json_to_recordset` `AS`-column-list
  (`"Col1" int4, …`), required so PostgreSQL matches the PascalCase JSON keys
  the shared `SQuiLJson`/`SQuiLBinaryJsonConverter` serializer emits; it never
  leaks into the author-facing surface. Because PostgreSQL's reader reports
  lowercased column names (e.g. `personid`), **result routing is
  case-insensitive for PostgreSQL** — the build-time shape key (`PersonID`)
  still matches. This case-insensitive fold is exactly the kind of
  normalization that could mask a build-vs-runtime routing mismatch (the
  Phase 3B "C1" lesson — see below), so the PostgreSQL `KeyParityTests` rows
  derive the runtime provider type name from a **live Npgsql reader**
  (`GetDataTypeName` against a real container), never a hand-fed literal, and
  at least one round-trip fact routes `uuid`/`boolean`/`timestamp` end to end.
- **PostgreSQL type map** (`PostgresDialect` owns the whole map; also
  enforced identically by `PostgresDataContext.NormalizeType` at runtime,
  guarded by `KeyParityTests`):

  | PostgreSQL type(s) | C# |
  |---|---|
  | `int4`/`int`/`integer` | `int` |
  | `int8`/`bigint` | `long` |
  | `int2`/`smallint` | `short` |
  | `text`/`varchar`/`character varying`/`char`/`bpchar`/`json`/`jsonb` | `string` |
  | `bytea` | `byte[]` |
  | `uuid` | `System.Guid` |
  | `boolean`/`bool` | `bool` |
  | `timestamp`/`timestamp without time zone` | `System.DateTime` |
  | `timestamptz`/`timestamp with time zone` | `System.DateTimeOffset` |
  | `date` | `System.DateOnly` |
  | `time`/`time without time zone` | `System.TimeOnly` |
  | `numeric`/`decimal`/`money` | `decimal` |
  | `real`/`float4` | `float` |
  | `double precision`/`float8` | `double` |

  Note `PostgresDataContext.NormalizeType` strips a trailing parenthetical
  facet (e.g. `character varying(100)` → `character varying`, `numeric(18,
  2)` → `numeric`) before switching, because Npgsql's live
  `GetDataTypeName` includes length/precision facets that the build-time
  shape key never carries.
- **Live round-trips** — `SQuiL.Tests/Postgres/**` (header, shred,
  nested-object, transaction snapshot tests) plus Testcontainers-based live
  round-trip tests (`postgres` image; Podman preferred, Docker fallback)
  covering param/null/blob fidelity, result-set routing, and error
  surfacing — mirroring the Phase 3B SQLite round-trip pattern
  (`AddSQuiL()` DI, `Process…Async` → `TryGetValue`).
- **Editors are dialect-aware** for PostgreSQL exactly as for SQLite (types,
  `Create Temp Table` header/completion, grammar type keywords, `.csproj`
  discovery via a `SQuiL.Postgres` `PackageReference`); all three C# editor
  copies (SSMS + Visual Studio, byte-identical modulo namespace) and VS Code
  build/test clean.
- **No new diagnostic id.** PostgreSQL reuses SP0038 (missing provider
  package)/SP0039 (ambiguous dialect)/SP0040 (params-before-returns, error
  for PostgreSQL as a temp-table dialect) unchanged. Next free id is now
  **SP0047** (SP0041–SP0046 have since been taken by later features; see
  "Diagnostic IDs" above).

Inheriting the provider base class explicitly is **not required**. When the context class declares no constructor of its own, the generator emits a `<Ctx>.Constructor.g.cs` file that supplies:

```csharp
public partial class MyDataContext : SqlServerDataContext
{
    public MyDataContext(IConfiguration Configuration) : base(Configuration) { }
}
```

Declaring **any** constructor (primary or ordinary) on the class opts out — the generator skips the constructor file, and the hand-written constructor must chain `: base(configuration)`. The class must still be `partial` (diagnostic **SP0006**). The explicit form — `public partial class MyDataContext(IConfiguration Configuration) : SqlServerDataContext(Configuration) { }` — is still valid and compiles unchanged (backward-compatible). **SP0010** was freed by this change, then went through the trailing-only column-default error and a free-pool stint, and is now **TAKEN by the editor-only nullability hint** (see Diagnostic IDs / Nullability rule below).

### Error types now provider-neutral (`SQuiLError`/`SQuiLException` → `DbException`)

`SQuiLError`/`SQuiLException` (`SQuiL.Core`) used to expose a
`Microsoft.Data.SqlClient.SqlException` directly (`AsSqlException()`). They
now expose the ADO.NET-standard `System.Data.Common.DbException?` instead —
`SQuiLError.AsDbException()` (renamed from `AsSqlException()`); `SQuiLException`
is itself a `DbException` and exposes the same value via its `Exception`
property. Each provider's `CreateError` seam (e.g.
`SqlServerDataContext.CreateError(SqlException e)`) builds the provider-neutral
`SQuiLError` and attaches the concrete exception via the internal
`SQuiLError.WithException(DbException?)`, so `SQuiL.Core` never references a
provider-specific exception type. `SQuiLAggregateException` is unchanged.

### Nullability rule (unified — applies to both scalars and table columns)

**One rule, two mechanisms:** a column or scalar is non-nullable UNLESS opted
into nullable. Reference types (`string`, `byte[]`) are **never** auto-`?`.
**Scalars use `= null`; table columns use markers.** A scalar `Declare` cannot
carry a `null`/`not null` clause (invalid T-SQL) — express nullability with an
`= null` initializer. A scalar cannot be both nullable and carry a non-null
default (the old `int null = 5` combo is gone — declaring a scalar `null` or
`not null` marker is now build error **SP0037**). Table-variable COLUMNS keep
the valid-T-SQL `null` / `not null` markers (`table(Col int null)` / `not
null`); an explicit `null` marker on a column wins even alongside a default
value.

**Scalars:**

| Declaration | C# type |
|---|---|
| `@Param_X int` (no `= null`) | `int X { get; set; }` (non-nullable, required) |
| `@Param_X int = null` | `int? X { get; set; }` (nullable, no initializer) |
| `@Param_X int = 5` (default) | `int X { get; set; } = 5` (non-nullable) |
| `@Param_Name varchar(10)` (ref type) | `required string Name { get; set; }` (never auto-`?`) |
| `@Param_Name varchar(10) = null` | `string? Name { get; set; }` (nullable) |
| `@Param_X varbinary(max)` | `required byte[] X { get; set; }` (never auto-`?`) |
| `@Param_X varbinary(max) = null` | `byte[]? X { get; set; }` (nullable) |

**`required` on request reference types (CS8618 fix).** A request scalar that would otherwise raise
CS8618 — non-nullable `string`/`byte[]`, no default — is emitted `required`, so a caller that omits
it gets CS9035. Value types and response properties never get it. The generator emits it only when
the consumer has C# 11+ and `RequiredMemberAttribute`/`CompilerFeatureRequiredAttribute`
(`SQuiLGenerator.SupportsRequiredMembers`); otherwise the plain property. The snapshot harness's
compilation has no BCL, so snapshots never show `required`: `RequiredRequestMemberTests` compiles
against real .NET references instead. Mirrored in all three previews.

**Table columns** (unchanged — `null`/`not null` markers, valid T-SQL in a
`table(...)` column list):

| Declaration | C# type |
|---|---|
| `table(X int)` (no marker) | `int X` (non-nullable) |
| `table(X int null)` | `int? X` (nullable) |
| `table(X int not null)` | `int X` (non-nullable) |
| `table(X int null = 5)` (null marker + default) | `int? X = 5` (nullable wins) |

The non-nullable-by-default *rule* is shared between scalars and table
columns — only the *syntax* used to opt into nullable differs: scalars use an
`= null` initializer, table columns use `null`/`not null` markers.

**List and object result-set types:**
- `@Returns_X table(...)` → `List<XTable>? X { get; set; }` on `*Response`
  with **NO** `= []` initializer. Null when the result set is absent, `[]` when
  returned empty, `[...]` when 1+ rows.
- `@Params_X table(...)` → `List<XTable>? X { get; set; } = []` on `*Request`
  (input lists KEEP `= []`).
- `@Return_X table(...)` → `XObject? X { get; set; } = default!` on `*Response`.
  Null when absent/0-row, the object when exactly 1 row; 2+ rows throws.

**Editor-only hint — SP0010:**
- **Scalars:** every unmarked scalar (no `= null`) gets a low-severity nudge:
  "No `= null` — generated C# is non-nullable `<csType> <name>`. Add `= null`
  to make it nullable."
- **Table columns (unchanged):** every unmarked column (no `null` or `not
  null` in the declare) gets: "No null/not null marker — generated C# is
  non-nullable …; add `not null` to confirm, or `null` to make it nullable."

VS Code uses Hint severity; the C# extensions use Info (their enum has no
Hint). SP0010 is **editor-only — NOT a build/generator diagnostic**.

### Table-column defaults (any position — hybrid record)

A table-variable column may declare a SQL `default` in **any** position. The
generator produces a **hybrid record**: non-defaulted columns become positional
constructor parameters (SQL relative order preserved), and defaulted columns
become `public <type> <Name> { get; init; } = <value>;` properties. Example:

`@Params_Rows table(RowID int, Amount decimal(18,2) default 1.5, Qty int, Note varchar(50) default 'hello')`

generates:

```csharp
public partial record Rows(int RowID, int Qty)
{
    public decimal Amount { get; init; } = 1.5m;
    public string Note { get; init; } = "hello";
}
```

Construct with `new Rows(1, 5)` or override defaults with
`new Rows(1, 5) { Amount = 2.5m, Note = "x" }`. Tables with no defaults
emit a plain positional record (unchanged). Default values are mapped via the
per-type `Token.CSharpValue` mapping (decimal gets an `m` suffix, dates/guids
are parsed, strings quoted). Numeric literals may be fractional (`NumberRegex`
accepts `\d+(\.\d+)?`).

### Nested objects (output)

Containment between two linked table blocks is governed by four rules
(**R0–R4**; full rationale in
`docs/superpowers/specs/2026-08-25-nested-objects-containment-direction-design.md`):

- **R0 — relationship.** A key *name* identifies a relationship; exactly one
  block may declare `Primary Key` on that name (the "one" side). A second
  owner is build error **SP0033** (reused id). Every other block carrying a
  column of that name is a "many" side.
- **R1 — containment.** **Declaration order decides**: for any two linked
  blocks, the earlier-declared one is the container, the later-declared one
  nests into it. An edge is a **child** edge when the nested block CARRIES
  the FK (today's classic direction); an **embed** edge when the nested block
  OWNS the key as its own Primary Key (a lookup being embedded).
- **R2 — cardinality.** A child's `@Return_`/`@Returns_` prefix decides
  object vs list, unchanged. An **embed is always a single object**,
  regardless of prefix — a PK match is to-one by definition.
- **R3 — multiple containers.** A PK owner may be embedded into several
  containers at once (a **shared lookup** — see `SharedLookup` fixture). An
  FK carrier linked to several containers is a **junction**: it keeps only
  its earliest-declared container and the rest invert into embeds — this is
  how many-to-many falls out with no dedicated syntax (see `ManyToManyJunction`:
  `Student` holds `List<Enrollment>`, each `Enrollment` embeds one `Course`).
  Resolution iterates to a fixed point. The inversions can still close a
  cycle in a valid-looking file, which is **SP0034** (reorder the
  declarations to fix it).
- **R4 — FK elision.** When a block is **embedded**, the container's matching
  FK column is removed from the generated record entirely (reachable as
  `container.Embed.Key`). The SQL column is untouched — still declared,
  selected, and populated. Elision applies ONLY to the embed direction; the
  classic child direction keeps its FK column unchanged.

**Root-only response reshaping** (unchanged from before R0–R4): only ROOT
blocks — ones nothing else contains — stay top-level `<Query>Response`
properties. A child nests as `List<<Ctx>.Models.<Child>>? <Child>` (list) or
`<Ctx>.Models.<Child>? <Child>` (object); an embed nests the same way but
always as the object form, with the container's positional record
constructor columns-only (R4 — no elided FK parameter). The
`Process…Async`/`SQuiLResultType<Response>`/`TryGetValue` calling convention
is unchanged.

**Transport.** The child-direction stitch is unchanged
(`parent.Child = __Child.Where(c => c.FK == parent.PK)...`). For an embed,
R4 removes the FK property from the row, so the reader also appends the raw
FK value to an index-aligned parallel list (`__Container__FKColumn`), and the
stitch walks by index instead of by property. See
`EmbeddedLookupDataContext.g.verified.cs` for the parallel-list shape. A
parent row with zero matching children keeps today's semantics (empty list
`[]` for a child, `null` for an unmatched embed).

**Diagnostics:** SP0033 (build error, reused — duplicate Primary Key owner),
SP0034 (build error — PK/FK cycle, reachable when R3's inversions close a
loop; reorder the declarations), SP0035 (editor-only Hint/Info — orphaned PK, now counting edges in either
direction so an embedded lookup is never falsely flagged), SP0045
(editor-only Hint/Info — explains which way each edge nests and why). See
"Diagnostic IDs" above for the full narrative. Graceful degradation: a file
with no PK/FK links generates today's flat response, unchanged.

**Worked example** — a transcript with a list of institutions, each with a
list of courses (unaffected by R0–R4: the container is still declared first
in every existing fixture):

```sql
Declare @Return_Transcript table(TranscriptID int Primary Key, IssueDate date);
Declare @Returns_Institution table(InstitutionID int Primary Key, TranscriptID int, SchoolName varchar(50));
Declare @Returns_Course table(CourseID int, InstitutionID int, Title varchar(50));
Use [Db];
Insert Into @Return_Transcript Select TranscriptID, IssueDate From T;
Insert Into @Returns_Institution Select InstitutionID, TranscriptID, SchoolName From I;
Insert Into @Returns_Course Select CourseID, InstitutionID, Title From C;
Select * From @Return_Transcript;
Select * From @Returns_Institution;
Select * From @Returns_Course;
```

`Institution` links to `Transcript` via `TranscriptID`; `Course` links to
`Institution` via `InstitutionID`. Only `Transcript` is a root, so it's the
only property left on the Response — everything else nests:

```csharp
public partial record MyQueryResponse
{
    public TestCase.Models.Transcript? Transcript { get; set; } = default!;
}

public partial record Transcript(int TranscriptID, System.DateOnly IssueDate)
{
    public List<TestCase.Models.Institution>? Institution { get; set; }
}

public partial record Institution(int InstitutionID, int TranscriptID, string SchoolName)
{
    public List<TestCase.Models.Course>? Course { get; set; }
}

public partial record Course(int CourseID, int InstitutionID, string Title);
```

See `SQuiL.Tests/NestedObjects/**/*.g.verified.cs` for ground truth on every
generated shape — classic child nesting in `ThreeLevelListNesting/` and
`EmbeddedObjectChild/`; R0–R4 in `EmbeddedLookup/` (single embed, parallel-key
stitch), `SharedLookup/` (one PK owner embedded into two containers), and
`ManyToManyJunction/` (junction keeps its earliest container, inverts the
rest — `Student`/`Enrollment`/`Course`).

### Nested objects (input)

The INPUT mirror of the section above: R0–R4 apply identically to
`@Param*`/`@Params*` table blocks, as a SEPARATE graph from the OUTPUT one —
an OUTPUT link never affects the INPUT graph and vice versa (two independent
calls to `SQuiLKeyGraph.Build`, one per side).

**Root-only request reshaping.** Only ROOT input blocks stay top-level
`<Query>Request` properties. A child nests as before — a LIST child KEEPS its
`= []` initializer, an OBJECT child gets none. An **embed nests as a settable
object member with no initializer**, same as an object child, and (R4) its
container's positional record constructor drops the elided FK parameter.

**Child-direction key synthesis (unchanged).** For a classic child, callers
never populate the PK/FK columns — the generator synthesizes them at flatten
time: an integer-family key gets a 1-based sequential value per table, a
`uniqueidentifier` key gets `Guid.NewGuid()`, copied down into the child's FK
column before serializing through `AddJsonParameter`/OPENJSON.

**Embed-direction flatten (R4, new) — copy up, then dedup.** An embed's key
is never synthesized; the caller supplies it on the embedded object. The
flatten copies the FK value UP from the embedded object into the container's
flat row (`structure.Contact?.ContactID`, the inverse of the child
direction's copy-down), and collects embedded rows into their own flat list
**deduplicated by primary key** (column-wise comparison of declared columns,
not `record.Equals` — see `EmbeddedLookupInputDataContext.g.verified.cs`).
Same PK + identical column values collapses to one row; same PK + conflicting
values throws (`"Conflicting values supplied for <Name> with <Key> '...'."`).
A repeated row is also compared on the keys its OWN embeds would copy up, so
two identical but separate instances (the normal shape of a deserialized
request) dedup cleanly, while the same row pointing at two different nested
lookups throws that same conflict (see `ChainedEmbedInput`). A null embed on a
NOT NULL key throws (`InvalidOperationException`, "... is required: it
supplies the not-null <Column> column."); a second, distinct instance with
the same key that carries its own classic nested children (a non-empty list
or a non-null object child) throws `InvalidOperationException`
("... was supplied twice with nested children; reuse one <Name> instance.")
— see `EmbeddedLookupWithChildInput` fixture. A classic child of an embedded
lookup receives the lookup's caller-supplied key as its FK (nothing is
synthesized for that edge).

**Diagnostics:** SP0033/SP0034/SP0035/SP0045 all apply to the INPUT graph
exactly as described above (independent gating — see "Diagnostic IDs").
**SP0036** additionally fires, but **child-direction only** — an embed's key
is caller-supplied, never synthesized, so an embed with e.g. a `varchar` key
never trips it (see `SharedLookupInput`/`EmbeddedLookupInput` fixtures,
which use `varchar` keys precisely to prove this).

**Worked example** — an order with a list of shipments (int keys synthesized
at flatten time; caller never sets `OrderID`/`ShipmentID`):

```sql
Declare @Param_Order table(OrderID int Primary Key, CustomerName varchar(50));
Declare @Params_Shipment table(ShipmentID int Primary Key, OrderID int, Carrier varchar(50));
Use [Db];
Insert Into dbo.Orders Select OrderID, CustomerName From @Param_Order;
Insert Into dbo.Shipments Select ShipmentID, OrderID, Carrier From @Params_Shipment;
```

```csharp
public partial record MyQueryRequest
{
    public TestCase.Models.Order? Order { get; set; } = default!;
}

public partial record Order(int OrderID, string CustomerName)
{
    public System.Collections.Generic.List<TestCase.Models.Shipment>? Shipment { get; set; } = [];
}

public partial record Shipment(int ShipmentID, int OrderID, string Carrier);
```

See `SQuiL.Tests/NestedObjects/ThreeLevelInputNesting/`,
`GuidKeyInputNesting/`, `EmbeddedObjectChildInputNesting/`, and
`UnsupportedLinkTypeInput/` for classic child-direction ground truth (int
sequential keys, guid keys, object children, and the SP0036 error path
respectively). For R0–R4: `EmbeddedLookupInput/` (copy-up + dedup),
`SharedLookupInput/` (one embed shared by two containers),
`ManyToManyJunctionInput/` (junction inversion), and
`EmbeddedLookupWithChildInput/` (the reused-instance-with-children throw).

**SP0010 is TAKEN** (since the nullability-unification feature) — it is the
editor-only Hint that fires on any unmarked column/scalar declare. For
scalars: no `= null` initializer. For table columns (unchanged): no `null` or
`not null` marker. It is NOT a build/generator diagnostic. SP0023–SP0029 taken by
the DML-transactions feature; SP0030/SP0031 taken by the shape-detection
feature; SP0032 taken by the timestamp-as-input check; SP0033/SP0034 taken by
the nested-objects key-graph diagnostics (SP0033 reused — duplicate Primary
Key owner, R0; SP0034 — PK/FK cycle, reachable via R3 inversions;
both OUTPUT and INPUT graphs); SP0035 taken by the editor-only orphaned-PK
hint (both graphs, now counting edges in either direction — R1/R3); SP0036
taken by the nested-INPUT unsupported-key-type check, child-direction only
(see Diagnostic IDs above); SP0037 taken by the scalar-nullability-marker
check (a scalar `null`/`not null` marker is invalid — use `= null`); SP0038
taken by the multi-DB missing-provider-package check; SP0039 taken by the
ambiguous-dialect check (2+ providers, no `[SQuiLDialect]`); SP0040 taken by the
params-before-returns ordering check (error for temp-table dialects — SQLite
and PostgreSQL — warning elsewhere). PostgreSQL (Phase 3D, dialect id 2) added
no new diagnostic id — it reuses SP0038/SP0039/SP0040 unchanged. SP0031 is now
also extended to scalar outputs (a mismatched written alias warns). SP0041
(build error, every dialect — a multi-scalar `Select` can't be routed) and
SP0042 (editor-only Hint/Info — the generator's implicit scalar alias) are
taken by the implicit-scalar-select-alias feature. SP0043 (build error, every
editor squiggle — a plural prefix on a scalar declare) is taken by the
plural-scalar-declare check. SP0044 (build error + all 3 editors — a bare scalar
`Select` followed by the ambiguous `throw`/`go`, which is both a statement starter
and a legal AS-less alias) is taken by the ambiguous-scalar-alias check.
SP0045 is taken by the editor-only containment-direction hint (R1/R3 — explains which way
each nested-object edge nests and why). SP0046 (build error — two SQuiL assemblies reduce to
the same `AddSQuiL<Asm>()` registration class) is taken by cross-assembly DI registration (TODO #30).
Next free id: **SP0047**.

## Special Handling

- **Identifiers starting with SQL keywords**: The generator adds special handling for cases where an identifier starts with a keyword (see test for USE keyword)
- **SQL → C# type map**: `int`/`bigint`/`smallint`/`tinyint` map to `int`/`long`/`short`/`byte` respectively (all fixed-width integer types, each with its own `SqlDbType`). `real` maps to `float` (distinct from `float`, which maps to `double`). `money`/`smallmoney` map to `decimal` (each with its own `SqlDbType`). `smalldatetime` maps to `System.DateTime` alongside `datetime`/`datetime2`. `xml` maps to `string`. `image` maps to `byte[]` (`SqlDbType.Image`). `timestamp`/`rowversion` map to `byte[]` and are **output-only** — declaring one as an input (`@Param_`/`@Params_` scalar or input-table column) is build error **SP0032**, since the value is server-generated and read-only.
- **datetimeoffset → DateTimeOffset**: `datetimeoffset` maps end-to-end to C# `System.DateTimeOffset` (read via `GetFieldValue<DateTimeOffset>`, parameterized as `SqlDbType.DateTimeOffset`). `datetime` / `datetime2` / `smalldatetime` map to `System.DateTime`.
- **time → TimeOnly**: `time` maps to `System.TimeOnly` (not `TimeSpan`).
- **Binary data**: `varbinary`/`binary`/`image`/`timestamp`/`rowversion` map to `byte[]`; nullability follows the unified rule — `byte[]` is non-nullable by default, `byte[]?` only with an explicit `null` marker (timestamp/rowversion output columns follow the same rule).
- **Nullability**: See the "Nullability rule (unified)" section under SQuiL naming conventions.
- **Blank lines between data**: Adds formatting for better readability in generated code
