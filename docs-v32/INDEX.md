# Model-loading docs for core v3.2: index

Written 2026-12-11 by worker mldocs32 from core-v3.2 as it was that day
(`/Volumes/6TB-2024/_scratch/mlload/core-v3.2/`) and the animal_detection
pilot (`feat/no-model-deps`, regenerated with core v3.2). Line numbers are
in `core-v3.2/lib/src/model_loading/core/`; re-check them when the core is
final.

## Files

| File | What it is |
|---|---|
| `face_detection_tflite/README.md` | The full README of face_detection_tflite 7.0.1: main's README with "Getting the models" and every model-loading part rewritten for core v3.2. |
| `pose_detection/README.md` | The same for pose_detection 4.0.1, plus a 4.0.1 migration note before the 4.0.0 one. |
| `hand_detection/README.md` | The same for hand_detection 5.0.1. |
| `object_detection/README.md` | The same for object_detection 2.0.1. |
| `animal_detection/README.md` | The same for animal_detection 5.0.1 (its old cache and error sections now point to "Getting the models"). |
| `cat_detection/README.md` | The same for cat_detection 5.0.1, with the files it shares with animal_detection. |
| `dog_detection/README.md` | The same for dog_detection 5.0.1, with the files it shares with animal_detection. |
| `<package>/CHANGELOG-entry.md` | The .0.1 entry, the same wording in all 7 with names, versions and release tags swapped (cat and dog have one more bullet: animal_detection 5.0.1). |
| `flutter_litert/README-model-loading.md` | The "Model loading for packages" section for flutter_litert's README: for package authors. Parts that depend on the flutter_litert 4.4.0 work are marked "Being added for 4.4.0". |
| `flutter_litert/MIGRATING_MODEL_LOADING.md` | Moving a package from its copy of core v3.2 to flutter_litert, with the 7 packages as the worked list. |
| `INDEX.md` | This file. |

The generators are in `/Volumes/6TB-2024/_scratch/mlload/work/mldocs32/scripts/`
(`gen_readmes.py`, `gen_changelogs.py`, `snippets.py`): rerun
`python3 -I gen_readmes.py /Volumes/6TB-2024/_scratch/mlload/work/mldocs32 /Volumes/6TB-2024/_scratch/mlload/docs-v32`
after a core change to rebuild the 7 READMEs from the package sources and
manifests.

## Every documented name and the code that proves it

| Name or behaviour | core-v3.2 file:line |
|---|---|
| `modelLoadingCoreVersion` | `model_loading_core.dart:18` |
| `ModelHost (id, label, base)` | `model_manifest.dart:11` |
| `ModelFile` | `model_manifest.dart:28` |
| `ModelFile.bundledDirectory` | `model_manifest.dart:72` |
| `ModelFile.hostsFor` | `model_manifest.dart:75` |
| `ModelSource` | `model_manifest.dart:79` |
| `ModelManifest` | `model_manifest.dart:94` |
| `ModelManifest.bundledDirectoryOf` | `model_manifest.dart:148` |
| `ModelManifest.bundledDirectories` | `model_manifest.dart:155` |
| `ModelManifest.defaultHosts({web})` | `model_manifest.dart:165` |
| `ModelManifest.downloadCommand` | `model_manifest.dart:177` |
| `ModelManifest.pubspecAssetLine` | `model_manifest.dart:183` |
| `ModelManifest.sources` | `model_manifest.dart:197` |
| `ModelUsage (triggers, baseFiles, options, tokens)` | `model_manifest.dart:254` |
| `ModelOption (parameter, enumType, defaultValue, values)` | `model_manifest.dart:281` |
| `ModelOption.enabledBy (bool only)` | `model_manifest.dart:308` |
| `ModelUsageScan (used, files, reasons)` | `model_usage_scanner.dart:13` |
| `scanModelUsage` | `model_usage_scanner.dart:34` |
| `reason line format` | `model_usage_scanner.dart:56` |
| `trigger mentioned, never called: defaults` | `model_usage_scanner.dart:105` |
| `tokens skip a call's own option arguments` | `model_usage_scanner.dart:51` |
| `sha256Hex` | `model_sha256.dart:13` |
| `ModelSha256` | `model_sha256.dart:17` |
| `ModelFetchResponse (statusCode, contentLength, body)` | `model_http.dart:16` |
| `ModelFetcher` | `model_http.dart:43` |
| `ModelFetcher.platform({timeout})` | `model_http.dart:49` |
| `ModelFetcher.get` | `model_http.dart:54` |
| `native fetcher: 10 redirects, default proxy` | `model_http_io.dart:18` |
| `retryable statuses 408, 429, 5xx` | `model_fetch.dart:162` |
| `retry waits 1 s, 2 s` | `model_fetch.dart:101` |
| `attemptsPerHost default 3` | `model_fetch.dart:47` |
| `attemptsPerHost / timeout ArgumentError` | `model_fetch.dart:51` |
| `timeout between chunks` | `model_fetch.dart:178` |
| `ModelProvider` | `model_provider.dart:25` |
| `ModelProvider.bundled` | `model_provider.dart:32` |
| `ModelProvider.download` | `model_provider.dart:50` |
| `ModelProvider.bundledThenDownload` | `model_provider.dart:75` |
| `ModelProvider.custom` | `model_provider.dart:101` |
| `timeout default 30 s` | `model_provider.dart:56` |
| `ModelProvider.manifest` | `model_provider.dart:119` |
| `ModelProvider.allowedModels` | `model_provider.dart:122` |
| `ModelProvider.createException (@protected)` | `model_provider.dart:148` |
| `ModelProvider.sourcesFor` | `model_provider.dart:157` |
| `ModelProvider.load` | `model_provider.dart:165` |
| `ModelProvider.missing` | `model_provider.dart:186` |
| `ModelProvider.download (method)` | `model_provider.dart:204` |
| `progress: one event with fileCount 0` | `model_provider.dart:223` |
| `ModelProvider.isAvailable` | `model_provider.dart:264` |
| `ModelProvider.remove` | `model_provider.dart:274` |
| `ModelProvider.clearCache` (own files only) | `model_provider.dart:288` |
| `clearCache: only the named files and their .part leftovers (native)` | `model_cache_io.dart:76` |
| `clearCache: only the named entries (web)` | `model_cache_web.dart:79` |
| `ModelProvider.debugRetryDelay` | `model_provider.dart:116` |
| `ModelProvider.debugCacheDirectory` | `model_provider.dart:303` |
| `allowedModels ArgumentError` | `model_provider.dart:590` |
| `ModelErrorReason` | `model_errors.dart:8` |
| `notBundled` | `model_errors.dart:10` |
| `notAllowed` | `model_errors.dart:14` |
| `offline` | `model_errors.dart:18` |
| `timeout` | `model_errors.dart:21` |
| `notFound` | `model_errors.dart:25` |
| `httpError` | `model_errors.dart:28` |
| `checksumMismatch` | `model_errors.dart:31` |
| `cacheWriteFailed` | `model_errors.dart:35` |
| `ModelAttempt` | `model_errors.dart:39` |
| `ModelException` | `model_errors.dart:86` |
| `overallReason` | `model_errors.dart:114` |
| `summarizeAttempts` | `model_errors.dart:145` |
| `ModelDownloadProgress` | `model_progress.dart:8` |
| `ModelDownloadProgress.fraction` | `model_progress.dart:45` |
| `ModelDownloadProgressCallback` | `model_progress.dart:58` |
| `cliExitOk (0)` | `model_cli.dart:17` |
| `cliExitFailure (1)` | `model_cli.dart:20` |
| `cliExitUsage (64)` | `model_cli.dart:23` |
| `runModelCli` | `model_cli.dart:30` |
| `addPubspecAsset` | `model_cli.dart:337` |
| `--list output` | `model_cli.dart:436` |
| `resolveModelAppFolder (cache folder per platform)` | `model_app_folder.dart:60` |
| `web Cache Storage name` | `model_cache_web.dart:19` |
| `web in-memory fallback` | `model_cache_web.dart:23` |

## Not in core v3.2 (documented as being added for 4.4.0)

| Name | Where it exists today |
|---|---|
| `ModelOption.enabledValues` / `"enabled_values"` | Only the v3.1 migration proof (`hcornellier/flutter_litert` `ci/mlload-migration-proof`, `lib/src/model_loading/model_manifest.dart:281-320`). |
| `gen_wrapper.py --core flutter_litert` | The same proof's `gen_wrapper.py`; core-v3.2's has only `--package`, `--prefix`, `--out`, `--release-tag`, `--include`, `--usage`, `--no-format`. |
| `package:flutter_litert/model_loading.dart`, `model_loading_manifest.dart`, `model_loading_cli.dart` | The same proof (three libraries). In core v3.2: `core/model_loading_core.dart` and `core/model_cli.dart`. |
| `modelLoadingCoreMajor`, `modelLoadingCoreMinor`, `isModelLoadingCoreCompatible` | Only the proof; not documented as API, only mentioned as undecided. |

## Package names used in the 7 READMEs

Checked against each package's source in
`/Volumes/6TB-2024/_scratch/mlload/work/mldocs32/v32/<package>/` (animal:
`work/mldocs32/animal_pilot/`). Every models class is at
`lib/src/model_loading/<package>_models.dart:40`.

| Package | Models class | `modelFilesFor` |
|---|---|---|
| face_detection_tflite | `FaceModels` | `lib/src/face_detector.dart:245`, web `lib/src/web/face_detector_web.dart:291` |
| pose_detection | `PoseModels` | `lib/src/detector/pose_detector_native.dart:99`, web `pose_detector_web.dart:106`, `pose_detector_unsupported.dart:33` |
| hand_detection | `HandModels` | `lib/src/hand_detector.dart:116`, web `lib/src/web/hand_detector_web.dart:40` |
| object_detection | `ObjectModels` | `lib/src/object_detector.dart:97` |
| animal_detection | `AnimalModels` | `lib/src/animal_detector.dart:139` |
| cat_detection | `CatModels` | `lib/src/cat_detector.dart:279` |
| dog_detection | `DogModels` | `lib/src/dog_detector.dart:283` |
