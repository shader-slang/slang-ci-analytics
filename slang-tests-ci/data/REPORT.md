# Slang test coverage tracker

Run: [49059968644](https://github.com/shader-slang/slang/actions/runs/49059968644) · 2026-12-13T03:08:23Z · success
Tested merge commit: `2301a1822a88ec17a617fc1eefb7db68e8dae73b`. PR head: `2301a1822a88ec17a617fc1eefb7db68e8dae73b`.

**5,598 active test files**, **10,444 active directives**, **22,733 distinct expanded cases observed** across 16 standard CI test jobs.
Another 342 files have only disabled directives or TEST_IGNORE_FILE; 577 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,885 / 22,733 | 69.88% |
| windows | 19,849 / 22,733 | 87.31% |
| macos | 11,844 / 22,733 | 52.1% |
| ALL | 21,824 / 22,733 | 96.0% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,653 | 7,247 (94.69%) | 7,340 (95.91%) | 7,213 (94.25%) | 7,368 (96.28%) |
| cpu | 1,761 | 1,649 (93.64%) | 1,649 (93.64%) | 1,649 (93.64%) | 1,649 (93.64%) |
| cuda | 2,059 | 1,981 (96.21%) | 1,792 (87.03%) | 0 (0.0%) | 1,982 (96.26%) |
| dx11 | 1,384 | 0 (0.0%) | 1,342 (96.97%) | 0 (0.0%) | 1,342 (96.97%) |
| dx12 | 1,677 | 0 (0.0%) | 1,583 (94.39%) | 0 (0.0%) | 1,583 (94.39%) |
| glsl | 1,571 | 1,569 (99.87%) | 1,568 (99.81%) | 0 (0.0%) | 1,569 (99.87%) |
| llvm | 1,498 | 1,413 (94.33%) | 1,413 (94.33%) | 1,413 (94.33%) | 1,413 (94.33%) |
| metal | 1,626 | 0 (0.0%) | 0 (0.0%) | 1,565 (96.25%) | 1,565 (96.25%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,120 | 2,026 (95.57%) | 1,842 (86.89%) | 0 (0.0%) | 2,029 (95.71%) |
| wgpu | 1,371 | 0 (0.0%) | 1,320 (96.28%) | 0 (0.0%) | 1,320 (96.28%) |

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
