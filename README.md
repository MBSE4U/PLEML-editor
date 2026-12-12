# PLEML Editor

A web-based editor for PLEML feature models in SysML v2 textual notation. It runs entirely in the browser: the [sysmlv2](https://github.com/Open-MBEE/sysml-toolkit) WebAssembly engine of Open-MBEE parses and checks the model locally, and nothing is uploaded to a server.

Version 1 creates, reads and writes `.sysml` files. The architecture is prepared for a later version that works on a model in a SysML v2 API (Systems Modeling API) repository.

## Three editors on one model

The editor offers three views of the same model, switched with **Diagram | Form | Text**. They share one selection, and every change is saved to the `.sysml` text.

**Diagram.** A feature diagram, not SysML notation, meant to be read without SysML knowledge:
- Features are boxes, from the feature tree on the left to the details on the right.
- A filled dot marks a mandatory feature, a hollow dot an optional one.
- Alternatives are drawn in orange; the label at their general feature says how many a product picks, e.g. "pick 1–2".
- Constraints are dashed arrows: requires (blue), excludes (red ⊗) and implies (purple).
- **Feature model mode:** select a feature, then add features, alternatives, constraints and configurations. Double-click (or F2) renames a feature; Del deletes it.
- **Configuration mode** (Show ▸ Configuration: …): selected features are green and unselected ones fade out. Implied features have a dashed outline; a selected nested feature or alternative implies its parent or general feature.
  - Click a feature to select or deselect it.
  - Violated constraints turn red and are listed with an explanation.
- Pan with the mouse, zoom with the wheel or the buttons, and press Fit to show everything.

**Form.** A form for the selected element:
- **Feature model:** a configuration matrix with features as rows and configurations as columns. Each checkbox selects or deselects a feature in a configuration, and each column shows whether its constraints are satisfied.
- **Feature:**
  - name (rename) and kind (mandatory, optional, one or more, any number)
  - alternatives and nested features
  - constraints, which you can add or remove
  - the configurations that select the feature
  - delete
- **Configuration:** a feature checklist with the constraint check result.
- **Constraint:** the kind and the operands, with remove.

**Text.** The SysML v2 textual notation, with syntax highlighting, line numbers, auto-indent and snippets for PLEML elements (Insert menu).

Commands from the diagram and the form are single undoable steps (**Undo / Redo**, Ctrl+Z / Ctrl+Y outside the text editor). Renaming a feature also renames:
- the references to it in the feature model (constraints, configurations, alternatives)
- qualified references in your other open documents, such as the feature bindings of shared assets

## Files and checks

- **Create** a new feature model from a template, or an empty SysML v2 file (File ▸ New).
- **Read** `.sysml` files from your computer (File ▸ Open, several at once), or open the examples of this repository.
- **Write** back to the opened file (Chrome and Edge, via the File System Access API), or save as a download in other browsers.
- **SysML check (sysmlv2 engine):** all open documents are parsed and checked together with the PLEML library and the SysML v2 standard library. The check covers:
  - syntax
  - name resolution
  - semantic rules, e.g. multiplicity bounds, or feature values that cannot conform to the declared type

  Findings appear in the Problems panel and are marked in the text. A document with a syntax error is repaired for the model, leaving out the broken member, so the diagram and the form keep working while you type.
- **Configuration check (PLEML editor):** the SysML engine does not evaluate the PLEML feature constraints, so the editor evaluates them itself on the PLEML model. It checks the REQUIRES, XOR and IMPLIES constraints of each configuration, taking implied features into account. The result appears in the diagram and the form; it is not a SysML-level verification.
- **Drafts:** open documents are kept in the browser's local storage, so they survive a reload. Files remain the source of truth.

## Run

The editor is a static web app without a build step. It needs a local copy of the SysML engine, which you download once (it is not committed):

```bash
node tools/fetch-engine.mjs        # downloads the engine into vendor/
npx http-server . -p 8080          # then open http://localhost:8080/
```

The editor loads the PLEML library from `../PLEML.sysml` and the examples from `../Examples/` and `../Test/`. These paths work when the editor directory sits inside the PLEML repository and you serve the PLEML repository root. Otherwise, the editor loads the PLEML library from GitHub (via jsDelivr), and the Examples menu is not available.

Opening `index.html` as a file does not work, because browsers do not run module workers from `file://` URLs. Build the standalone file for that instead (see below).

### Standalone file (no web server)

To use the editor without a web server, for example offline or to pass it on as a single file, build it as one HTML file:

```bash
node tools/build-standalone.mjs     # writes dist/pleml-editor.html (about 16 MB)
```

Open the file in Chrome or Edge by double-clicking it. It needs no network access, because it contains:
- the editor code and styles
- the SysML engine with the prepared SysML v2 standard library, checked against the hashes in `src/config.js` at build time and again in the browser
- the PLEML library and the examples
- the license texts

The build takes the engine from the local copy in `vendor/` if present, and downloads it from the GitHub release otherwise. It reads the library and the examples from the PLEML repository: the parent directory or `../PLEML`, or a directory given with `--pleml <dir>`. If it finds none, it downloads them from GitHub. Use `--out <file>` to change the output file.

Saving back to the opened file works in Chrome and Edge, as in the served editor. Drafts are kept in the browser's local storage. Chrome and Edge share that storage among all files opened from disk.

### The SysML engine

The editor checks the model with **sysmlv2**, the SysML v2 toolkit of Open-MBEE ([sysml-toolkit](https://github.com/Open-MBEE/sysml-toolkit), crate `sysmlv2-wasm`), compiled to WebAssembly. It runs in a Web Worker, so typing stays responsive. Your model is not uploaded.

The engine comes from the release asset `sysml-wasm-<version>.tgz` of the package `@sysml/wasm`. The package is published on GitHub only, and browsers cannot download GitHub release assets (no CORS headers). So the served editor loads the local copy in `vendor/`, and the standalone file embeds it.

- **Integrity:** `tools/fetch-engine.mjs` checks the release against its published SHA-256. Before running the engine, the editor checks each file against its SHA-256 in `src/config.js`. This also works on plain-HTTP addresses such as `http://192.168.x.x:8080`, where browsers offer no Web Crypto.
- **Size:** the editor loads about 12 MB, compressed:
  - the WebAssembly module (3 MB)
  - the standard library, resolved in advance, so it doesn't have to be resolved at every start (9 MB)

  The browser caches the files for later visits.
- **Speed:** starting takes a few seconds, most of it in the first check. Later checks take about 0.1–0.2 s for the examples.

If the toolbar shows **SysML engine not available**, click it to see the reason, hints and a Retry button. If the engine fails on a model (a defect in the engine), the editor restarts it and reports the failure in the status bar.

### Hosted on a website (mbse4u.com)

A page can host the editor and replace its settings before `src/main.js` runs, with `window.PLEML_EDITOR_CONFIG` (each top-level key replaces the default, see `src/config.js`). mbse4u.com does this at `/tools/pleml-editor/`:
- **Engine:** it uses the engine of its SysML v2 checker instead of `vendor/`. That folder has the library's resolution cache (`sysml-library.libcache.gz`) instead of the prepared snapshot, so the file kind is `libraryCache`; `createEngine` accepts either.
- **Hashes:** the site computes them at build time, also of the decompressed content (`sha256Decompressed`), in case a web server decompresses `.gz` files on the way.
- **Library and examples:** a copy on the site, so no request goes to jsDelivr.

Test the editor against such an engine folder: `node test/smoke.mjs --pleml <PLEML repository> --engine-dir <folder>`.

## Architecture

```
            ┌──────────────────────── views (src/ui) ─────────────────────────┐
            │ DiagramView  FormView  CodeEditor  FeatureModelView  ProblemsView│
            └───────────────┬────────────────────────────────┬────────────────┘
                            │ PLEML domain model              │ commands
                     ┌──────┴───────┐                 ┌───────┴────────┐
                     │ App (src/app) │── repository ──│ ModelRepository │  LocalFileRepository
                     └──────┬───────┘                 └────────────────┘  SysmlApiRepository (prepared)
              model provider│                model editor│
   ┌────────────────────────┴───┐        ┌───────────────┴──────────────┐
   │ TextModelProvider          │        │ TextModelEditor               │  text edits
   │ SysmlApiModelProvider (prep.)│      │ SysmlApiModelEditor (prepared) │  commits
   └──────┬─────────────────────┘        └──────────────────────────────┘
          │ analyze(documents)
   ┌──────┴─────────────────────────────────────────────────────────┐
   │ SysmlEngine ── Web Worker ── engine-core ── sysmlv2 WebAssembly │
   └────────────────────────────────────────────────────────────────┘
```

| Layer | Files | Responsibility |
|---|---|---|
| Domain | `src/pleml/model.js` | PLEML domain model: `FeatureModel`, `FeatureTree`, `Feature`, `FeatureConstraint`, `FeatureConfiguration`. The views know only this model, not where it comes from. |
| Model building | `src/pleml/PlemlModelBuilder.js` | Recognizes PLEML elements in the engine's symbols, e.g. a feature by its conformance to `PLEML::Feature`, and alternatives by subsetting a sibling feature. |
| Configuration check | `src/pleml/ConfigurationChecker.js` | Evaluates the REQUIRES, XOR and IMPLIES constraints of each configuration on the domain model, including implied features (parents of nested features, general features of alternatives). |
| Views | `src/ui/` | `DiagramView` (graphical editor), `FormView` (form editor), `CodeEditor` (text editor), `FeatureModelView` (outline), `ProblemsView`, `FormDialog`. The views emit `select` and `command` events; `App` executes the commands with the model editor and keeps the undo history. |
| Engine | `src/engine/` | `engine-core.js` calls the sysmlv2 module. It repairs documents with syntax errors (`lenientSources`), builds a session on the prepared standard library, reads the diagnostics (`check`) and collects the symbols of the user's documents. The worker and the Node test share it. `SysmlEngine` runs it in a Web Worker (`engine.worker.js`). |
| Text | `src/text/sysml-text.js` | Comment-aware outline of the text. It maps the engine's qualified names to declarations, constraint operands and insertion points. |
| Source | `src/workspace/` | `Workspace` holds the open documents. `TextModelProvider` turns documents into the domain model and diagnostics. `TextModelEditor` turns model commands into text edits. |
| Storage | `src/repository/` | `ModelRepository` interface. `LocalFileRepository` reads and writes local files. |
| SysML v2 API | `src/sysml-api/` | `SysmlApiClient` (REST client for projects, branches, commits, elements and commits with changes). Provider, editor and repository are stubs with the planned mapping. |

### Toward the SysML v2 API

The views and commands depend on three interfaces, so an API-based model needs no changes to them:

| Interface | Text (version 1) | SysML v2 API (prepared) |
|---|---|---|
| Model provider: `load() → { model, diagnostics, locate }` | `TextModelProvider` | `SysmlApiModelProvider` maps API elements to the PLEML domain model |
| Model editor: add, rename, set multiplicity, select/deselect in a configuration, delete | `TextModelEditor` (text edits) | `SysmlApiModelEditor` (commits of element changes) |
| Model repository: `open`, `save`, `saveAs`, `browse` | `LocalFileRepository` | `SysmlApiRepository` (projects, branches, commits) |

The planned element mapping is documented in `src/sysml-api/SysmlApiModelProvider.js`.

An alternative is to keep the text editor and convert between the API's JSON and SysML text in the browser. The sysmlv2 engine reads and writes the interchange JSON (`Session.fromInterchangeJson`, `toFullJson`).

## Test

The smoke test runs the engine, model and text layers in Node against the PLEML library, examples and tests. It uses the local copy of the engine, and reads the PLEML repository from the parent directory or `../PLEML`, or from `--pleml <dir>`:

```bash
node tools/fetch-engine.mjs     # once
node test/smoke.mjs
```

## Configuration

`src/config.js` holds:

- the engine version, the release URL and the SHA-256 of the release and of each file the editor uses
- the library URLs and the examples
- the check delay and the drafts storage key
- the (future) SysML v2 API base URL

To update the engine:
1. Change the version and the release hash, which is listed in the release's `SHA256SUMS`.
2. Change the file hashes, which you get with `sha256sum` on the files of the new package.
3. Run `node tools/fetch-engine.mjs` and the smoke test.

## Licenses

- The editor is part of PLEML (MIT License).
- At runtime it loads the sysmlv2 engine (`@sysml/wasm`, Apache License 2.0, Open-MBEE) with the SysML v2 standard library (Eclipse Public License 2.0). Neither is redistributed in this repository; `vendor/` is not committed.
- The standalone file (`dist/pleml-editor.html`) contains both. It carries their license texts and notices (`LICENSE`, `LICENSE-EPL-2.0` and `THIRD-PARTY-NOTICES.md` of the package) in a comment at the top of the file, so pass the file on unchanged.
