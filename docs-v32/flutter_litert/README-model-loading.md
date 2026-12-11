## Model loading for packages

`package:flutter_litert/model_loading.dart` is for packages built on
flutter_litert whose models are too large to publish with their code. The
package keeps a manifest of its model files (name, size, SHA-256 and hosts),
and the apps that use it choose where the files come from:

| Mode | What the app does | At run time |
|---|---|---|
| A. Bundled, chosen for you (the default) | Runs `dart run <package>:download_models` before the build | The files are app assets. No network. |
| B. Bundled, chosen by you | Runs `download_models --models a,b` or `--all` | The same as A. |
| C. Downloaded | Nothing before the build | Each file is downloaded on first use, checked against its SHA-256 and cached. |
| D. Mixed | Bundles some files | Bundled files first; the others are downloaded, or refused when they are not in `allowedModels`. |
| Custom | Passes a function | The app's own storage, server or authentication. |

This is the core that the detection packages (face_detection_tflite,
pose_detection, hand_detection, object_detection, animal_detection,
cat_detection, dog_detection) carry as a copy today, as "core v3.2"
(`modelLoadingCoreVersion` `'3.2.0'`). It contains no package name, model
list, host or URL: all of those live in each package's generated manifest.

### The libraries

| Import | Contents | Runs |
|---|---|---|
| `package:flutter_litert/model_loading.dart` | `ModelProvider` (the four modes and custom), `ModelException`, `ModelErrorReason`, `ModelAttempt`, `ModelDownloadProgress`, `ModelFetcher`, `ModelFetchResponse`, `ModelSha256`, `sha256Hex`, `modelLoadingCoreVersion`, and everything in `model_loading_manifest.dart` | In the app, on every platform including the web. Imports Flutter. |
| `package:flutter_litert/model_loading_manifest.dart` | `ModelManifest`, `ModelFile`, `ModelHost`, `ModelSource`, `ModelUsage`, `ModelOption`, `scanModelUsage` | Anywhere: pure Dart, with no Flutter and no `dart:io` import. |
| `package:flutter_litert/model_loading_cli.dart` | `runModelCli` and the exit codes `cliExitOk` (0), `cliExitFailure` (1) and `cliExitUsage` (64), and everything in `model_loading_manifest.dart` | Only under `dart run`: pure Dart with `dart:io`, no Flutter import, directly or transitively. |

None of them is exported by `package:flutter_litert/flutter_litert.dart`. An
app normally never imports them: it uses the models class of the package it
depends on.

> **Being added for 4.4.0.** The three-library split is the layout
> of the earlier v3.1 migration proof. In the copied core v3.2 every
> app-side name is exported by one file, `core/model_loading_core.dart`, and
> the CLI is `core/model_cli.dart`; the manifest file imports
> `core/model_manifest.dart` only. Confirm the final library names when the
> 4.4.0 change is ready.

### Building a package on it

A package needs four things, and the generator writes all of them:

1. a manifest (`lib/src/model_loading/<package>_model_manifest.dart`), pure
   Dart, so that both the app and the command can import it;
2. a models class and an exception type
   (`lib/src/model_loading/<package>_models.dart`);
3. a public export file (`lib/src/model_loading/<package>_model_loading.dart`),
   exported by every public library of the package, native and web;
4. the command, `bin/download_models.dart`.

#### Generating them

```sh
python3 gen_wrapper.py --package my_detection --prefix My --out . \
  --core flutter_litert
```

The inputs, one file each per package:

| Input | What it holds |
|---|---|
| `releases/<package>.json` | Every asset of the models release: `{"<file>": {"sha256", "size", "in_git", ...}}`. Only files matching `--include` (default `*.tflite`) become model files. |
| `hosts/<package>.json` | The hosts, in order: `{"release_tag", "hosts": [{"id": "github" or "huggingface", "label", "native": <base URL>, "web": <base URL>, "files": "*" or [names], "web_files": "*", "in_git" or [names]}]}`. A file gets only the hosts that carry it. |
| `descriptions/<package>.json` | One line per file: `{"<file>": "<what it is for>"}`. |
| `usage/<package>.json` | The usage map for `--auto` (see [The usage map](#the-usage-map)). |

Other flags: `--release-tag` (default `models-v1`), `--include <glob>`
(repeatable), `--usage <path>` (default `usage/<package>.json`) and
`--no-format`. The generator uses the Python standard library only and runs
`dart format` on what it writes.

> **Being added for 4.4.0.** `--core flutter_litert` is the mode
> that imports flutter_litert's libraries instead of copying the core into
> `lib/src/model_loading/core/`. The core v3.2 `gen_wrapper.py` does not have
> it yet: it always copies the 18 core files and the core tests.

#### The manifest

Generated; shown here so you know what it holds:

```dart
// lib/src/model_loading/my_detection_model_manifest.dart
import 'package:flutter_litert/model_loading_manifest.dart';

const _github = ModelHost(
  id: 'github',
  label: 'GitHub',
  base: 'https://github.com/me/my_detection/releases/download/models-v1',
);

const _githubWeb = ModelHost(
  id: 'github',
  label: 'GitHub',
  base: 'https://raw.githubusercontent.com/me/my_detection/models-v1/assets/models',
);

const ModelManifest myDetectionModelManifest = ModelManifest(
  package: 'my_detection',
  modelsClass: 'MyModels',
  bundledDirectory: 'assets/my_detection/models',
  files: [
    ModelFile(
      name: 'detector.tflite',
      sizeBytes: 1048576,
      sha256: '0000000000000000000000000000000000000000000000000000000000000000',
      description: 'Finds the objects.',
      package: 'my_detection',
      version: 'models-v1',
      nativeHosts: [_github],
      webHosts: [_githubWeb],
    ),
    ModelFile(
      name: 'detector_large.tflite',
      sizeBytes: 8388608,
      sha256: '1111111111111111111111111111111111111111111111111111111111111111',
      description: 'The more accurate detector.',
      package: 'my_detection',
      version: 'models-v1',
      nativeHosts: [_github],
      webHosts: [_githubWeb],
    ),
  ],
  usage: ModelUsage(
    triggers: ['MyDetector'],
    baseFiles: [],
    options: [
      ModelOption(
        parameter: 'model',
        enumType: 'MyModel',
        defaultValue: 'small',
        values: {
          'small': ['detector.tflite'],
          'large': ['detector_large.tflite'],
        },
      ),
    ],
    tokens: {
      'MyModel.small': ['detector.tflite'],
      'MyModel.large': ['detector_large.tflite'],
      'MyModel.values': ['detector.tflite', 'detector_large.tflite'],
    },
  ),
);
```

| `ModelFile` field | Meaning |
|---|---|
| `name`, `sizeBytes`, `sha256`, `description` | The file, its size in bytes, its lowercase hex SHA-256 and one line about it. |
| `package`, `version` | The package that owns the file and its release tag. They name the download cache folder: `<package>/<version>`. |
| `nativeHosts`, `webHosts` | The hosts that carry the file, in order, off and on the web. |
| `bundledDirectory` | The asset folder of a file owned by another package (see [Files shared between packages](#files-shared-between-packages)); null for the package's own files, which use `ModelManifest.bundledDirectory`. |

A `ModelHost` is an `id` (the kind of host, such as `github` or
`huggingface`), a `label` (shown in messages, such as `GitHub`) and a `base`
URL; the file is served at `<base>/<name>`.

#### The models class

Generated; this is all it contains:

```dart
// lib/src/model_loading/my_detection_models.dart
import 'package:flutter/foundation.dart';
import 'package:flutter_litert/model_loading.dart';

import 'my_detection_model_manifest.dart';

/// A model file of my_detection could not be loaded.
class MyModelException extends ModelException {
  const MyModelException({
    required super.reason,
    required super.file,
    required super.message,
    super.attempts,
  });

  @override
  String toString() => 'MyModelException: $message';
}

/// Where my_detection gets its model files.
class MyModels extends ModelProvider {
  MyModels.bundled({super.directory, super.bundle})
    : super.bundled(myDetectionModelManifest);

  MyModels.download({
    super.hosts,
    super.allowedModels,
    super.cacheDirectory,
    super.attemptsPerHost,
    super.timeout,
    super.fetcher,
  }) : super.download(myDetectionModelManifest);

  MyModels.bundledThenDownload({
    super.directory,
    super.bundle,
    super.hosts,
    super.allowedModels,
    super.cacheDirectory,
    super.attemptsPerHost,
    super.timeout,
    super.fetcher,
  }) : super.bundledThenDownload(myDetectionModelManifest);

  MyModels.custom(Future<Uint8List> Function(String file) load)
    : super.custom(myDetectionModelManifest, load);

  /// Every model file, with its size, SHA-256 and hosts.
  static List<ModelFile> get files => myDetectionModelManifest.files;

  /// The hosts [MyModels.download] uses by default on this platform.
  static List<String> get defaultHosts =>
      myDetectionModelManifest.defaultHosts(web: kIsWeb);

  @override
  @protected
  MyModelException createException({
    required ModelErrorReason reason,
    required String file,
    required List<ModelAttempt> attempts,
    required String message,
  }) => MyModelException(
    reason: reason,
    file: file,
    attempts: attempts,
    message: message,
  );
}
```

The export file makes these names public, and nothing else:

```dart
// lib/src/model_loading/my_detection_model_loading.dart
export 'package:flutter_litert/model_loading.dart'
    show
        ModelAttempt,
        ModelErrorReason,
        ModelException,
        ModelFetchResponse,
        ModelFetcher,
        ModelFile,
        ModelHost,
        ModelDownloadProgress,
        ModelDownloadProgressCallback;
export 'my_detection_models.dart' show MyModelException, MyModels;
```

#### The command

`bin/download_models.dart`:

```dart
import 'dart:io';

import 'package:flutter_litert/model_loading_cli.dart';
import 'package:my_detection/src/model_loading/my_detection_model_manifest.dart';

Future<void> main(List<String> arguments) async {
  exitCode = await runModelCli(arguments, myDetectionModelManifest);
}
```

`runModelCli(arguments, manifest, {ModelFetcher? fetcher, StringSink? out,
StringSink? err, String? workingDirectory, Duration retryDelay})` returns the
exit code; the named parameters are for tests.

#### The detector

Every public API that loads models takes one parameter, `MyModels? models`.
Inside, use `final provider = models ?? MyModels.bundled();` and
`await provider.load(name)` for exactly the files the configuration needs, on
first use. Add a static `modelFilesFor(...)` with the same configuration
arguments that returns that list, so apps can call `missing`, `download` and
`isAvailable` for a configuration:

```dart
class MyDetector {
  MyDetector({this.model = MyModel.small});

  final MyModel model;

  static List<String> modelFilesFor({MyModel model = MyModel.small}) => [
    model == MyModel.small ? 'detector.tflite' : 'detector_large.tflite',
  ];

  Future<void> initialize({MyModels? models}) async {
    final provider = models ?? MyModels.bundled();
    for (final file in modelFilesFor(model: model)) {
      final Uint8List bytes = await provider.load(file);
      // Interpreter.fromBuffer(bytes), ...
    }
  }
}
```

Providers and `rootBundle` do not cross isolates: load the bytes on the
calling isolate and send them (for example as `TransferableTypedData`).

Keep the usage map and `modelFilesFor` in agreement with a test: for every
combination of options, `scanModelUsage` of a one-line call must equal
`modelFilesFor` with the same options.

### The usage map

`dart run <package>:download_models` with no flags (or `--auto`) scans the
app's `lib/**/*.dart` for the uses the manifest's `ModelUsage` lists, and
bundles the files they need. The generator reads it from
`usage/<package>.json`:

```json
{
  "triggers": ["MyDetector"],
  "base_files": [],
  "options": [
    {"parameter": "enableExtra", "default": "false",
     "values": {"true": [], "false": []}},
    {"parameter": "model", "enum": "MyModel", "default": "small",
     "enabled_by": "enableExtra",
     "values": {"small": ["detector.tflite"], "large": ["detector_large.tflite"]}}
  ],
  "tokens": {
    "MyModel.small": ["detector.tflite"],
    "MyModel.large": ["detector_large.tflite"],
    "MyModel.values": ["detector.tflite", "detector_large.tflite"]
  },
  "include": {"other_package": ["shared.tflite"]}
}
```

| Key (`ModelUsage` / `ModelOption` field) | Meaning |
|---|---|
| `triggers` (`triggers`) | The class or function names that mean "the package is used". A match is the name as a whole word, with an optional `.named` part and an optional call. |
| `base_files` (`baseFiles`) | Files needed whenever a trigger is used. |
| `options` (`options`) | Named arguments of a trigger call that choose files. `parameter`, `enum` (`enumType`, absent for a bool), `default` (`defaultValue`) and `values` (the files of each value; a bool's keys are `true` and `false`). |
| `enabled_by` (`enabledBy`) | The name of a bool option that must be able to be true for this option to need any file. It must name a bool option. |
| `tokens` (`tokens`) | Any other name anywhere in `lib/` that needs files, such as an enum value stored in a variable, or `Enum.values`. A token inside a trigger call's own option argument is not counted again. |
| `include` | The files of another package this package uses (see [Files shared between packages](#files-shared-between-packages)). |

How the scan decides:

- Comments and the text inside strings are removed first. There is no
  analyzer: it reads names, not types.
- For each call of a trigger, the call's top-level named arguments are read
  (nested parentheses, brackets and braces are handled). A missing argument
  takes its default. `true`, `false`, `Enum.value` and `.value` are
  constants and take that value's files. Anything else (a variable, a
  condition) takes the files of every value, and the reason says so.
- An option whose `enabled_by` bool can only be `false` in that call is
  skipped.
- If a trigger is mentioned but never called, the defaults are used once.
- If no trigger appears at all, nothing is bundled and the command exits
  with code 1.
- The command prints one reason per decision, such as
  `lib/main.dart:12: MyDetector(...) -> detector_large.tflite` or
  `lib/main.dart:20: uses MyModel.values -> detector.tflite, detector_large.tflite`.

> **Being added for 4.4.0: `enabled_values`.** In core v3.2,
> `enabled_by` can only name a bool. The gate being added lets an option
> depend on the value of an enum option: `"enabled_by": "mode",
> "enabled_values": ["full", "poseOnly"]` (Dart: `ModelOption.enabledValues`).
> cat_detection and dog_detection need it: their `poseModel` option only
> matters when `mode` is `full` or `poseOnly`, and without the gate `--auto`
> bundles the HRNet pose model for
> `CatDetector(mode: CatDetectionMode.faceOnly, poseModel: AnimalPoseModel.hrnet)`.

### What the package's apps get

Every mode is a constructor of the package's models class:

```dart
// A and B. Before the build: dart run my_detection:download_models
await detector.initialize(); // = models: MyModels.bundled()

// C. Downloaded on first use, or ahead of time with progress.
final models = MyModels.download();
final files = MyDetector.modelFilesFor(model: MyModel.large);
if ((await models.missing(files)).isNotEmpty) {
  await models.download(files, onProgress: (p) => print(p.fraction));
}
await detector.initialize(models: models);

// D. Bundled files first; only detector_large.tflite may be downloaded.
await detector.initialize(
  models: MyModels.bundledThenDownload(
    allowedModels: {'detector_large.tflite'},
  ),
);

// Custom. The bytes are used as returned: no SHA-256 check, no cache.
await detector.initialize(
  models: MyModels.custom((file) => myStorage.read(file)),
);
```

`bundled({String? directory, AssetBundle? bundle})` reads from `directory`
(default: each file's asset folder) through `bundle` (default `rootBundle`),
and never uses the network.

`download(...)` and `bundledThenDownload(...)` take these options, all
optional:

| Option | Default | What it does |
|---|---|---|
| `hosts` | `MyModels.defaultHosts` | The hosts to download from, in order. Replaces the defaults; spread `...MyModels.defaultHosts` after your own to keep them as fallbacks. |
| `allowedModels` | every file | The only files ever downloaded. Any other file fails with `notAllowed` without touching the network. A name that is not a file of the package throws `ArgumentError` when the provider is created. |
| `cacheDirectory` | the app's data folder | Where downloads are stored, on native platforms. Ignored on the web. |
| `attemptsPerHost` | `3` | Attempts at each host before the next one. At least 1, or `ArgumentError`. |
| `timeout` | 30 seconds | The longest wait for a host to answer, and for the next part of a file. Positive, or `ArgumentError`. |
| `fetcher` | `ModelFetcher.platform(timeout: timeout)` | Performs every HTTP GET. |
| `directory`, `bundle` | as in `bundled` | `bundledThenDownload` only. |

The methods, the same in every mode:

| Member | What it does |
|---|---|
| `load(file)` | The bytes of `file`. Concurrent loads of one file share one download. |
| `missing(files)` | The files that are neither bundled nor cached. Never uses the network. Always empty for custom. |
| `download(files, {onProgress})` | Downloads and caches the missing files without loading them. With `bundled`, a missing file fails with `notBundled`; a file not in `allowedModels` fails with `notAllowed`; both before anything is downloaded. |
| `isAvailable(file)` | Bundled, or cached with the right SHA-256 (a bad cached copy is deleted). Always true for custom. |
| `remove(file)`, `clearCache()` | Delete one cached file (any file of the manifest), or the cached copies of the package's own files and partial downloads of them. `clearCache()` deletes nothing else: not another file in a `cacheDirectory:` folder, not the files of another package it uses (that package and the app may still need them). They do nothing for `bundled` and custom. |
| `sourcesFor(file)` | The URLs that would be tried for `file`, in order (none for `bundled` and custom). |
| `MyModels.files`, `MyModels.defaultHosts` | The manifest's files, and the default hosts on this platform. |

`onProgress` receives `ModelDownloadProgress`: `file`, `fileIndex` (from 0),
`fileCount` (the files being downloaded), `fileBytes` and `fileTotal` (this
file), `bytes` and `totalBytes` (all files) and `fraction` (`bytes /
totalBytes`, 0.0 to 1.0). The last event of a successful download has a
`fraction` of 1.0; when nothing is missing there is one event with
`fileCount` 0.

#### hosts and defaultHosts

`defaultHosts` is the list of the hosts of the package's own files, in
manifest order, for the current platform (`ModelManifest.defaultHosts(web:)`).
When `hosts` is given:

- A URL that is a host of any file in the manifest (native or web) stands
  for its kind (its `id`): for each file it means that file's own host of
  that kind on this platform, and a file that has no host of that kind skips
  it. So on the web a GitHub release URL becomes the file's
  `raw.githubusercontent.com` host, and a package's default hosts also reach
  another package's files through that package's hosts.
- Any other URL is a plain base: the file is fetched from
  `<base>/<file name>`, and its label in messages is the host name.
- Trailing slashes are trimmed, empty entries skipped and a URL is tried
  only once. `hosts: []` means nothing is downloaded: reason `notFound`.

Every file is checked against the SHA-256 in the manifest, whichever host
served it, so any mirror is safe.

#### Retries

Each host gets `attemptsPerHost` attempts, with waits of 1 s and then 2 s,
for a network error, a timeout, HTTP 408, 429 or 5xx, and a wrong SHA-256.
Any other status moves to the next host at once (404 counts as `notFound`,
the others as `httpError`). Bytes are hashed while they stream, so there is
no second pass over a large file.

#### fetcher

`ModelFetcher.platform({Duration timeout})` is the built-in fetcher: on
native platforms a `dart:io` `HttpClient` per GET, following up to 10
redirects, with `timeout` as its connection timeout, and the `http_proxy`,
`https_proxy` and `no_proxy` environment variables (`dart:io`'s default; the
operating system's proxy settings are not read); on the web the browser's `fetch`, read as a stream
so progress updates during each file. Pass a subclass to use your own HTTP
stack:

```dart
class MyFetcher extends ModelFetcher {
  @override
  Future<ModelFetchResponse> get(Uri uri) async {
    final response = await myHttp.get(uri);
    return ModelFetchResponse(
      statusCode: response.statusCode,
      contentLength: response.contentLength,
      body: response.byteStream,
    );
  }
}

final models = MyModels.download(fetcher: MyFetcher());
```

`get` follows redirects itself, returns every status as it is, and throws
only when there is no answer at all. The provider does the retries, the
timeouts and the SHA-256 check. `fetcher` replaces the `httpClient`
(`package:http`) option of core v3 and v3.1.

### The `download_models` command

Run in the app's root folder:

```sh
dart run my_detection:download_models                 # --auto: what lib/ uses
dart run my_detection:download_models --models a.tflite,b.tflite
dart run my_detection:download_models --all
dart run my_detection:download_models --list
dart run my_detection:download_models --help
```

| Flag | What it does |
|---|---|
| (none), `--auto` | Scans `lib/` with the usage map and bundles what it needs, printing each reason. Then names the files in the package's folder (or the `--out` folder) that the code no longer needs; it never deletes them. |
| `--models <file>,<file>` | Exactly these files. Repeatable. |
| `--all` | Every file. |
| `--list` | Every file with its size, description, SHA-256 and native host labels (and, for a package that also uses another package's files, the owner and the asset folder of each file). Downloads nothing. |
| `--out <dir>` | Every file into this one folder (inside the app, not its root) instead of each file's own folder. Load them with `MyModels.bundled(directory: '<dir>')`. |
| `--host <url>` | Replaces the default hosts; repeatable, tried in order, with the same meaning as `hosts`. |
| `--force` | Downloads again even when a verified copy is there. |
| `--no-pubspec` | Prints the `pubspec.yaml` lines instead of adding them. |
| `-h`, `--help` | Prints the help. |

Only one of `--auto`, `--models` and `--all` per run; `--help` and `--list`
ignore the others. `--x value` and `--x=value` both work. A file already
there with the right SHA-256 is skipped. Each host gets 3 attempts (1 s and
2 s waits, 30 s timeout); there are no flags for these. Each folder written
to is added under `flutter:` `assets:` in `pubspec.yaml` (`    - <folder>/`,
`ModelManifest.pubspecAssetLine`), unless it is listed already or the folder
is outside the current folder. Exit codes: `0` done, `1` a file failed, no
`lib/` folder, or `--auto` found no use, `64` invalid arguments.

### Where downloads are stored

`<app folder>/<ModelFile.package>/<ModelFile.version>/`, where the app folder
is:

| Platform | App folder |
|---|---|
| Android | `/data/user/<n>/<application id>/files` (or `/data/data/<application id>/files`), the same as `path_provider`'s `getApplicationSupportDirectory()`. If it cannot be found, a folder under the temporary folder, with a note printed once. |
| iOS | `<app container>/Library/Application Support`, the same as `getApplicationSupportDirectory()`. |
| macOS | `~/Library/Application Support/<CFBundleIdentifier>` (read from `Contents/Info.plist`, else the executable name), the same as `getApplicationSupportDirectory()`. |
| Windows | `%LOCALAPPDATA%\<executable name>` (`path_provider` uses `%APPDATA%\<company>\<product>`). |
| Linux | `$XDG_DATA_HOME/<executable name>` when it is an absolute path, else `~/.local/share/<executable name>`. |
| Web | Cache Storage, in a cache named `<package>-<version>`; in memory for the page's lifetime when Cache Storage is not available or full. |

`cacheDirectory:` wins on native platforms: every file goes straight into it,
with no subfolders. It can be any folder of the app: `clearCache()` deletes
only the package's own model files there (and partial downloads of them),
never another file. Writes go to a temporary name and are then renamed. A
folder that cannot be found or written (for example `LOCALAPPDATA` or `HOME`
not set) gives `cacheWriteFailed`.

### Errors

A file that cannot be loaded throws the package's exception, a
`ModelException` with `file`, `reason` (a `ModelErrorReason`), `attempts`
(every `ModelAttempt` in order: the bundle check, the `allowedModels` check,
then each download; each with `host`, `uri`, `reason`, `statusCode`,
`detail` and `outcome`) and `message` (a one-line summary such as
`no bundled copy; GitHub 3x 503; Hugging Face 3x offline`, then the fix).

| `ModelErrorReason` | When | The fix |
|---|---|---|
| `notBundled` | `bundled` and the file is not an asset. | Run the command the message names (`dart run <package>:download_models --models <file>`), add the folder to `pubspec.yaml`, rebuild; or download at run time. |
| `notAllowed` | The file is not in `allowedModels`. Nothing was downloaded. | Add it to `allowedModels`, bundle it, or use a configuration that does not need it. |
| `offline` | No host could be reached. | Check the network; the platform notes below; on the web, CORS. |
| `timeout` | Every attempt timed out (or some were offline and the rest timed out). | Check the connection, or pass a longer `timeout:`. |
| `notFound` | Every host answered 404, or no host carries the file. | Check that each host serves `<host>/<file>`, or spread `defaultHosts` into `hosts`. |
| `httpError` | Other HTTP errors, or a mix. | Try again later; `attempts` shows each answer. |
| `checksumMismatch` | A host sent bytes with the wrong SHA-256. | Fix the mirror; on a public network, sign in to its captive portal. |
| `cacheWriteFailed` | Downloaded and verified, but not stored. | Free some storage, or pass a writable `cacheDirectory:`. |

`ArgumentError` is thrown for a file name that is not in the manifest, and
for an `attemptsPerHost` below 1 or a `timeout` that is not positive.

### Platform notes

Runtime downloads (C and D) only; bundled models need nothing.

- Android release builds need
  `<uses-permission android:name="android.permission.INTERNET"/>`.
- Sandboxed macOS apps need `com.apple.security.network.client` in
  `DebugProfile.entitlements` and `Release.entitlements`.
- iOS, Linux and Windows need nothing.
- On the web every host must send CORS headers. `raw.githubusercontent.com`
  and Hugging Face do; GitHub release downloads
  (`github.com/<owner>/<repo>/releases/download/...`) do not, which is why the
  manifest has separate `webHosts`.

The `offline`, `timeout` and web messages repeat these hints.

### Files shared between packages

A package can use files of another package (cat_detection and dog_detection
use four files of animal_detection). In the usage JSON:
`"include": {"animal_detection": ["superanimal_ssdlite_float16.tflite", ...]}`
(or `"*"`). The generator embeds them with the owner's hosts and checksums,
`package: 'animal_detection'`, and `bundledDirectory:
'assets/animal_detection/models'`. Then:

- `bundled()` without `directory:` reads such a file from its owner's folder
  first, then from the package's own folder. With `directory:`, that folder
  is the only one, for every file.
- The command writes each file to its owner's folder and adds every folder
  it used to `pubspec.yaml`. A file that is already there with the right
  SHA-256 is skipped, whichever package's command put it there. The
  unused-file note never names a file in another package's folder.
- The download cache is the owner's (`<app folder>/animal_detection/...`), so
  a file downloaded through one package is found by the others; `remove` acts
  on it too, but only the owner's `clearCache` deletes it.
- `defaultHosts` lists only the package's own hosts; a default host in
  `hosts` still reaches the owner's host of the same kind.

`ModelManifest.bundledDirectoryOf(name)` and
`ModelManifest.bundledDirectories` give the folders.

### The core version

```dart
import 'package:flutter_litert/model_loading.dart';

const String version = modelLoadingCoreVersion; // '3.2.0'
```

A string, the same in every copy of the core and in flutter_litert.

> **Being decided for 4.4.0.** The earlier v3.1 proof also had
> `modelLoadingCoreMajor`, `modelLoadingCoreMinor` and
> `isModelLoadingCoreCompatible(major:, minor:)`, for generated wrappers to
> assert the core they run on. Core v3.2 has only the string.

### No dependencies

These libraries add no dependency to flutter_litert. The SHA-256 is built in
(`ModelSha256`, `sha256Hex`; FIPS 180-4, the same digest on the VM, dart2js
and dart2wasm, and for files over 512 MB), HTTP is `dart:io`'s `HttpClient`
and the browser's `fetch` through `package:web` (which flutter_litert already
depends on), and the app folder is found without `path_provider`. No
`crypto`, `http` or `path_provider`.

### Moving a package from its copy of the core

See [MIGRATING_MODEL_LOADING.md](MIGRATING_MODEL_LOADING.md).
