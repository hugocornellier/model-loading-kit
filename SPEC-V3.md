# SPEC v3: unified model loading for the 7 detection packages (2026-12-09)

Overrides SPEC.md, SPEC-V2.md and SPEC-V3-draft1.md wherever they differ. Status: DRAFT until Hugo says go.

## 1. Goals (Hugo, Dec 8-9)
- Packages never ship .tflite files on pub.dev; models live on GitHub release `models-v1` + Hugging Face mirror.
- DEFAULT = build-time download + bundled. No network at runtime unless the app opts in.
- Apps get ONLY the models their code uses: loaded, bundled and initialized. Nothing else.
- One API, identical in all 7 packages (prefix swapped), built on a package-agnostic core that moves into
  flutter_litert 4.4.0 or 4.5.0 with no change to app code.
- Retries + ordered backup hosts (app can set primary/secondary/tertiary...), overall % progress, clear errors.
- Works on all 6 platforms (Android, iOS, macOS, Windows, Linux, web); all 4 modes tested on each.
- Licences stated correctly everywhere.

## 2. The 4 modes (an app picks one; one class per package)
| Mode | Setup | Runtime |
|---|---|---|
| A. Bundled, auto (DEFAULT) | `dart run <pkg>:download_models` (no flags = `--auto`) | `detector.initialize()` |
| B. Bundled, chosen | `download_models --models a,b` or `--all` | same |
| C. Runtime download | none | `initialize(models: PModels.download(...))`, `missing()`, `download(onProgress)` |
| D. Mixed | bundle some (A or B) | `PModels.bundledThenDownload(allowedModels: {...})`; others excluded |
Plus `PModels.custom(fn)` (own storage/auth), tested once per platform.

## 3. Public API (face shown; every package identical)
```dart
await detector.initialize();                                   // = models: FaceModels.bundled()
FaceModels.bundled({String directory = 'assets/face_detection_tflite/models', AssetBundle? bundle})
FaceModels.download({List<String>? hosts, Set<String>? allowedModels, String? cacheDirectory,
                     int attemptsPerHost = 3, Duration timeout = const Duration(seconds: 30), http.Client? httpClient})
FaceModels.bundledThenDownload({...both})
FaceModels.custom(Future<Uint8List> Function(String file) load)
// instance: missing(files), download(files, {onProgress}), isAvailable(file), remove(file), clearCache()
// static:   FaceModels.files (name, sizeBytes, sha256, description), FaceModels.defaultHosts
// detector: FaceDetector.modelFilesFor(<config>)  -> files a config needs
class ModelDownloadProgress { file, fileIndex, fileCount, fileBytes, fileTotal, bytes, totalBytes, fraction }
class FaceModelException { ModelErrorReason reason; String file; List<ModelAttempt> attempts; String message; }
enum ModelErrorReason { notBundled, notAllowed, offline, timeout, notFound, httpError, checksumMismatch, cacheWriteFailed }
```
`loadModelBytes:` parameters and the old PModelDownloader / PModelAssetLoader names are removed (majors).
cat/dog: `CatModels`/`DogModels` also cover the animal files they need (routed to animal's manifest/hosts); one
class, one command for a cat-only app.

## 4. Behaviour
- Lazy, use-only loading: `initialize()` loads only what the config needs; optional features (face embeddings,
  segmentation, blendshapes, gestures, etc.) load on first use of their API. mobilefacenet is never loaded unless
  an embedding method is called.
- bundled(): app assets only, never network. Missing file: `notBundled`, message gives the exact command + pubspec line.
- download(): sha256-checked cache, then each host in order, `attemptsPerHost` tries with backoff 1 s, 2 s, 4 s;
  retry network errors, timeouts, 408, 429, 5xx, checksum mismatch; 403/404 go to the next host at once.
  Every byte sha256-verified against the package's table, so any host is safe. App `hosts` replace the defaults
  (spread `FaceModels.defaultHosts` to keep them as fallbacks). Concurrent requests for a file share one download.
- allowedModels: anything else throws `notAllowed` at once, no network.
- Progress: overall totals from the built-in size table, never null.
- Exception message line 1 = what happened across all attempts ("no bundled copy; GitHub 3x 503; Hugging Face
  3x offline"), then the fix (command, INTERNET permission, macOS network.client entitlement, bundle offline).
- defaultHosts: native [GitHub models-v1 release, HF pinned commit]; web [raw.githubusercontent @models-v1, HF].
  Per-file: a file not on HF (SuperAnimal x3, mobilefacenet) lists GitHub only.
  HF bases (pinned): hugocornellier/<package>-models/resolve/<commit> from hfup/result.json.

## 5. CLI `dart run <pkg>:download_models` (same core, hosts, retries, reasons as runtime)
- No flags = `--auto`: token-scan the app's lib/**/*.dart (no `analyzer` dependency, avoids version conflicts)
  for this package's API uses (enum values, constructors, methods) and fetch only the models they need.
  Conservative: a non-constant choice includes every model it could need and prints the line. Prints what it
  chose and why. Writes to `assets/<pkg>/models/`, adds the pubspec asset line if missing (`--no-pubspec` to skip).
- Flags: `--all`, `--models a,b`, `--list`, `--force`, `--out`, `--host <url>` (repeatable). Atomic writes, skips
  files already correct, non-zero exit on failure. Pure Dart (no Flutter import).

## 6. Code layout (extractable)
- `lib/src/model_loading/core/`: package-agnostic, byte-identical in all 7, imports only dart:*, flutter, http,
  crypto, path_provider (+ conditional web). Contains ModelProvider (the 4 modes), ModelManifest, fetcher, cache,
  progress, exception base + reason enum, CLI runner + scanner. No package names anywhere.
- Per package, GENERATED by core/gen_wrapper.py from releases/<repo>.json + descriptions/<repo>.json + a new
  usage map (API identifier -> files): manifest, `PModels`, `PModelException`, bin/download_models.dart.
- Extraction later = move core/ into flutter_litert, change imports, delete the copies. App code unchanged.

## 7. Licences (fold into each package's PR)
- face: README stops saying "all Apache 2.0"; mobilefacenet stated as the sirius-ai/MobileFaceNet_TF checkpoint
  (commit 26021f6, 2019-08-10, Apache-2.0 repo, weights proven by BN-folded match), trained on InsightFace MS1M-V2,
  which InsightFace limits to non-commercial research use; embeddings opt-in by lazy loading. Replacement pending
  worker mlembed (report: reports/mlmfn/REPORT.md).
  HUGO DECISION 2026-12-09: worst case KEEP mobilefacenet with source credit + non-commercial note in README (AgeLapse
  is open source, free, non-commercial). Preferred: replace with a commercially licensed embedder (better adoption)
  if mlembed finds one with similar quality.
- pose: AGPL-3.0 notice + LICENSES/AGPL-3.0.txt + README "Model licences" for yolov8n (swap is Hugo's call).
- animal: SuperAnimal stated as academic non-commercial; species classifier gets the torchvision/ImageNet caveat.
- face/hand/pose/object: licence file added to models-v1 release assets (Apache 4(a)). Old releases untouched.
- cat/dog: remove the stale "higher-accuracy variant" lines; fix the dog numbers.
- HUGO DECISION 2026-12-09 ~10:30 CST: animal 5.0.0 ships with the CURRENT SuperAnimal models (non-commercial, documented); Hugo retrains next week on the Mac, a later major swaps them.
- LICENCE POLICY (Hugo 2026-12-09): cat/dog face landmark models (CatFLW/DogFLW, CC BY-NC 4.0) STAY non-commercial;
  state it clearly to consumers (README top + pub description). Every other package aims for commercial-use models:
  pose yolov8n -> Apache detector (mlposedet), animal SuperAnimal -> permissive replacement (mlanimalre),
  face mobilefacenet -> commercial embedder preferred, else keep with non-commercial note (mlembed).
- Exact texts: hfmirror/LICENSING.md.

## 8. Rollout
1. ONE core worker: core + generator + a test harness app; 4 modes + custom + every error reason on all 6
   platforms; primary-host-down -> HF fallback test (bad first host); HF CORS on web verified.
   Targeted CI 1x per runner kind, then 10x per kind (max-parallel 2 on macOS/iOS).
2. Then 7 package workers in parallel on the frozen core (animal first in review order; it needs a follow-up PR,
   main 11f94321 is merged but unpublished). Each: lazy loading, usage map, README/CHANGELOG (4 recipes +
   migration), licence fixes, integration tests (4 modes + custom + notBundled/notAllowed/fallback per platform),
   targeted 1x then 10x per runner kind, then PR with full CI. Never merge or publish; Hugo does.
3. Hugo publishes animal 5.0.0; cat/dog re-pin `animal_detection: ^5.0.0`, run their remaining counts + full CI.
4. Later: flutter_litert 4.4.0/4.5.0 takes core/; packages bump to use it (one PR each).
Hard rules unchanged: identity hugocornellier, no AI attribution, no em dashes, never EnterWorktree, delete
throwaway branches, never touch old releases/tags.
