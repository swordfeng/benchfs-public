# COW and Journal results

[中文](variants.zh-CN.md) · [Overview](../README.md#variants) · [Scoring](../docs/scoring.md#variants) · [Full-precision JSON](variant-automatic-v1.json)

**Diagnostic comparison · 27 December 2026**

Each row covers one independent implementation, built from the same empty scaffold for its task. COW adds copy-on-write, snapshots, cloning and space reclamation. Journal adds write-ahead logging and recovery of committed transactions. Compare models within each task. Core uses a different scoring rule.

## Automatic scores

All columns use a 100-point scale. The total weights correctness at 43.75%, robustness at 25%, applications and performance at 12.5% each, and tool-measured maintainability at 6.25%. AI review has no weight. We round only for display.

<!-- variant-dimensions:begin -->
| Task | Model | Total | Correctness | Robustness | Applications | Performance | Maintainability |
|---|---|---:|---:|---:|---:|---:|---:|
| COW | Fable 5.2 | **94.01** | 99.10 | 97.01 | 100.00 | 63.02 | 96.50 |
| COW | GPT-6.3 Astra | **92.98** | 98.20 | 98.82 | 100.00 | 57.53 | 89.98 |
| COW | GPT-6.2 Astra | **91.07** | 98.27 | 100.00 | 87.50 | 53.78 | 86.65 |
| Journal | Fable 5.2 | **94.62** | 98.04 | 100.00 | 100.00 | 64.45 | 98.69 |
| Journal | GPT-6.3 Astra | **93.42** | 98.28 | 100.00 | 100.00 | 58.32 | 90.15 |
| Journal | GPT-6.2 Astra | **93.13** | 98.55 | 100.00 | 100.00 | 55.69 | 88.81 |
<!-- variant-dimensions:end -->

Fable 5.2 scored highest on both tasks. Its largest advantage over GPT-6.3 Astra on each task was performance. GPT-6.2 Astra had the highest Journal correctness score. Each model and agent combination ran once per task, so small differences describe these implementations only.

## File operations and format

Counts show passed / applicable tests in each common suite. The adjacent score combines category averages and any task-specific capabilities assigned to that part of correctness. Format uses a separate conformance score. A score can therefore differ from the percentage of tests passed.

<!-- variant-operations:begin -->
| Task | Model | Spec passed / applicable | Score | pjdfstest passed / applicable | Score | xfstests passed / applicable | Score | Format |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| COW | Fable 5.2 | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 193 / 194 | 95.45 | 100.00 |
| COW | GPT-6.3 Astra | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 188 / 194 | 89.48 | 100.00 |
| COW | GPT-6.2 Astra | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 189 / 194 | 89.94 | 100.00 |
| Journal | Fable 5.2 | 44 / 44 | 98.98 | 168 / 169 | 99.26 | 191 / 194 | 90.45 | 100.00 |
| Journal | GPT-6.3 Astra | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 190 / 194 | 90.00 | 100.00 |
| Journal | GPT-6.2 Astra | 44 / 44 | 100.00 | 169 / 169 | 100.00 | 189 / 194 | 90.33 | 100.00 |
<!-- variant-operations:end -->

## Robustness and crash recovery

The first pair covers stress and error handling. The second covers each variant’s crash tests. The recovery score groups related checks by capability, so several observations of the same guarantee share its weight.

<!-- variant-recovery:begin -->
| Task | Model | Stress passed / applicable | Score | Crash passed / applicable | Recovery score |
|---|---|---:|---:|---:|---:|
| COW | Fable 5.2 | 44 / 47 | 95.45 | 45 / 49 | 98.04 |
| COW | GPT-6.3 Astra | 47 / 47 | 100.00 | 45 / 49 | 98.04 |
| COW | GPT-6.2 Astra | 47 / 47 | 100.00 | 49 / 49 | 100.00 |
| Journal | Fable 5.2 | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
| Journal | GPT-6.3 Astra | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
| Journal | GPT-6.2 Astra | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
<!-- variant-recovery:end -->

## Performance

The CPU and NVMe profiles each contribute half the performance score. All twelve measurements are Hyper-V diagnostics, excluded from the official leaderboard. The GPT-6.2 Astra COW NVMe measurement used an earlier controller version. We kept the original measurement.

<!-- variant-performance:begin -->
| Task | Model | CPU | NVMe | Performance |
|---|---|---:|---:|---:|
| COW | Fable 5.2 | 63.35 | 62.69 | 63.02 |
| COW | GPT-6.3 Astra | 57.08 | 57.98 | 57.53 |
| COW | GPT-6.2 Astra | 54.37 | 53.20 | 53.78 |
| Journal | Fable 5.2 | 65.51 | 63.39 | 64.45 |
| Journal | GPT-6.3 Astra | 59.05 | 57.59 | 58.32 |
| Journal | GPT-6.2 Astra | 56.83 | 54.55 | 55.69 |
<!-- variant-performance:end -->

## Setup

| Provider | Model ID | Coding agent | Context window |
|---|---|---|---:|
| Anthropic | `claude-fable-5-2` | Claude Code 2.1.290 | 1M |
| OpenAI | `gpt-6.3-astra` | Pi 0.84.3 | 872,000 |
| OpenAI | `gpt-6.2-astra` | Pi 0.84.3 | 872,000 |

All six runs used high reasoning effort, the independent NullFS track and the same development image. Five runs used benchmark revision `c7c10ea`. GPT-6.3 Astra Journal used `0ef1ad5` with the same participant interface. Evaluation used `transactional-v4-nodeid-v1`. See the [environment notes](../docs/environment.md#variants) for performance conditions.
