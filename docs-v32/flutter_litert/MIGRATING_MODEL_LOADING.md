# Moving a package from its copy of the model-loading core to flutter_litert

This is for the packages that carry a copy of the model-loading core v3.2 in
`lib/src/model_loading/core/` (the 18 files `gen_wrapper.py` copies), and
that now take it from `package:flutter_litert` instead. The code is the same
(`modelLoadingCoreVersion` `'3.2.0'` in both), so the move changes imports
and the pubspec, not behaviour.

The worked list is the seven detection packages at the end. cat_detection and
dog_detection differ from the others because they use four files of
animal_detection.

> **Depends on flutter_litert 4.4.0, which is being built.** The library
> names (`model_loading.dart`, `model_loading_manifest.dart`,
> `model_loading_cli.dart`) and `gen_wrapper.py --core flutter_litert` are
> the planned ones. Check them against the released 4.4.0 before you start.

## What moves where

| In the package today | From flutter_litert |
|---|---|
| `core/model_manifest.dart`, `core/model_usage_scanner.dart` | `package:flutter_litert/model_loading_manifest.dart` (pure Dart) |
| `core/model_cli.dart` | `package:flutter_litert/model_loading_cli.dart` (pure Dart with `dart:io`) |
| `core/model_loading_core.dart` and everything it exports: `model_errors`, `model_http` (`ModelFetcher`, `ModelFetchResponse`), `model_manifest`, `model_progress`, `model_provider`, `model_sha256` (`ModelSha256`, `sha256Hex`) | `package:flutter_litert/model_loading.dart` |
| `core/model_app_folder.dart`, `model_cache*.dart`, `model_fetch.dart`, `model_http_io.dart`, `model_http_web.dart`, `model_http_stub.dart` | Inside flutter_litert, not public. |
| `test/model_loading/` (the core's own tests) | flutter_litert's tests. |
| The generated manifest, models class, export file, `bin/download_models.dart` and `test/<package>_models_test.dart` | Stay in the package, regenerated with new imports. |
| The package's `hosts/`, `releases/`, `descriptions/` and `usage/` inputs | Unchanged. |

## Steps

1. **Check the starting point.** The package's
   `lib/src/model_loading/core/model_loading_core.dart` has
   `modelLoadingCoreVersion = '3.2.0'`, and `crypto`, `http` and
   `path_provider` are no longer needed by the core. (v3.2 removed them; if
   the package still lists them for its own code, keep those.)

2. **Raise flutter_litert.** In `pubspec.yaml`:

   ```yaml
   dependencies:
     flutter_litert: ^4.4.0
   ```

   Remove `crypto`, `http` and `path_provider` if nothing else in the
   package imports them (`grep -rn "package:crypto\|package:http/\|package:path_provider" lib bin test example`).

3. **Regenerate the wrapper** with the same inputs as before:

   ```sh
   python3 gen_wrapper.py --package <package> --prefix <Prefix> --out . \
     --core flutter_litert
   ```

   It writes the manifest, the models class, the export file and the
   command importing flutter_litert's libraries, and no longer writes
   `lib/src/model_loading/core/` or `test/model_loading/`.

4. **Delete the copied core:** `lib/src/model_loading/core/` and
   `test/model_loading/`. Then run
   `grep -rn "model_loading/core/" lib bin test example` and change every
   hand-written import that is left:

   | Old import (`package:<package>/src/model_loading/core/...`) | New import |
   |---|---|
   | `model_usage_scanner.dart`, `model_manifest.dart` | `package:flutter_litert/model_loading_manifest.dart` |
   | `model_provider.dart`, `model_sha256.dart`, `model_errors.dart`, `model_http.dart`, `model_progress.dart`, `model_loading_core.dart` | `package:flutter_litert/model_loading.dart` |
   | `model_cli.dart` | `package:flutter_litert/model_loading_cli.dart` |

   In the seven packages these are `test/model_usage_map_test.dart` (the
   scanner) and, in animal_detection, also
   `example/integration_test/model_loading_integration_test.dart` (the
   provider and `sha256Hex`).

5. **Keep the public names the same.** The package's export file still
   shows `ModelAttempt`, `ModelErrorReason`, `ModelException`,
   `ModelFetchResponse`, `ModelFetcher`, `ModelFile`, `ModelHost`,
   `ModelDownloadProgress`, `ModelDownloadProgressCallback`,
   `<Prefix>ModelException` and `<Prefix>Models`. An app's code does not
   change.

6. **Optional: the `enabled_values` gate** (being added in
   4.4.0). Where an option only matters for some values of an enum option,
   add `"enabled_values"` next to `"enabled_by"` in `usage/<package>.json`,
   regenerate, and add the case to `test/model_usage_map_test.dart`. Today
   this is cat_detection and dog_detection (see below).

7. **Check:**

   ```sh
   flutter pub get
   dart format --output=none --set-exit-if-changed .
   flutter analyze
   flutter test
   dart run <package>:download_models --list
   ```

   and the package's CI, including the web build and the model-loading
   integration test. The download cache folder is the same as with the copy
   (`<app folder>/<package>/<release tag>`), so there is no cache move to
   test.

8. **Release** as a minor version (`x.1.0`): nothing public changes, but the
   minimum flutter_litert does.

## What the package's apps notice

- Nothing in their code. The modes, options, messages, retries, hosts,
  command flags and cache folders are the same.
- `ModelException`, `ModelErrorReason`, `ModelFile` and the other shared
  names become one type across every migrated package. With copied cores
  each package has its own, so an app importing two detection packages must
  import one with a prefix to use these names; once both packages take them
  from flutter_litert, the same names come from one library and the prefix is
  no longer needed. Each package's own `<Prefix>ModelException` and
  `<Prefix>Models` stay separate.
- An app must be able to use flutter_litert 4.4.0.

## The seven packages

| Package | Version with the copy | Prefix | Hand-written core imports | Notes |
|---|---|---|---|---|
| face_detection_tflite | 7.0.1 | `Face` | `test/model_usage_map_test.dart` | Release tag `models-v2`. |
| pose_detection | 4.0.1 | `Pose` | `test/model_usage_map_test.dart` | Release tag `models-v3`. |
| hand_detection | 5.0.1 | `Hand` | `test/model_usage_map_test.dart` | |
| object_detection | 2.0.1 | `Object` | `test/model_usage_map_test.dart` | |
| animal_detection | 5.0.1 | `Animal` | `test/model_usage_map_test.dart`, `example/integration_test/model_loading_integration_test.dart` | Move it first: cat and dog use its files. |
| cat_detection | 5.0.1 | `Cat` | `test/model_usage_map_test.dart` | Shared animal files; see below. |
| dog_detection | 5.0.1 | `Dog` | `test/model_usage_map_test.dart` | Shared animal files; see below. |

### cat_detection and dog_detection

They depend on animal_detection and bundle four of its files, through
`"include": {"animal_detection": [...]}` in `usage/<package>.json`. Those
files keep `package: 'animal_detection'` and `bundledDirectory:
'assets/animal_detection/models'` in the generated manifest, so they are
still bundled into, read from and cached in animal_detection's folders.

- Move animal_detection first, then raise cat and dog to the animal_detection
  version that uses flutter_litert, and regenerate them so the embedded
  animal files match animal's `releases/animal_detection.json`.
- Their pubspec must require at least the animal_detection version whose
  files and folders they embed (`animal_detection: ^5.0.1` for core v3.2;
  the v3.2 branches still say `^5.0.0`).
- Add the `enabled_values` gate to `poseModel`: it only matters when `mode`
  is `full` or `poseOnly`:

  ```json
  {"parameter": "poseModel", "enum": "AnimalPoseModel", "default": "rtmpose",
   "enabled_by": "mode", "enabled_values": ["full", "poseOnly"],
   "values": {"rtmpose": [...], "hrnet": [...]}}
  ```

  Copy the `values` from the current usage file. Without the gate,
  `download_models --auto` bundles the HRNet pose model
  (`superanimal_hrnet_w32_float16.tflite`, 57 MB) for a call such as
  `CatDetector(mode: CatDetectionMode.faceOnly, poseModel: AnimalPoseModel.hrnet)`,
  or when `poseModel` is a variable, although face-only mode loads no pose
  model (the same for dog with `DogDetectionMode`).
