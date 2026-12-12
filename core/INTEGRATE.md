# Integrating the shared model-loading core (v3.2) into a package

`<pkg>` is the Dart package name (also the repository name), `<P>` the class prefix (Face, Pose,
Hand, Cat, Dog, Animal, Object), `<core>` is `/Volumes/6TB-2024/_scratch/mlload/core` and
`<mlload>` its parent. SPEC-V3.md defines the behaviour; this file says how to wire it in.

The reference integration is animal_detection, branch `feat/model-loading-v3` (on GitHub, and
locally in `<mlload>/work/mlcore3/animal_detection`). When in doubt, copy what it does. The v2
core is kept unchanged in `<mlload>/core-v2/`.

**v3.1 (Dec 10, cat_detection and dog_detection only).** v3.1 adds the shared folders of section
12 for packages that include another package's files. For a package whose files are all its own
(face, pose, hand, object, animal) the generated wrapper and every message are the same as v3:
those packages stay on v3 (`CORE-READY`, the v3 core kept in `<mlload>/core-v3/`). cat and dog
check their core files against `CORE-READY-3.1`.

**v3.2 (Dec 11, every package).** v3.2 is v3.1 with no `crypto`, `http` or `path_provider`
dependency: a built-in SHA-256 (`model_sha256.dart`), `dart:io` HttpClient on native and the
browser `fetch` on web (`model_http*.dart`), and the app folder resolved in plain Dart
(`model_app_folder.dart`). The public `httpClient` parameter is replaced by
`ModelFetcher? fetcher`. Every package moves to v3.2 with section 13; the core files are checked
against `CORE-READY-3.2`. The reference integration is animal_detection 5.0.1, branch
`feat/no-model-deps` (locally in `<mlload>/work/mlcore32/animal_detection`). In this file
`<core>` now means `<mlload>/core-v3.2`.

## 0. What the core is

Files that are BYTE-IDENTICAL in all seven packages (copied by gen_wrapper.py, checked against
`<core>/CORE-READY`, never edited or reformatted in a package):

    lib/src/model_loading/core/model_cache.dart          conditional export: stub / io / web
    lib/src/model_loading/core/model_app_folder.dart     the default cache root per platform (pure Dart)
    lib/src/model_loading/core/model_cache_io.dart       atomic file cache (dart:io)
    lib/src/model_loading/core/model_cache_stub.dart
    lib/src/model_loading/core/model_cache_web.dart      Cache Storage (package:web)
    lib/src/model_loading/core/model_cli.dart            download_models (Flutter-free)
    lib/src/model_loading/core/model_errors.dart         ModelErrorReason, ModelAttempt, ModelException
    lib/src/model_loading/core/model_fetch.dart          hosts, retries, timeouts, streamed hashing
    lib/src/model_loading/core/model_http.dart           ModelFetcher, ModelFetchResponse (the hook)
    lib/src/model_loading/core/model_http_io.dart        the native fetcher (dart:io HttpClient)
    lib/src/model_loading/core/model_http_stub.dart
    lib/src/model_loading/core/model_http_web.dart       the web fetcher (fetch, package:web)
    lib/src/model_loading/core/model_loading_core.dart   internal barrel
    lib/src/model_loading/core/model_manifest.dart       ModelFile, ModelHost, ModelManifest, ModelUsage
    lib/src/model_loading/core/model_progress.dart       ModelDownloadProgress, ModelDownloadProgressCallback
    lib/src/model_loading/core/model_provider.dart       ModelProvider: the four modes, lazy load, cache
    lib/src/model_loading/core/model_sha256.dart         SHA-256 (FIPS 180-4, VM/dart2js/dart2wasm)
    lib/src/model_loading/core/model_usage_scanner.dart  the `--auto` token scanner (pure Dart)

They are format-clean under `dart format --language-version=3.10` (tall style). If `dart format`
wants to change one in a package, the package's SDK lower bound is below 3.10: raise it, never
reformat or patch a core file. A core bug goes to the lead; the fix lands in `<core>` and every
package regenerates.

Files GENERATED per package (never edit by hand; regenerate):

    lib/src/model_loading/<pkg>_model_manifest.dart  files (sha256, size, description, per-file
                                                     hosts for native and web) + the usage map
    lib/src/model_loading/<pkg>_models.dart          <P>Models, <P>ModelException
    lib/src/model_loading/<pkg>_model_loading.dart   the public exports (export this file)
    bin/download_models.dart                         the CLI entry
    test/<pkg>_models_test.dart                      the package's API tests (VM + Chrome)
    test/model_loading/*.dart                        the shared core tests (package name substituted)

gen_wrapper.py also DELETES the v2 files it replaces: the old top-level core files,
`<pkg>_model_release.dart`, `<pkg>_model_downloader.dart`, the v2 core tests and
`test/model_downloader_test.dart`.

## 1. Inputs (prepared by the lead, one per package)

    <mlload>/releases/<pkg>.json        every models-v1 asset: sha256, size, in_git
    <mlload>/hosts/<pkg>.json           the hosts in order (from hfup/result.json):
                                          github       native: releases/download/models-v1
                                                       web: raw.githubusercontent.com/<repo>/models-v1/assets/models
                                                       (web_files "in_git": only files tracked in git)
                                          huggingface  native = web: huggingface.co/<user>/<pkg>-models/resolve/<pinned sha>
                                                       (files: the list actually uploaded)
    <core>/descriptions/<pkg>.json      one line per file, for --list and the docs
    <mlload>/usage/<pkg>.json           YOU write this one (section 2)

Each file only gets the hosts that carry it. Files NOT on Hugging Face (GitHub only):

- animal_detection: superanimal_hrnet_w32_float16, superanimal_rtmpose_s_float16 and
  superanimal_ssdlite_float16 (SuperAnimal is academic non-commercial, so it was not mirrored).
- face_detection_tflite: mobilefacenet.tflite.
- Every other package: all its files are on both hosts.

Never use a GitHub-only file in a "falls back to Hugging Face" test.

## 2. The usage map (`<mlload>/usage/<pkg>.json`)

`dart run <pkg>:download_models` with no flags (= `--auto`) scans the app's `lib/**/*.dart` for
these identifiers and bundles what they need. It is a token scan: comments and strings are
stripped and there is no `analyzer` dependency. It is conservative: a value it cannot read as a
constant takes every file that option could need. It prints one reason per decision.

    {
      "triggers": ["AnimalDetector", "AnimalDetectorCore"],   // the detector class(es)
      "base_files": ["a.tflite", "b.tflite"],                 // needed whenever a trigger is used
      "options": [                                            // named arguments of a trigger call
        {"parameter": "enablePose", "default": "true",
         "values": {"true": [], "false": []}},                // a bool: values "true" / "false"
        {"parameter": "poseModel", "enum": "AnimalPoseModel", "default": "rtmpose",
         "enabled_by": "enablePose",                          // skipped when that bool is surely false
         "values": {"rtmpose": ["c.tflite"], "hrnet": ["d.tflite"]}}
      ],
      "tokens": {                                             // any other use anywhere in lib/
        "AnimalPoseModel.rtmpose": ["c.tflite"],
        "AnimalPoseModel.hrnet": ["d.tflite"],
        "AnimalPoseModel.values": ["c.tflite", "d.tflite"]
      },
      "include": {"animal_detection": ["e.tflite"]}           // optional, see below
    }

Rules:

- A trigger matches `Trigger(`, `Trigger.named(` and a bare mention. Each call is read for the
  named arguments in `options` (nested parentheses, brackets and braces are handled; only the
  call's top-level arguments count). A trigger that is mentioned but never called gets the
  defaults.
- Option values: bools are the `true` / `false` literals; enums accept `Enum.value` and the
  `.value` shorthand. Anything else (a variable, a ternary) means every value.
- `tokens` catch uses outside the trigger call's options: an enum value passed to a method or
  stored in a variable, `Enum.values`. Map every enum value and `Enum.values`. A token inside a
  trigger call's own option argument is NOT counted again, so
  `AnimalDetector(enablePose: false, poseModel: AnimalPoseModel.hrnet)` bundles no pose model.
- Where a package loads a model through something other than the constructor (face: embedding
  or segmentation; pose: a model enum passed to `initialize`), make that class or method a
  trigger or a token so `--auto` catches it.
- The map must agree with the package's `modelFilesFor` (section 6). Add a test like animal's
  `test/model_usage_map_test.dart`: for every combination of options, the scan of a one-line
  call equals `modelFilesFor(...)` with the same options. This test found a real bug in the
  scanner during the pilot.

Cross-package files (cat and dog use animal_detection's files, for example
superanimal_ssdlite_float16.tflite and species_classifier_float16.tflite): list them under
`"include": {"animal_detection": [names]}` (or `"*"`). The generator embeds them with
animal_detection's own hosts and checksums (`package: 'animal_detection'` in the manifest), so a
cat app downloads them from animal_detection's release and Hugging Face repository, and bundles
them into `assets/cat_detection/models/` like its own files. They can then be used in
`base_files`, `options` and `tokens` like own files. `<P>Models.defaultHosts` stays the
package's own hosts. A default host given in `hosts:` stands for "the host of that kind" and
resolves to animal's host of the same kind for those files (`ModelManifest.sources`). Checked: a
generated cat manifest has 4 files (2 own, 2 from animal_detection) with both of animal's hosts.

## 3. Generate

    python3 <core>/gen_wrapper.py --package <pkg> --prefix <P> --out <package root>

Options: `--usage <file>` (default `<mlload>/usage/<pkg>.json`), `--include '<glob>'`
(repeatable; replaces the default `*.tflite`, so pass `--include '*.tflite'` too if the package
loads another file type as a model), `--release-tag` (default models-v1), `--no-format`.

- Only model files become manifest files. LICENSE.md, labelmap.txt, species_mapping.json and
  other data files stay ordinary package assets.
- It prints a summary such as `model files: 4 (4 own); a bare AnimalDetector() needs: ...`.
  Check that line against what the detector really loads by default.
- Rerun it after any input changes. To verify the core:
  `cd lib/src/model_loading/core && shasum -a 256 *.dart`, then compare with CORE-READY.

## 4. The public API (generated, the same for every prefix)

    // <pkg>_model_loading.dart exports: ModelAttempt, ModelErrorReason, ModelException,
    // ModelFile, ModelHost, ModelDownloadProgress, ModelDownloadProgressCallback,
    // ModelFetcher, ModelFetchResponse, <P>ModelException, <P>Models

    class <P>Models extends ModelProvider {
      <P>Models.bundled({String? directory, AssetBundle? bundle});      // the default
      <P>Models.download({List<String>? hosts, Set<String>? allowedModels,
          String? cacheDirectory, int attemptsPerHost = 3,
          Duration timeout = const Duration(seconds: 30), ModelFetcher? fetcher});
      <P>Models.bundledThenDownload({String? directory, AssetBundle? bundle,
          List<String>? hosts, Set<String>? allowedModels, String? cacheDirectory,
          int attemptsPerHost = 3, Duration timeout = const Duration(seconds: 30),
          ModelFetcher? fetcher});
      <P>Models.custom(Future<Uint8List> Function(String file) load);

      static List<ModelFile> get files;
      static List<String> get defaultHosts;        // for this platform (kIsWeb)

      Future<Uint8List> load(String file);         // lazy; concurrent loads share one download
      Future<List<String>> missing(Iterable<String> files);
      Future<void> download(Iterable<String> files,
          {ModelDownloadProgressCallback? onProgress});   // last event: fraction 1.0
      Future<bool> isAvailable(String file);
      Future<void> remove(String file);
      Future<void> clearCache();
      List<ModelSource> sourcesFor(String file);
      final Set<String>? allowedModels;
    }

    class <P>ModelException extends ModelException {}  // reason, file, attempts, message
    enum ModelErrorReason { notBundled, notAllowed, offline, timeout, notFound, httpError,
                            checksumMismatch, cacheWriteFailed }

    abstract class ModelFetcher {                       // the network hook
      const ModelFetcher();
      factory ModelFetcher.platform({Duration timeout});  // the built-in one
      Future<ModelFetchResponse> get(Uri uri);
    }
    class ModelFetchResponse { ModelFetchResponse({required int statusCode,
        required Stream<List<int>> body, int? contentLength}); }

    ModelProvider.debugRetryDelay = Duration.zero;      // tests only
    String? debugCacheDirectory(String file);           // @visibleForTesting; null on web,
                                                        // bundled and custom

Defaults: directory `assets/<pkg>/models`; cache `<app folder>/<pkg>/models-v1` (native, the
app folder from `model_app_folder.dart`, see section 13) or Cache Storage (web). `message` always starts with a summary line, followed by the
fix: the exact `download_models --models` command for notBundled, the `allowedModels` line for
notAllowed, and the hosts plus a CORS hint for network errors on the web.

## 5. pubspec.yaml (package)

    environment:
      sdk: ">=3.10.0 <4.0.0"        # or higher, never lower than 3.10

    dependencies:
      web: ^1.1.1                    # always: model_cache.dart and model_http.dart import web
      # v3.2: NO crypto, http or path_provider (unless the package's own code uses them)

Keep any higher constraint the package already has.

- No `.tflite` under `flutter: assets:`. List the remaining data files one by one.
- `.pubignore` REPLACES `.gitignore` for pub, so copy the `.gitignore` entries into it first.
  Then add:

      assets/models/*.tflite
      test_harness/

  The model files STAY TRACKED IN GIT: the web's raw.githubusercontent.com URL at the
  `models-v1` tag depends on them. Check with `flutter pub publish --dry-run` (only ever with
  `--dry-run`) that no .tflite is listed.
- No `executables:` entry: `dart run <pkg>:download_models` finds `bin/download_models.dart`.

## 6. Exports and the detector API

Export `src/model_loading/<pkg>_model_loading.dart` from every public library, native and web:
both sides of a conditional export, and any separate web entry library. Never export `core/`
files directly.

Every public API that loads models (initialize, create, static factories, segmentation,
embedding, isolate variants) takes ONE parameter:

    /// Where the model files come from. Null uses [<P>Models.bundled]: the files the app
    /// bundled with `dart run <pkg>:download_models`. Only the files this configuration needs
    /// ([modelFilesFor]) are loaded. A file that cannot be loaded throws a [<P>ModelException].
    <P>Models? models,

Inside, use `final provider = models ?? <P>Models.bundled();`, then `await provider.load(name)`
for exactly the files the configuration uses. Loading is lazy: never touch a file the options do
not need, and use `Future.wait` where the old code loaded concurrently. Add a public static
`modelFilesFor({...the same options...})` that returns that list (animal:
`AnimalDetector.modelFilesFor`, backed by `animalModelFilesFor` in `lib/src/animal_model_files.dart`).

Replace every `rootBundle.load('packages/<pkg>/...')`, `Interpreter.fromAsset`, v2
`loadModelBytes` and old downloader call. `grep -rn "rootBundle\|fromAsset\|assets/models\|loadModelBytes" lib`
must show no model loads (data files are fine).

Isolates: providers and `rootBundle` do not cross isolates. Load the bytes on the calling
isolate and send them (`TransferableTypedData`).

Old downloaders (cat, dog, animal: `ModelDownloader`, `SpeciesModelDownloader`, `isHrnetCached`,
...): delete them, and list each under "Breaking" with its replacement (`<P>Models.download`,
`download`, `isAvailable`, `remove`, `clearCache`). If a version that added v2 names
(`loadModelBytes`, `<P>ModelDownloader`, `<P>ModelAssetLoader`) never shipped, rewrite that
CHANGELOG entry instead of deprecating them (animal: 5.0.0 never shipped, so its entry was
rewritten).

## 7. Example app

- `example/pubspec.yaml`: under `flutter: assets:`, `- assets/<pkg>/models/`. Dev deps:
  `integration_test` (v3.2: no `http` or `crypto`; keep `path_provider` as a dependency of
  the example: the integration test compares the core's folder with it).
- Commit `example/assets/<pkg>/models/.gitkeep`, and put in `example/.gitignore`:

      assets/<pkg>/models/*
      !assets/<pkg>/models/.gitkeep

- Android: `<uses-permission android:name="android.permission.INTERNET"/>` in the MAIN manifest.
- macOS: `com.apple.security.network.client` set to true in BOTH DebugProfile and Release
  entitlements.
- The example's main uses `<P>Models.bundledThenDownload()` with a progress indicator (see
  animal's example/lib/main.dart). It works from a fresh clone and uses the bundled files after
  `download_models`.

## 8. CI (both workflows, every job that builds or tests the example)

    - uses: actions/cache@v6
      with:
        path: example/assets/<pkg>/models
        key: <pkg>-models-${{ hashFiles('lib/src/model_loading/<pkg>_model_manifest.dart') }}
    - name: Download models (mode A, auto)
      working-directory: example
      shell: bash
      run: |
        dart run <pkg>:download_models
        test "$(ls assets/<pkg>/models/*.tflite | wc -l)" -eq <N>

- `flutter pub get` must have run in `example/` first.
- `--auto` prints its reasons, and the count check fails CI if the scanner regresses. If the
  example does not use every file the existing tests need, run `--all` for them and keep the
  `--auto` check as a separate step.
- The command skips files already present with the right SHA-256 (a cache hit costs no network)
  and exits 1 on any failure.
- Use the same steps on Windows (`shell: bash`).
- Android: a corrupt SDK package download ("Error reading Zip content") fails the job: the NDK
  inside the Gradle build (1 of 10 Android jobs in animal's count), or the emulator or system
  image inside `reactivecircus/android-emulator-runner`'s own sdkmanager (1 of 10 in cat's
  count). Before the emulator step, install all three with sdkmanager, 3 tries each, with
  `rm -rf "$ANDROID_HOME/<package path>" "$ANDROID_HOME"/.temp` between tries: the step
  "Install the Android NDK, emulator and system image (3 tries each)" in
  `ci/mlload-v3-targeted.yml` (flutter_litert's `scripts/android_sdk_packages.sh`; the NDK
  version is `val ndkVersion` in
  `$FLUTTER_ROOT/packages/flutter_tools/gradle/src/main/kotlin/FlutterExtension.kt`, the system
  image must match the emulator step's api-level, target and arch). Put it in every workflow
  with an emulator job, targeted and full.
  Do NOT pre-build the APK before the emulator step: then the test starts about 45 s after boot,
  and 4 of 10 animal jobs froze mid-suite with no Dart timeout firing (the emulator graphics
  freeze AgeLapse and flutter_litert also saw). With the build inside the emulator step the
  emulator idles several minutes first, and 19 of 19 ran clean. The test itself runs once, so a
  retry never hides a test flake.
- iOS: `flutter test -d <simulator>` finds the app's VM service only through a line read from a
  simulator `log stream` it starts together with `simctl launch`, and waits for that line with
  no timeout. When the stream connects after the app printed it, the run stalls silently until
  the attempt limit ("0 tests passed"); this hit 4 of 16 iOS attempts in animal's count, one job
  three times in a row. Copy `ci/ios_simulator_launch/` (flutter_litert's
  `scripts/ios_simulator_launch`, an xcrun stand-in that holds the launch until the stream is
  connected) to `.github/scripts/ios_simulator_launch/` and run every iOS `flutter test` as
  `PATH="$GITHUB_WORKSPACE/.github/scripts/ios_simulator_launch:$PATH" flutter test ...`, with
  `IOS_LAUNCH_GATE_LOG="$RUNNER_TEMP/ios-launch-gate.log"` exported and printed after each
  attempt (see animal's `integration.yml` and `ci/mlload-v3-targeted.yml`).
- Windows (since 2026-12-10): runner images from 20261207 no longer have `unzip`
  (actions/runner-images#15504), so `subosito/flutter-action` fails with "unzip: command not
  found" whenever its Flutter cache misses (a new beta or stable release). Put the step in
  `ci/windows-unzip-step.yml` between `actions/checkout` and `subosito/flutter-action` in every
  Windows job (animal: `build-windows` and `integration-windows`). It does nothing when `unzip`
  exists, and otherwise puts a 7-Zip stand-in on the PATH. Checked 20 of 20 on a throwaway
  branch, every job using the stand-in (5 on the new image, 15 on the old one with `unzip`
  removed).
- The targeted workflow animal used for its 1x and 10x counts (new tests only, all six
  platforms) is in `ci/mlload-v3.2-targeted.yml` here (v3.2: with the wasm unit step and the TMPDIR-based iOS folder check; `ci/mlload-v3-targeted.yml` is the older v3 one): copy it to your throwaway branch, rename
  `animal_detection`, the trigger branch and the model count, and delete the other workflows
  on that branch only. Its matrices run `rep: [1]` for the 1x and `rep: [1, ..., 10]` for the
  10x. A commit message containing `[only +macos+ +ios+]` (any job ids, each between `+`) runs
  only those jobs, to recount the kinds a fix touched.
- Packages whose example depends on opencv_dart (dartcv4): `dart run <pkg>:download_models`
  first runs the dartcv4 native build hook, about 9 minutes cold on macos-15 and 4 to 6 on a
  Linux runner, while the command itself takes seconds. Give that step `timeout-minutes: 30`,
  or cache `example/.dart_tool/hooks_runner/shared` keyed on the dartcv4 version from
  `example/pubspec.lock` (as animal's Linux and Windows jobs do) on every runner that runs it.
  A 10-minute limit timed out 1 iOS job of 10 in animal's count.
  Measured locally (Apple silicon Mac, Dart 3.13.4, dartcv4 2.3.3): 5 min 14 s cold (even for
  `--help`; it leaves 480 MB in `.dart_tool/hooks_runner`), 0.9 to 1.4 s warm. `dart run` runs
  the build hooks of every package in the app's package graph before any entry point, whatever
  that entry point imports (a script with no imports pays it too), there is no flag to skip
  them in Dart 3.13, and `dart pub global activate` refuses packages with hooks. The CLI itself
  needs only `dart:` libraries, so it runs hook-free with a package config
  that leaves out the packages with a `hook/` folder (dartcv4, objective_c):
  `dart --packages=<filtered package_config.json> <pkg root>/bin/download_models.dart ...`
  takes 0.64 s for `--help` and 1.4 s to download a 4.5 MB file on a cold `.dart_tool`. The
  default command stays `dart run <pkg>:download_models`; see the mlcore3 report for options.
- New test steps get step-level `timeout-minutes`. macOS and iOS matrices with more than one
  entry get `strategy.max-parallel: 2`.

## 9. Tests

1. Unit (generated, plus your usage-map test): `flutter test`, and
   `flutter test --platform chrome test/model_loading/ test/<pkg>_models_test.dart`. They use a
   fake bundle and MockClient (no network, no models). Under `flutter test --platform chrome`,
   `rootBundle.load` never completes, so a unit test that needs the real bundle must be
   `@TestOn('vm')`.
2. Native integration: `example/integration_test/model_loading_integration_test.dart`. It is not
   generated in v3: copy animal's and adapt it. Groups, and what each proves:
   - equivalence: detection with the bundled files equals the existing integration test baseline.
   - A: everything bundled by `--auto` (the CI step above); `missing(all)` is empty.
   - B: a subset bundled. Animal simulates `--models` with a `_SubsetBundle` AssetBundle that
     hides the other files (a real `--models` run needs a separate build per subset). The real
     `--models` runs in the web harness and as a CI shell check.
   - C: `download` with `onProgress` (monotonic, last fraction 1.0); then the cache serves a
     load through a client that throws; `remove`, `clearCache`; detection with the downloaded
     files is equivalent.
   - D: `bundledThenDownload(allowedModels: {one})`: one bundled (0 requests), one downloaded (1
     request), one excluded (notAllowed, no request).
   - custom: a loader that returns the bundled bytes; detection is equivalent.
   - errors: notBundled (the message has the `--models` command), notAllowed, checksumMismatch
     (a MockClient serving wrong bytes as a custom host; `attemptsPerHost: 2` gives 2 attempts).
   - host fallback: first host `http://127.0.0.1:9/models` (refused), then the default HF host
     serves a file that is on HF; first host a real 404, then HF. Use a counting client to
     check the URLs in order.
   Set `ModelProvider.debugRetryDelay = Duration.zero` in setUpAll.
3. Web. Animal's example app is FFI-only, so its web side runs in a small harness app,
   `test_harness/model_loading_web/`. Copy animal's: a pubspec with `<pkg>: path: ../../`,
   `assets/<pkg>/models/` with a `.gitkeep`, `test_driver/integration_test.dart`, and
   `integration_test/model_loading_web_test.dart`, which imports
   `package:<pkg>/src/model_loading/<pkg>_model_loading.dart`. It covers:
   - B with a REAL `download_models --models <one file>`
   - C from the default web hosts (raw.githubusercontent.com first)
   - D and custom
   - checksumMismatch
   - CORS: Hugging Face alone; unreachable, then HF; 404, then HF; and `offline` with "CORS" in
     the message.
   Packages whose example already runs on the web may put this in the example instead. The CI
   job (animal's `integration-web`, on ubuntu-latest):

       - run: flutter pub get
       - run: flutter test --platform chrome test/model_loading/ test/<pkg>_models_test.dart
         timeout-minutes: 15
       - working-directory: test_harness/model_loading_web
         run: flutter pub get
       - working-directory: test_harness/model_loading_web
         run: |
           dart run <pkg>:download_models --models <one file>
           test "$(ls assets/<pkg>/models/*.tflite)" = "assets/<pkg>/models/<one file>"
       - working-directory: test_harness/model_loading_web
         timeout-minutes: 20
         run: |
           "$CHROMEWEBDRIVER/chromedriver" --port=4444 &
           sleep 3
           flutter drive --profile --driver=test_driver/integration_test.dart \
             --target=integration_test/model_loading_web_test.dart \
             -d web-server --browser-name=chrome \
             || { cat build/integration_response_data.json || true; exit 1; }

   Locally without a matching chromedriver, `flutter build web --profile -t
   integration_test/model_loading_web_test.dart` at least proves it compiles; the drive runs on
   CI.

Targeted CI first (Hugo's rules): use a throwaway `ci/mlload-v3-<pkg>` branch that DELETES the
other workflows (they trigger on `ci/**`) and runs only these tests: 1x on every runner kind,
then 10x per kind (any failure means fix it and restart the count). Then open the PR with the
full CI. Delete the throwaway branch and record its sha. Animal's targeted workflow is in the
mlcore3 report.

## 10. Local checks

    dart format --output=none --set-exit-if-changed .
    flutter analyze                                   # zero issues (root, example, harness)
    flutter test
    flutter test --platform chrome test/model_loading/ test/<pkg>_models_test.dart
    cd example && dart run <pkg>:download_models --list
    dart run <pkg>:download_models                    # --auto: read the reasons it prints
    dart run <pkg>:download_models --models <one> --force --no-pubspec
    dart run <pkg>:download_models --all

CLI flags:

- `--auto` (the default), `--models a,b`, `--all`, `--list`
- `--out <dir>`: default `assets/<pkg>/models`; it must be inside the app
- `--host <url>`: repeatable; replaces the default hosts, with the same rules as `hosts:`
- `--force`, `--no-pubspec`, `-h`

Exit codes: 0 success; 1 a file failed, or `--auto` found no lib/ or no use; 64 bad arguments.
Without `--no-pubspec`, it adds `- assets/<pkg>/models/` under `flutter: assets:` when that
line is missing.

## 11. User docs

README "Getting the models": the default first (bundled, `download_models`), then the four
recipes and custom, as in animal's README:

    // A (default): dart run <pkg>:download_models          (scans lib/, prints why)
    await detector.initialize();
    // B: dart run <pkg>:download_models --models a.tflite,b.tflite   (or --all)
    await detector.initialize();
    // C: downloaded at runtime
    final models = <P>Models.download();
    await models.download(<Detector>.modelFilesFor(), onProgress: (p) => print(p.fraction));
    await detector.initialize(models: models);
    // hosts: [...<P>Models.defaultHosts, 'https://my.cdn/models'] keeps the defaults as fallbacks
    // D: bundled first, one file downloaded, the rest excluded
    await detector.initialize(
        models: <P>Models.bundledThenDownload(allowedModels: {'b.tflite'}));
    // custom
    await detector.initialize(models: <P>Models.custom((file) => myStore.read(file)));

Network notes:

- Android: the INTERNET permission (needed in release builds).
- macOS: network.client in both entitlements files.
- Web: GitHub release downloads send no CORS headers, so the web uses raw.githubusercontent.com
  and Hugging Face. A custom host must send CORS headers.

CHANGELOG "Breaking": models no longer ship in the package; the `models` parameter; removed
names with their replacements; a migration example.

Licences: check each model's terms in NOTICE, assets/models/LICENSE.md and the README table.
Animal had to fix SuperAnimal to academic non-commercial, and add the torchvision/ImageNet
caveat for the species classifier.

## 12. Files of another package (v3.1)

A usage JSON with an `include` section (cat, dog: animal_detection's four files) gives the
manifest files whose `ModelFile.package` is not the manifest's. v3.1 keeps each of those files
once per app, in its owner's folder:

- `ModelFile.bundledDirectory` (new, optional): the asset folder the file is read from by
  default. The generator sets it to `assets/<owner>/models` for every foreign file and leaves it
  null for own files (null means `manifest.bundledDirectory`). `manifest.bundledDirectoryOf(name)`
  and `manifest.bundledDirectories` read it.
- `bundled()` / `bundledThenDownload()` with no `directory:`: a foreign file is read from its
  owner's folder first, then from the package's own folder (an app that keeps everything there
  still works); then notBundled, with one attempt per folder. An explicit `directory:` is the
  only folder for every file, as in v3.
- notBundled message: "neither A/f nor B/f is an asset of this app", the command, the pubspec
  line of the owner folder, and a note that the folder is shared with the owner package.
- CLI with no `--out`: each file goes to its owner's folder, and a pubspec asset line is added
  for every folder used. `--out <dir>`: everything in that one folder (as v3). A file already
  there with the right SHA-256 is skipped ("already present, SHA-256 verified, skipped.") unless
  `--force`, so cat, dog and animal never fight over a file. `--list` and `--help` name each
  file's folder. The unused note looks only at the package's own folder (or the `--out` folder,
  own files only) and never suggests deleting a file in another package's folder; a foreign file
  left in the own folder that also exists in its owner's folder is named as a second copy.
- Download cache: already keyed by the owner (`packageName: entry.package`), so a cat download of
  an animal file is the one animal's and dog's providers find. A unit test proves it
  (`OtherModels` in test_manifest.dart).
- Package wiring: the example and the web harness list both folders under `flutter: assets:`
  (with a `.gitkeep` and .gitignore lines for `assets/<owner>/models/`), CI caches both folders
  and counts the files per folder (cat/dog: 2 own, 4 animal), and the model-loading integration
  test checks the owner-folder layout, the fallback, an explicit directory, the notBundled folder
  and the shared cache (it imports `package:<owner>/<owner>.dart as <x> show <O>Models`, so the
  example depends on the owner package directly).

## 13. Moving to v3.2 (from v3 or v3.1)

v3.2 changes only what the three dependencies did. Modes, reasons, messages, retries and backoff,
the host order, the CLI flags and the native cache sub-path `<pkg>/models-v1` are the v3.1 ones.
The reference is animal_detection 5.0.1, branch `feat/no-model-deps`: one commit, copy what it
does.

### What changed in the core

- `model_sha256.dart` (new): `sha256Hex(bytes)` and the incremental `ModelSha256`
  (`add`, `close`, `closeHex`, `length`). FIPS 180-4, 32-bit masked, correct on the VM, dart2js
  and dart2wasm, and past 512 MB (the bit length is split by division, not shifts). Downloads
  hash while they stream: no second pass over the file.
- `model_http.dart`, `model_http_io.dart`, `model_http_web.dart`, `model_http_stub.dart` (new):
  the public hook `ModelFetcher` (`Future<ModelFetchResponse> get(Uri uri)`,
  `ModelFetcher.platform({Duration timeout})`) and `ModelFetchResponse(statusCode:, body:,
  contentLength:)`. Native: one `dart:io` HttpClient per GET, maxRedirects 10, the connection
  timeout plus a per-chunk idle timeout, the default proxy (HttpClient's own, from the
  environment) and the default `Dart/<version> (dart:io)` User-Agent; the client closes when the
  body ends or is cancelled. Web: `window.fetch` through package:web, the body read with a
  `ReadableStreamDefaultReader` (progress updates while each file arrives), an AbortController
  for the timeout (re-armed per chunk) and for a cancelled body.
- `model_app_folder.dart` (new): `resolveModelAppFolder(...)`, pure Dart (no `dart:io`, every
  input a parameter). `cacheDirectory:` always wins; otherwise:

      iOS      <container>/Library/Application Support                 == path_provider
               (<container>/tmp is Directory.systemTemp, from TMPDIR; Platform.environment
               is always EMPTY on iOS, so $HOME is only a fallback for injected values)
      Android  /data/user/<n>/<app>/files or /data/data/<app>/files,  == path_provider
               from Directory.systemTemp (Flutter's code_cache); anything else: a folder
               under systemTemp, and a one-time note printed
      macOS    ~/Library/Application Support/<CFBundleIdentifier>      == path_provider
               (read from Contents/Info.plist next to the executable, else the exe name)
      Windows  %LOCALAPPDATA%\<exe name>                               (path_provider: Roaming\<company>\<product>)
      Linux    $XDG_DATA_HOME/<exe name> or ~/.local/share/<exe name>  (path_provider on CI: the same folder)
      web      Cache Storage, unchanged

  A folder that cannot be created or written gives `cacheWriteFailed`, and the message tells
  the app to pass `cacheDirectory:`. Windows and Linux apps that used v3/v3.1 download their
  models once more after the upgrade (the old folder is not read); Android, iOS and macOS keep
  them (CI proves the equality, section "CI").
- `model_cache_io.dart` uses it (no path_provider). `ModelProvider.debugCacheDirectory(file)`
  (`@visibleForTesting`) returns the folder the cache writes to (null for bundled, custom and
  web).
- `model_fetch.dart` and `model_cli.dart` take a `ModelFetcher`, not an `http.Client`.
- `clearCache()` deletes only this package's own model files (manifest entries with
  `package == manifest.package`, so a `bundledDirectory` file of another package is left alone)
  and their `<name>.<pid>.<hex>.part` leftovers. `ModelCache.clear(Iterable<String> fileNames)`
  takes the names (it was `clear()`, which deleted EVERY file in the folder: with
  `cacheDirectory:` that was the app's own folder, and cat clearing deleted animal's files).
  On the web it deletes only those names from the package's Cache Storage cache (the cache
  itself once it is empty) and from the memory fallback. Tests: `model_cache_io_test.dart`
  (foreign files and `.part` names, a `cacheDirectory:` app folder, a folder shared by two
  packages), `model_cache_web_test.dart`, `model_provider_test.dart` (another package's files
  survive; download works after a clear), and the integration tests.
- `model_loading_core.dart` exports the new files and adds `modelLoadingCoreVersion = '3.2.0'`.
- No package name, host or URL appears in any core file (doc examples use `my_package`,
  `detector.tflite`).

### Public API change (breaking only for code that passed `httpClient:`)

`httpClient: http.Client?` is REMOVED from `<P>Models.download(...)`,
`<P>Models.bundledThenDownload(...)` and `runModelCli(...)`, and `fetcher: ModelFetcher?` takes
its place (same position, same default: the built-in one). `<pkg>_model_loading.dart` also
exports `ModelFetcher` and `ModelFetchResponse`. `clearCache()` keeps its signature but deletes
only the package's own model files (above). Everything else is unchanged. A version bump
(patch, as animal 5.0.1, or minor) plus a CHANGELOG line saying so.

### Steps per package

1. Regenerate: `python3 <mlload>/core-v3.2/gen_wrapper.py --package <pkg> --prefix <P> --out .`
   (cat/dog: the same flags they used for v3.1, including the shared folders). It copies the 18
   core files and the core tests (new: `model_sha256_test.dart`, `model_app_folder_test.dart`),
   and rewrites `<pkg>_models.dart`, `<pkg>_model_loading.dart`, `bin/download_models.dart`,
   `test/<pkg>_models_test.dart`. Check the core files:
   `(cd <pkg root> && shasum -a 256 -c) < <(grep ' lib/src/model_loading/core/' <mlload>/core-v3.2/CORE-READY-3.2)`.
2. `pubspec.yaml`: remove `crypto`, `http` and `path_provider` from `dependencies:` unless the
   package's OWN code (outside `lib/src/model_loading/`) imports them: `grep -rn
   "package:crypto\|package:http\|package:path_provider" lib bin`. Keep `web: ^1.1.1`. Bump the
   version. gen_wrapper prints a `warning:` line (stderr) while any of the three is still there.
3. `example/pubspec.yaml`: remove the `crypto` and `http` dev_dependencies. KEEP or ADD
   `path_provider` as a dependency (the integration test compares the core's folder with it; in
   animal the example also uses it). `test_harness/model_loading_web/pubspec.yaml`: remove the
   `crypto` and `http` dev_dependencies. No pubspec lists crypto or http afterwards.
4. The integration test (`example/integration_test/model_loading_integration_test.dart`) and
   the web harness test: copy animal's and rename. They replace `http.Client` wrappers with
   `ModelFetcher` subclasses (`_CountingFetcher` around `ModelFetcher.platform()`,
   `_ThrowingFetcher`, `_WrongBytesFetcher`), use `sha256Hex` from
   `package:<pkg>/src/model_loading/core/model_sha256.dart` (with
   `// ignore_for_file: implementation_imports`), check that mode C reports progress during each
   file (`fileBytes < fileTotal` more than once) and that its files are in
   `debugCacheDirectory`, and add the 'app folder' group. That group expects, with the
   example's ids:
   - Android, iOS, macOS: `getApplicationSupportDirectory()` + `/<pkg>/models-v1` (macOS also
     checks the folder ends with `/<macOS PRODUCT_BUNDLE_IDENTIFIER>`);
   - Windows: `%LOCALAPPDATA%\<BINARY_NAME>\<pkg>\models-v1`;
   - Linux: `$XDG_DATA_HOME` or `$HOME/.local/share`, then `/<BINARY_NAME>/<pkg>/models-v1`;
   plus: two providers give the same folder, it is writable, bundled gives null, and it prints
   `APP FOLDER <os>: core=... path_provider=... systemTemp=... exe=...`. Replace
   `animal_detection_example` and `com.example.animalDetectionExample` with the values in the
   package's `example/linux/CMakeLists.txt`, `example/windows/CMakeLists.txt` (BINARY_NAME) and
   `example/macos/Runner/Configs/AppInfo.xcconfig` (PRODUCT_BUNDLE_IDENTIFIER).
5. Any other test or example code that passed `httpClient:` or built an `http.Client` for the
   provider: switch to `fetcher:` with a `ModelFetcher` subclass (tests: `FakeFetcher` and
   `fakeResponse` from `test/model_loading/test_manifest.dart`).
6. README: use the package's README from `<mlload>/docs-v32/<pkg>/README.md` (animal's
   "fetcher" section has the hook, "Where downloads are stored" the per-platform folder table
   and the `clearCache()` rule). CHANGELOG: `<mlload>/docs-v32/<pkg>/CHANGELOG-entry.md` (the
   dependencies removed, `httpClient` -> `fetcher`, the Windows/Linux cache move with one
   re-download, web progress during each file, `clearCache()` own files only).
7. Local: `dart format --set-exit-if-changed` on the package's own files, `flutter analyze`
   (root, example, harness), `flutter test` on the VM, `flutter pub publish --dry-run` (0
   warnings, no .tflite). Never publish.
8. CI: no workflow change is needed for v3.2 itself. The targeted run (section 8 rules) adds a
   dart2wasm unit step: `flutter test --platform chrome --wasm test/model_loading/
   test/<pkg>_models_test.dart test/model_usage_map_test.dart`. Take every fix in
   LEAD-NOTES-V3 (SDK package retries, apt-install + archive restore, the Windows unzip
   stand-in, download_models 3 tries 30 s apart, the iOS launch gate).

### cat and dog (v3.1 -> v3.2)

They include animal_detection's files, so they need animal_detection 5.0.1 (the first with
v3.2): `animal_detection: ^5.0.1` once it is on pub.dev, and a v3.2 animal before that for CI
(a git or path override on the throwaway branch only, never in a published pubspec). Their own
core files move to v3.2 with steps 1 to 8; the shared-folder parts of section 12 are unchanged.

### face, pose, hand, object (v3 -> v3.2)

v3.1 added nothing for packages whose files are all their own, so v3 -> v3.2 is the same steps
1 to 8. Regenerate, never patch a core file.

### What CI showed on animal (see the mlcore32 report)

The 'app folder' group passed on every runner: Android API 34 (systemTemp
`/data/user/0/<app>/code_cache`, core == path_provider `/data/user/0/<app>/files`), iOS
(core == path_provider `<simulator>/data/Containers/Data/Application/<id>/Library/Application
Support`, found from systemTemp `<same container>/tmp`), macOS (core == path_provider, bundle id read from the built XML
Info.plist), Windows (`C:\Users\runneradmin\AppData\Local\animal_detection_example`,
path_provider `...\AppData\Roaming\com.example\animal_detection_example`) and Linux
(`/home/runner/.local/share/animal_detection_example`, the same as path_provider there).

The first iOS 1x run failed every download-mode test: the first core read `$HOME`, and
`Platform.environment` is EMPTY in an iOS app (the Dart VM returns no variables on iOS:
runtime/bin/platform_macos.cc). The fix derives the folder from `Directory.systemTemp`
(`<container>/tmp`, from TMPDIR, which iOS sets for every app). Any package that reads an
environment variable on iOS has the same problem; the shared core no longer does.

The final core (with `clearCache()` deleting only the package's own files) ran on branch
`ci/mlcore32b-animal`: 1x run 48850500247 7/7 green, 10x run 48863197528 70/70 green (10 of each
runner kind). Every cancel there was GitHub's zero-step "not acquired by Runner" on macOS/iOS,
rerun; none was a test failure. Then the full CI of PR animal_detection#5.
