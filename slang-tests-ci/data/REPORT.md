# Slang test coverage tracker

Run: [53102129115](https://github.com/shader-slang/slang/actions/runs/53102129115) · 2027-01-01T06:42:10Z · success
Tested merge commit: `8fd8977fa418722d492879021fa120bc8205c3fc`. PR head: `8fd8977fa418722d492879021fa120bc8205c3fc`.

**5,728 active test files**, **10,736 active directives**, **23,116 distinct expanded cases observed** across 16 standard CI test jobs.
Another 343 files have only disabled directives or TEST_IGNORE_FILE; 622 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 16,191 / 23,116 | 70.04% |
| windows | 20,193 / 23,116 | 87.36% |
| macos | 11,846 / 23,116 | 51.25% |
| ALL | 22,202 / 23,116 | 96.05% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,810 | 7,403 (94.79%) | 7,496 (95.98%) | 7,095 (90.85%) | 7,525 (96.35%) |
| cpu | 1,819 | 1,706 (93.79%) | 1,706 (93.79%) | 1,706 (93.79%) | 1,706 (93.79%) |
| cuda | 2,068 | 1,990 (96.23%) | 1,801 (87.09%) | 0 (0.0%) | 1,991 (96.28%) |
| dx11 | 1,393 | 0 (0.0%) | 1,350 (96.91%) | 0 (0.0%) | 1,350 (96.91%) |
| dx12 | 1,686 | 0 (0.0%) | 1,592 (94.42%) | 0 (0.0%) | 1,592 (94.42%) |
| glsl | 1,610 | 1,608 (99.88%) | 1,607 (99.81%) | 0 (0.0%) | 1,608 (99.88%) |
| llvm | 1,529 | 1,443 (94.38%) | 1,443 (94.38%) | 1,443 (94.38%) | 1,443 (94.38%) |
| metal | 1,660 | 0 (0.0%) | 0 (0.0%) | 1,598 (96.27%) | 1,598 (96.27%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,135 | 2,041 (95.6%) | 1,857 (86.98%) | 0 (0.0%) | 2,044 (95.74%) |
| wgpu | 1,393 | 0 (0.0%) | 1,341 (96.27%) | 0 (0.0%) | 1,341 (96.27%) |

## Counting rules and limits

- Case coverage uses the union of case names actually reported (executed or ignored) across these CI jobs. It is an observed universe, not proof that CI discovered every possible case. Disabled cases can appear as ignored; wholly excluded variants cannot be recovered from logs.
- Executed includes passed, FAILED and failed(expected). Ignored is not executed. This measures execution coverage, not pass rate or code coverage. Retries, GPU tiers, architectures and debug/release are deduplicated by runner case name for coverage; jobs.csv preserves job dimensions.
- The backend column preserves runner render-API / execution-path labels, including vk versus glsl and cpu versus llvm. Unlabelled cases are No render API. Many still generate compiler output such as SPIR-V, HLSL or C++; the result lines do not identify those compiler targets. Multi-API labels remain combined.
- Scope: standard ci.yml slang-test jobs (the test-<tier> jobs, not RHI), including their backend smoke probes and T4 follow-up passes. Unit tests outside tests/, RHI, examples, slangc-test and separate nightly/sanitizer workflows are excluded. A file with an enabled directive may still be filtered by its category or platform.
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
