# Slang test coverage tracker

Run: [48712628367](https://github.com/shader-slang/slang/actions/runs/48712628367) · 2026-12-11T04:21:35Z · success
Tested merge commit: `4c3000c47108bcea6aa0a1bbb2e55118c70d845a`. PR head: `4c3000c47108bcea6aa0a1bbb2e55118c70d845a`.

**5,570 active test files**, **10,360 active directives**, **22,644 distinct expanded cases observed** across 16 standard CI test jobs.
Another 343 files have only disabled directives or TEST_IGNORE_FILE; 613 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,795 / 22,644 | 69.75% |
| windows | 19,745 / 22,644 | 87.2% |
| macos | 11,776 / 22,644 | 52.0% |
| ALL | 21,718 / 22,644 | 95.91% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,619 | 7,195 (94.43%) | 7,288 (95.66%) | 7,161 (93.99%) | 7,316 (96.02%) |
| cpu | 1,751 | 1,639 (93.6%) | 1,639 (93.6%) | 1,639 (93.6%) | 1,639 (93.6%) |
| cuda | 2,055 | 1,977 (96.2%) | 1,788 (87.01%) | 0 (0.0%) | 1,978 (96.25%) |
| dx11 | 1,381 | 0 (0.0%) | 1,339 (96.96%) | 0 (0.0%) | 1,339 (96.96%) |
| dx12 | 1,673 | 0 (0.0%) | 1,580 (94.44%) | 0 (0.0%) | 1,580 (94.44%) |
| glsl | 1,556 | 1,554 (99.87%) | 1,553 (99.81%) | 0 (0.0%) | 1,554 (99.87%) |
| llvm | 1,494 | 1,409 (94.31%) | 1,409 (94.31%) | 1,409 (94.31%) | 1,409 (94.31%) |
| metal | 1,624 | 0 (0.0%) | 0 (0.0%) | 1,563 (96.24%) | 1,563 (96.24%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,115 | 2,021 (95.56%) | 1,837 (86.86%) | 0 (0.0%) | 2,024 (95.7%) |
| wgpu | 1,363 | 0 (0.0%) | 1,312 (96.26%) | 0 (0.0%) | 1,312 (96.26%) |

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
