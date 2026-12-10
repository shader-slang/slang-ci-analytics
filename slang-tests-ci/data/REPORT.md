# Slang test coverage tracker

Run: [48449478997](https://github.com/shader-slang/slang/actions/runs/48449478997) · 2026-12-10T01:34:11Z · success
Tested merge commit: `e6faf9422481509a7ebd575c430cbadea8e2904c`. PR head: `e6faf9422481509a7ebd575c430cbadea8e2904c`.

**5,526 active test files**, **10,416 active directives**, **22,569 distinct expanded cases observed** across 16 standard CI test jobs.
Another 287 files have only disabled directives or TEST_IGNORE_FILE; 482 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,736 / 22,569 | 69.72% |
| windows | 19,687 / 22,569 | 87.23% |
| macos | 11,815 / 22,569 | 52.35% |
| ALL | 21,766 / 22,569 | 96.44% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,632 | 7,156 (93.76%) | 7,249 (94.98%) | 7,212 (94.5%) | 7,384 (96.75%) |
| cpu | 1,730 | 1,629 (94.16%) | 1,629 (94.16%) | 1,629 (94.16%) | 1,629 (94.16%) |
| cuda | 2,044 | 1,976 (96.67%) | 1,787 (87.43%) | 0 (0.0%) | 1,977 (96.72%) |
| dx11 | 1,376 | 0 (0.0%) | 1,339 (97.31%) | 0 (0.0%) | 1,339 (97.31%) |
| dx12 | 1,659 | 0 (0.0%) | 1,580 (95.24%) | 0 (0.0%) | 1,580 (95.24%) |
| glsl | 1,553 | 1,551 (99.87%) | 1,550 (99.81%) | 0 (0.0%) | 1,551 (99.87%) |
| llvm | 1,492 | 1,408 (94.37%) | 1,408 (94.37%) | 1,408 (94.37%) | 1,408 (94.37%) |
| metal | 1,623 | 0 (0.0%) | 0 (0.0%) | 1,562 (96.24%) | 1,562 (96.24%) |
| mtl | 9 | 0 (0.0%) | 0 (0.0%) | 4 (44.44%) | 4 (44.44%) |
| vk | 2,092 | 2,016 (96.37%) | 1,832 (87.57%) | 0 (0.0%) | 2,019 (96.51%) |
| wgpu | 1,359 | 0 (0.0%) | 1,313 (96.62%) | 0 (0.0%) | 1,313 (96.62%) |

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
