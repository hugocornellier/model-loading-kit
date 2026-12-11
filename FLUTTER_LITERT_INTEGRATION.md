# flutter_litert 4.5.0: model loading (core v3.2)

These are your complete instructions. They replace any earlier model-loading instructions (the v3 and v3.1 ones).

## Plan (Hugo, 2026-12-11)
- flutter_litert 4.4.0 ships as its current CL is (branch `ci/4.4.0-combined` on the hcornellier fork), with the
  pure-Dart `model_loading_manifest.dart` library it already has. Do not change that CL or that branch.
- This work is the follow-up CL, flutter_litert 4.5.0, built on top of 4.4.0 (start from 4.4.0 as landed on main;
  until it has landed, from `ci/4.4.0-combined`, and rebase when it lands).
- Meanwhile the 7 detection packages ship .0.1 releases that depend on flutter_litert ^4.4.0 but still carry their
  own copy of core v3.2 (no crypto, http or path_provider). Their .0.2 releases move to flutter_litert ^4.5.0 and
  import the core from it. Your migration proof (below) is that .0.2 step.
- Everything 4.4.0 makes public stays, unchanged in meaning: the `model_loading_manifest.dart` library and every name
  it exports, including `enabledValues`, `isEnabledFor`, `modelLoadingCoreVersion`, `modelLoadingCoreMajor`,
  `modelLoadingCoreMinor` and `isModelLoadingCoreCompatible`. Additions only (core v3.2 adds `bundledDirectory`,
  `bundledDirectoryOf`, `bundledDirectories`, the loader, the cache and `ModelFetcher`). Bump the core minor version
  so a wrapper generated for v3.2 can tell 4.4.0 from 4.5.0.

## Task
Add the shared model-loading core ("core v3.2") to flutter_litert 4.5.0 as a public, package-agnostic library, so that
the 7 detection packages (face_detection_tflite, pose_detection, hand_detection, object_detection, animal_detection,
cat_detection, dog_detection) can later drop their copied core and import it from flutter_litert with NO change to app
code. Do the flutter_litert side and prove the migration path; do not change the 7 packages.

The rule that shapes everything: flutter_litert gains NO new dependencies. Its pubspec `dependencies:` must end up
exactly as on main today (flutter, flutter_web_plugins, path, quiver, ffi, web). Core v3.2 exists for this: it uses
no `crypto`, `http` or `path_provider`.

## Sources (public GitHub, this repo)
Use the head of branch `core-v3.2` of https://github.com/hugocornellier/model-loading-kit. The status note at the
top of README.md says where v3.2 is:
- READY TO INTEGRATE: the core passed its first CI run on all 6 platforms; its 10x stability runs are still going.
  Start now. Small fixes may still land on the branch.
- FINAL: the 10x runs are green, core/CORE-READY-3.2 holds the final sha256 of every core file, and the docs in
  docs-v32/ are done.
Pull the branch again (a) before you start your own 10x runs and (b) before you hand off. If core/lib/ changed,
re-take the changed files verbatim, rerun your quick checks, and restart only the 10x counts the change touches.
Hand off only on FINAL: your core files must match CORE-READY-3.2, and your report gives the kit sha you built from.
If docs-v32/flutter_litert/ is not there yet, do everything else first; the docs are your last step.
- README.md: which packages ship which core, and the v3.2 status.
- SPEC-V3.md: the behaviour (4 modes: bundled auto default via `dart run <pkg>:download_models`, bundled chosen,
  runtime download, mixed; plus custom; sha256-verified cache, ordered hosts with retries/backoff, overall progress,
  ModelErrorReason, `--auto` usage scanner).
- core/lib/src/model_loading/core/*.dart: the v3.2 core. core/CORE-READY-3.2 holds their sha256. v3.2 is v3.1 plus:
  - SHA-256 built into the core (model_sha256.dart), one-shot and chunked, web-safe. Replaces `crypto`.
  - HTTP through a core-defined `fetcher` hook (model_http*.dart): `dart:io` HttpClient on native and in the CLI,
    the browser `fetch` via `package:web` on web. Replaces `http`. The public `http.Client? httpClient` parameter
    of v3/v3.1 is replaced by `fetcher`; this is the one API change, and the packages take it in their .0.1 releases.
  - The app's data folder resolved in plain Dart (model_app_folder.dart). Replaces `path_provider`.
  - A core version constant.
  - v3.1 (kept): `ModelFile.bundledDirectory`, so a file owned by another package is read from its owner's folder
    (cat and dog read animal_detection's files from `assets/animal_detection/models/`).
- core/gen_wrapper.py + core/templates/: generate each package's wrapper (`<P>Models`, `<P>ModelException`, manifest,
  bin/download_models.dart, unit tests) from core/descriptions/, releases/, hosts/ and usage/.
- core/INTEGRATE.md: how a package wires the core in.
- core/ci/: the CI shape for testing model loading on all 6 platforms (model cache, download step, iOS simulator
  launch gate, Windows unzip step, `strategy.max-parallel: 2` on macOS/iOS).
- docs-v32/flutter_litert/README-model-loading.md and docs-v32/flutter_litert/MIGRATING_MODEL_LOADING.md: the
  finished docs for your change (see Deliverables).
- Reference package: https://github.com/hugocornellier/animal_detection branch `feat/no-model-deps` (5.0.1, the v3.2
  pilot). cat_detection (shared animal files) gets the same branch name in the .0.1 round.
- Never push to this kit repo or to the 7 package repos; clone what you need into your own workspace.

## Design requirements
1. Public library entry points, not exported from `package:flutter_litert/flutter_litert.dart`:
   - `package:flutter_litert/model_loading.dart`: manifest, provider (4 modes + custom), errors, progress, cache,
     fetcher hook.
   - `package:flutter_litert/model_loading_cli.dart`: CLI runner + usage scanner for the packages' bin/ wrappers.
     It must stay pure Dart (no Flutter import, directly or transitively), because `dart run` cannot load dart:ui.
2. API compatibility: keep the class names and signatures of the v3.2 core, so migrating a package means "regenerate
   the wrapper with imports from flutter_litert, delete lib/src/model_loading/core/, bump flutter_litert", with no
   public API change in the package. Take the v3.2 files verbatim apart from import paths. Any addition must be
   additive and backward compatible; list each one with its reason.
3. Package-agnostic: no package names, model lists, hosts or URLs in flutter_litert. Hosts, sha256 table and usage map
   stay in each package's generated manifest.
4. No new dependencies (see Task). If you find one is truly unavoidable, stop and ask Hugo; do not add it.
5. Additive features:
   - An `enabled_values` gate in the usage map: an option gated on an enum value, not only a bool (today cat/dog must
     over-include a model because `enabled_by` only takes bools).
   - Use the core version constant so a generated wrapper can assert it matches the core it was generated for.
6. Generator: a copy of gen_wrapper.py + templates in your workspace with a `--core flutter_litert` mode that emits
   imports from flutter_litert instead of copying the core files. This copy is the migration tool, handed over later.

## Proof (required)
- Port the core unit tests (core/templates/test/model_loading/*) into flutter_litert's test/: VM + Chrome.
- Migration proof, for two packages: animal_detection `feat/no-model-deps` (v3.2) and cat_detection's v3.2 branch
  (if it does not exist yet, cat_detection main on v3.1, and say so). Clone each into your workspace (never push to
  those repos), depend on your flutter_litert branch (path or git), regenerate with `--core flutter_litert`, delete
  the copied core, and run all of the package's unit tests plus its model-loading integration test. All green, with
  no edit to the package's public API or tests other than imports.
- A flutter_litert example/integration test covering the 4 modes, custom, and the reasons notBundled, notAllowed,
  checksumMismatch and host fallback, on all 6 platforms (Android, iOS, macOS, Windows, Linux, web). Use a local HTTP
  test server or a small test model. Also assert the app-folder rule: on Android and iOS the core's folder equals
  path_provider's getApplicationSupportDirectory (path_provider as an EXAMPLE-app dependency only, never in
  flutter_litert's own pubspec).

## CI rules (Hugo's, apply in full)
- All CI runs on Hugo's fork (hcornellier) or a throwaway branch first, never first on google-ai-edge. Before any push
  to the Google repo, every workflow the change will trigger must have run green on the fork.
- New tests and new code: first a targeted workflow that runs ONLY the new thing, 1x on every runner kind the real CI
  uses. Then the same targeted run 10 or more times in a row per runner kind, on the final code. It passes only when
  every run is green. Any failure: find the cause and fix it (look first at how this repo, sibling repos or well-run
  Flutter repos already solved it), then restart that count from zero. Never rerun past a failure.
- Several changes in flight: quick checks on each, the full CI once on the combined head.
- Delete your throwaway branches (remote + local) once their runs are done and recorded, and write down their shas.

## Hard rules
- Commits for the Google repo: author and committer are Hugo's Google identity (the same name and @google.com
  address as the existing commits on your fork branch).
- Never open, push to, merge into, or comment on anything in google-ai-edge/flutter_litert without Hugo's explicit
  go-ahead; prepare the branch and the change description and stop there.
- Never publish (`flutter pub publish --dry-run` only; never `--force`).
- No AI attribution anywhere: no Co-Authored-By, no "Generated with", no session links, in commits, change text or docs.
- No em dashes anywhere you write (code comments, docs, commit messages, change text).

## Deliverables
- A branch on the fork with the change, ready to become the CL:
  - the library, tests, example/integration test and CI as above;
  - README: replace any earlier model-loading section with docs-v32/flutter_litert/README-model-loading.md from this
    kit (adjust only what your implementation proves different, e.g. the `enabled_values` gate, and list each change);
  - MIGRATING_MODEL_LOADING.md at the repo root: docs-v32/flutter_litert/MIGRATING_MODEL_LOADING.md, same rule;
  - a CHANGELOG 4.5.0 entry.
- A report covering:
  - the kit sha you built from;
  - the public API as built (exact signatures) and any difference from core v3.2, with the reason;
  - flutter_litert's final pubspec dependencies (expected: unchanged from main) and the pub dependency tree difference
    for a plain flutter_litert app (expected: none);
  - the migration proof (run ids);
  - the 1x and 10x counts per runner kind (N/N);
  - the throwaway branches deleted, with their shas;
  - what each of the 7 packages must change to migrate (one PR each, after their .0.1 releases are published);
  - open questions for Hugo.
