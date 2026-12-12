# Slang test coverage tracker

Run: [48916583317](https://github.com/shader-slang/slang/actions/runs/48916583317) · 2026-12-12T02:01:38Z · success
Tested merge commit: `3245a58e9be5767515636f3405b1626a0ac32846`. PR head: `3245a58e9be5767515636f3405b1626a0ac32846`.

**5,589 active test files**, **10,407 active directives**, **22,701 distinct expanded cases observed** across 16 standard CI test jobs.
Another 342 files have only disabled directives or TEST_IGNORE_FILE; 593 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,849 / 22,701 | 69.82% |
| windows | 19,813 / 22,701 | 87.28% |
| macos | 11,821 / 22,701 | 52.07% |
| ALL | 21,788 / 22,701 | 95.98% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,639 | 7,228 (94.62%) | 7,321 (95.84%) | 7,194 (94.17%) | 7,349 (96.2%) |
| cpu | 1,757 | 1,645 (93.63%) | 1,645 (93.63%) | 1,645 (93.63%) | 1,645 (93.63%) |
| cuda | 2,058 | 1,980 (96.21%) | 1,791 (87.03%) | 0 (0.0%) | 1,981 (96.26%) |
| dx11 | 1,384 | 0 (0.0%) | 1,342 (96.97%) | 0 (0.0%) | 1,342 (96.97%) |
| dx12 | 1,676 | 0 (0.0%) | 1,583 (94.45%) | 0 (0.0%) | 1,583 (94.45%) |
| glsl | 1,560 | 1,558 (99.87%) | 1,557 (99.81%) | 0 (0.0%) | 1,558 (99.87%) |
| llvm | 1,498 | 1,413 (94.33%) | 1,413 (94.33%) | 1,413 (94.33%) | 1,413 (94.33%) |
| metal | 1,626 | 0 (0.0%) | 0 (0.0%) | 1,565 (96.25%) | 1,565 (96.25%) |
| mtl | 13 | 0 (0.0%) | 0 (0.0%) | 4 (30.77%) | 4 (30.77%) |
| vk | 2,119 | 2,025 (95.56%) | 1,841 (86.88%) | 0 (0.0%) | 2,028 (95.71%) |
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
