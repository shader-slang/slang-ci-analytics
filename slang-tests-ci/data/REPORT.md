# Slang test coverage tracker

Run: [49968113225](https://github.com/shader-slang/slang/actions/runs/49968113225) · 2026-12-17T03:30:01Z · success
Tested merge commit: `2c675bef85a5533b38f1ebd18e8efd31ec20dac7`. PR head: `2c675bef85a5533b38f1ebd18e8efd31ec20dac7`.

**5,671 active test files**, **10,647 active directives**, **22,987 distinct expanded cases observed** across 16 standard CI test jobs.
Another 343 files have only disabled directives or TEST_IGNORE_FILE; 622 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 16,076 / 22,987 | 69.94% |
| windows | 20,071 / 22,987 | 87.31% |
| macos | 11,739 / 22,987 | 51.07% |
| ALL | 22,078 / 22,987 | 96.05% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,752 | 7,346 (94.76%) | 7,439 (95.96%) | 7,037 (90.78%) | 7,467 (96.32%) |
| cpu | 1,793 | 1,681 (93.75%) | 1,681 (93.75%) | 1,681 (93.75%) | 1,681 (93.75%) |
| cuda | 2,065 | 1,987 (96.22%) | 1,798 (87.07%) | 0 (0.0%) | 1,988 (96.27%) |
| dx11 | 1,390 | 0 (0.0%) | 1,348 (96.98%) | 0 (0.0%) | 1,348 (96.98%) |
| dx12 | 1,683 | 0 (0.0%) | 1,589 (94.41%) | 0 (0.0%) | 1,589 (94.41%) |
| glsl | 1,607 | 1,605 (99.88%) | 1,604 (99.81%) | 0 (0.0%) | 1,605 (99.88%) |
| llvm | 1,505 | 1,420 (94.35%) | 1,420 (94.35%) | 1,420 (94.35%) | 1,420 (94.35%) |
| metal | 1,658 | 0 (0.0%) | 0 (0.0%) | 1,597 (96.32%) | 1,597 (96.32%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,131 | 2,037 (95.59%) | 1,853 (86.95%) | 0 (0.0%) | 2,040 (95.73%) |
| wgpu | 1,390 | 0 (0.0%) | 1,339 (96.33%) | 0 (0.0%) | 1,339 (96.33%) |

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
