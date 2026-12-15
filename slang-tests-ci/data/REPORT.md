# Slang test coverage tracker

Run: [49471113186](https://github.com/shader-slang/slang/actions/runs/49471113186) · 2026-12-15T05:27:19Z · success
Tested merge commit: `12cd7048ac1be2359cafe23244252a42dca438ca`. PR head: `12cd7048ac1be2359cafe23244252a42dca438ca`.

**5,630 active test files**, **10,576 active directives**, **22,898 distinct expanded cases observed** across 16 standard CI test jobs.
Another 342 files have only disabled directives or TEST_IGNORE_FILE; 622 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,997 / 22,898 | 69.86% |
| windows | 19,984 / 22,898 | 87.27% |
| macos | 11,666 / 22,898 | 50.95% |
| ALL | 21,989 / 22,898 | 96.03% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,703 | 7,297 (94.73%) | 7,390 (95.94%) | 6,988 (90.72%) | 7,418 (96.3%) |
| cpu | 1,773 | 1,661 (93.68%) | 1,661 (93.68%) | 1,661 (93.68%) | 1,661 (93.68%) |
| cuda | 2,063 | 1,985 (96.22%) | 1,796 (87.06%) | 0 (0.0%) | 1,986 (96.27%) |
| dx11 | 1,388 | 0 (0.0%) | 1,346 (96.97%) | 0 (0.0%) | 1,346 (96.97%) |
| dx12 | 1,681 | 0 (0.0%) | 1,587 (94.41%) | 0 (0.0%) | 1,587 (94.41%) |
| glsl | 1,604 | 1,602 (99.88%) | 1,601 (99.81%) | 0 (0.0%) | 1,602 (99.88%) |
| llvm | 1,503 | 1,418 (94.34%) | 1,418 (94.34%) | 1,418 (94.34%) | 1,418 (94.34%) |
| metal | 1,656 | 0 (0.0%) | 0 (0.0%) | 1,595 (96.32%) | 1,595 (96.32%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,128 | 2,034 (95.58%) | 1,850 (86.94%) | 0 (0.0%) | 2,037 (95.72%) |
| wgpu | 1,386 | 0 (0.0%) | 1,335 (96.32%) | 0 (0.0%) | 1,335 (96.32%) |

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
