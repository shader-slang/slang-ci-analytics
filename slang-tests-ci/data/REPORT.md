# Slang test coverage tracker

Run: [47586673350](https://github.com/shader-slang/slang/actions/runs/47586673350) · 2026-12-06T00:14:17Z · success
Tested merge commit: `dd5ca459a7c229bce9d1d1938ef9fafe7e484e25`. PR head: `dd5ca459a7c229bce9d1d1938ef9fafe7e484e25`.

**5,478 active test files**, **10,301 active directives**, **22,439 distinct expanded cases observed** across 16 standard CI test jobs.
Another 147 files have only disabled directives or TEST_IGNORE_FILE; 529 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,594 / 22,439 | 69.5% |
| windows | 19,515 / 22,439 | 86.97% |
| macos | 11,693 / 22,439 | 52.11% |
| ALL | 21,593 / 22,439 | 96.23% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,580 | 7,062 (93.17%) | 7,147 (94.29%) | 7,118 (93.91%) | 7,289 (96.16%) |
| cpu | 1,717 | 1,616 (94.12%) | 1,616 (94.12%) | 1,616 (94.12%) | 1,616 (94.12%) |
| cuda | 2,036 | 1,968 (96.66%) | 1,779 (87.38%) | 0 (0.0%) | 1,969 (96.71%) |
| dx11 | 1,369 | 0 (0.0%) | 1,332 (97.3%) | 0 (0.0%) | 1,332 (97.3%) |
| dx12 | 1,651 | 0 (0.0%) | 1,572 (95.22%) | 0 (0.0%) | 1,572 (95.22%) |
| glsl | 1,542 | 1,540 (99.87%) | 1,539 (99.81%) | 0 (0.0%) | 1,540 (99.87%) |
| llvm | 1,485 | 1,401 (94.34%) | 1,401 (94.34%) | 1,401 (94.34%) | 1,401 (94.34%) |
| metal | 1,615 | 0 (0.0%) | 0 (0.0%) | 1,554 (96.22%) | 1,554 (96.22%) |
| mtl | 9 | 0 (0.0%) | 0 (0.0%) | 4 (44.44%) | 4 (44.44%) |
| vk | 2,083 | 2,007 (96.35%) | 1,823 (87.52%) | 0 (0.0%) | 2,010 (96.5%) |
| wgpu | 1,352 | 0 (0.0%) | 1,306 (96.6%) | 0 (0.0%) | 1,306 (96.6%) |

## Counting rules and limits

- Case coverage uses the union of case names actually reported (executed or ignored) across these CI jobs. It is an observed universe, not proof that CI discovered every possible case. Disabled cases can appear as ignored; wholly excluded variants cannot be recovered from logs.
- Executed includes passed, FAILED and failed(expected). Ignored is not executed. This measures execution coverage, not pass rate or code coverage. Retries, GPU tiers, architectures and debug/release are deduplicated by runner case name for coverage; jobs.csv preserves job dimensions.
- The backend column preserves runner render-API / execution-path labels, including vk versus glsl and cpu versus llvm. Unlabelled cases are No render API. Many still generate compiler output such as SPIR-V, HLSL or C++; the result lines do not identify those compiler targets. Multi-API labels remain combined.
- Scope: standard ci.yml jobs ending in / test-slang, including their backend smoke probes and T4 follow-up passes. Unit tests outside tests/, RHI, examples, slangc-test and separate nightly/sanitizer workflows are excluded. A file with an enabled directive may still be filtered by its category or platform.
- Source inventory uses the checkout commit recorded in every job log. A pull request's tested merge commit can differ from its head commit. The count follows the runner's source extensions and directive rules.

## Files without recorded execution

3 active files have no executed result in the selected run. See uncovered-files.csv for the full list.

- `tests/cooperative-matrix/fp8.slang`
- `tests/hlsl-intrinsic/ray-tracing/rt-cluster-intrinsics-chit.slang`
- `tests/hlsl-intrinsic/shader-execution-reordering/hit-object-array.slang`

## Refresh

```text
python extras/ci/analytics/slang_tests_ci/track.py --source /path/to/slang --out /path/to/output
```

Uses the latest successful upstream ci.yml run. Pin with --run RUN_ID; override --repo, --source or --out. Cached job logs live under output/evidence/RUN_ID. Each run updates history.csv once. Requires git, authenticated gh and Python 3.10+.
