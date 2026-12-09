# Slang test coverage tracker

Run: [48219700084](https://github.com/shader-slang/slang/actions/runs/48219700084) · 2026-12-09T03:17:08Z · success
Tested merge commit: `6c833cb52d6e832ee77d4de8a2d886712ba0216c`. PR head: `6c833cb52d6e832ee77d4de8a2d886712ba0216c`.

**5,505 active test files**, **10,386 active directives**, **22,495 distinct expanded cases observed** across 16 standard CI test jobs.
Another 293 files have only disabled directives or TEST_IGNORE_FILE; 492 disabled directives in the inventory.

## Test execution by operating system

| OS | Executed cases / reported cases | Case coverage |
|---|---:|---:|
| linux | 15,682 / 22,495 | 69.71% |
| windows | 19,606 / 22,495 | 87.16% |
| macos | 11,778 / 22,495 | 52.36% |
| ALL | 21,686 / 22,495 | 96.4% |

## Render API execution coverage

Cell = distinct executed cases / cases with that render API or path observed anywhere in this run (percentage).

| Render API / path | Observed cases | Linux | Windows | macOS | Any OS |
|---|---:|---:|---:|---:|---:|
| No render API | 7,619 | 7,138 (93.69%) | 7,223 (94.8%) | 7,193 (94.41%) | 7,365 (96.67%) |
| cpu | 1,724 | 1,623 (94.14%) | 1,623 (94.14%) | 1,623 (94.14%) | 1,623 (94.14%) |
| cuda | 2,037 | 1,969 (96.66%) | 1,780 (87.38%) | 0 (0.0%) | 1,970 (96.71%) |
| dx11 | 1,370 | 0 (0.0%) | 1,333 (97.3%) | 0 (0.0%) | 1,333 (97.3%) |
| dx12 | 1,652 | 0 (0.0%) | 1,573 (95.22%) | 0 (0.0%) | 1,573 (95.22%) |
| glsl | 1,543 | 1,541 (99.87%) | 1,540 (99.81%) | 0 (0.0%) | 1,541 (99.87%) |
| llvm | 1,486 | 1,402 (94.35%) | 1,402 (94.35%) | 1,402 (94.35%) | 1,402 (94.35%) |
| metal | 1,617 | 0 (0.0%) | 0 (0.0%) | 1,556 (96.23%) | 1,556 (96.23%) |
| mtl | 9 | 0 (0.0%) | 0 (0.0%) | 4 (44.44%) | 4 (44.44%) |
| vk | 2,085 | 2,009 (96.35%) | 1,825 (87.53%) | 0 (0.0%) | 2,012 (96.5%) |
| wgpu | 1,353 | 0 (0.0%) | 1,307 (96.6%) | 0 (0.0%) | 1,307 (96.6%) |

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
