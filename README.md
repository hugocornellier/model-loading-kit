# model-loading-kit

> **Branch `core-v3.2`: READY TO INTEGRATE, not final** (2026-12-11 12:10 CST). Core v3.2 = v3.1 with no dependency
> on `crypto`, `http` or `path_provider`: a built-in SHA-256, `dart:io` HttpClient on native and the browser `fetch`
> on web, the app folder resolved in plain Dart, and a `fetcher` hook in place of `httpClient`. `core/lib/` on this
> branch is v3.2. It passed its first CI run on all 6 platforms on animal_detection 5.0.1 (branch
> `feat/no-model-deps`); the 10x stability runs are going, and small fixes may still land. This note says FINAL,
> and `core/CORE-READY-3.2` appears, when they are green and the docs in `docs-v32/` are done.

A snapshot of the shared model-loading core ("core v3.1") that the 7 Flutter detection packages use
(face_detection_tflite, pose_detection, hand_detection, object_detection, animal_detection, cat_detection,
dog_detection), with its generator, spec and per-package inputs. It is published so the core can move into
[flutter_litert](https://pub.dev/packages/flutter_litert) as one shared library.

Snapshot of 2026-12-11, matching what the packages shipped. Every package carries a verbatim copy of
`core/lib/src/model_loading/core/*.dart`:

| Core | Packages | sha256 list |
|---|---|---|
| v3 | face_detection_tflite 7.0.0, pose_detection 4.0.0, hand_detection 5.0.0, object_detection 2.0.0, animal_detection 5.0.0 | `core/CORE-READY` (the v3 core files are in commit 3b2bba17 of this repo) |
| v3.1 | cat_detection 5.0.0, dog_detection 5.0.0 | `core/CORE-READY-3.1` |

v3.1 is a superset of v3 and is the core in `core/lib/` now. It adds shared folders for files owned by another
package (`ModelFile.bundledDirectory`): cat and dog read animal_detection's files from
`assets/animal_detection/models/`, so an app using several packages bundles them once, and the CLI writes each file
into its owner's folder. For a package whose files are all its own, v3.1 behaves exactly like v3. See
`core/INTEGRATE.md`.

## Layout
| Path | What |
|---|---|
| `SPEC-V3.md` | The behaviour: 4 modes (bundled auto default, bundled chosen, runtime download, mixed) + custom, hosts, retries, cache, progress, errors, CLI. |
| `core/lib/src/model_loading/core/` | The package-agnostic core (12 Dart files). |
| `core/gen_wrapper.py`, `core/templates/` | Generator: emits each package's `<P>Models`, `<P>ModelException`, manifest, `bin/download_models.dart` and unit tests. |
| `core/INTEGRATE.md` | How a package wires the core in. In it, `<mlload>` is this repo's root and `<core>` is `core/`. |
| `core/ci/` | `mlload-v3-targeted.yml`, the CI shape used to test the model-loading paths on all 6 platforms, plus the iOS simulator launch gate and the Windows unzip step it uses. |
| `core/descriptions/`, `releases/`, `hosts/`, `usage/` | Per-package generator inputs: file descriptions, release assets (sha256, size), host lists, usage maps for `--auto`. Each package's own repo is the source of truth for what it ships. |

References in `INTEGRATE.md` to `work/`, `core-v2/`, `core-v3/` or `hfup/` point to the original workspace and are
not included (the v3 core is commit 3b2bba17 here).

## Reference integration
Every package's `main` is fully wired to the core (generated wrapper, CLI, unit and integration tests, CI).
[animal_detection](https://github.com/hugocornellier/animal_detection) is the v3 reference;
[cat_detection](https://github.com/hugocornellier/cat_detection) is the v3.1 reference (it uses animal_detection's
files through the shared folder).

## Licence
Apache License 2.0, see `LICENSE`.
