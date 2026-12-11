## 5.0.1

* No more `crypto`, `http` or `path_provider` dependency. The SHA-256 check
  is built in, downloads use `dart:io`'s `HttpClient` on native platforms and
  the browser's `fetch` on the web, and the cache folder is found without a
  plugin.
* Breaking for code that passed `httpClient:` to `CatModels.download()`
  or `CatModels.bundledThenDownload()`: it is replaced by `fetcher:`, a
  `ModelFetcher` (one GET returning the status code, the content length and
  the body as a byte stream). Wrap your own HTTP client in a `ModelFetcher`
  to keep using it; see "fetcher" in the README.
* The download cache moved on Windows and Linux (on Android, iOS and macOS
  it is the same folder as before): Windows
  `%LOCALAPPDATA%\<executable name>`, Linux `$XDG_DATA_HOME` or
  `~/.local/share` plus the executable name, each followed by
  `cat_detection/models-v1`. Files cached by 5.0.0 there are downloaded
  once more; the old folder is left on disk.
* Download progress now updates while each file arrives on the web too.
* `clearCache()` now removes only the package's own model files (before, it
  removed every file in the cache folder, including a folder passed as
  `cacheDirectory`). The animal_detection files it uses are left alone too;
  `remove(file)` deletes one.
* Requires animal_detection 5.0.1, which makes the same changes. The
  animal_detection files are cached in `animal_detection/models-v1`, the
  folder animal_detection uses, so the two packages still share them.
* The README documents every model loading option: the `download_models`
  flags and how `--auto` decides, every `CatModels.download()` option, the cache
  folder on each platform, every error reason with what to do, and the
  platform notes.
