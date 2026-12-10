# model-loading-kit

A snapshot of the shared model-loading core ("core v3") that the 7 Flutter detection packages use
(face_detection_tflite, pose_detection, hand_detection, object_detection, animal_detection, cat_detection,
dog_detection), with its generator, spec and per-package inputs. It is published so the core can move into
[flutter_litert](https://pub.dev/packages/flutter_litert) as one shared library.

Snapshot of 2026-12-09. The core is frozen for the current package releases: every package carries a verbatim copy
of `core/lib/src/model_loading/core/*.dart`, and `core/CORE-READY` lists their sha256.

## Layout
| Path | What |
|---|---|
| `SPEC-V3.md` | The behaviour: 4 modes (bundled auto default, bundled chosen, runtime download, mixed) + custom, hosts, retries, cache, progress, errors, CLI. |
| `core/lib/src/model_loading/core/` | The package-agnostic core (12 Dart files). |
| `core/gen_wrapper.py`, `core/templates/` | Generator: emits each package's `<P>Models`, `<P>ModelException`, manifest, `bin/download_models.dart` and unit tests. |
| `core/INTEGRATE.md` | How a package wires the core in. In it, `<mlload>` is this repo's root and `<core>` is `core/`. |
| `core/ci/mlload-v3-targeted.yml` | The CI shape used to test the model-loading paths on all 6 platforms. |
| `core/descriptions/`, `releases/`, `hosts/`, `usage/` | Per-package generator inputs: file descriptions, release assets (sha256, size), host lists, usage maps for `--auto`. These reflect work in progress on 2026-12-09 and may differ from what each package finally ships. |

References in `INTEGRATE.md` to `work/`, `core-v2/` or `hfup/` point to the original workspace and are not
included.

## Reference integration
animal_detection branch
[`feat/model-loading-v3`](https://github.com/hugocornellier/animal_detection/tree/feat/model-loading-v3) shows a
package fully wired to the core (generated wrapper, CLI, tests, CI).

## Licence
Apache License 2.0, see `LICENSE`.
