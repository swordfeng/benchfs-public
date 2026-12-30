# COW and Journal results

[中文](variants.zh-CN.md) · [Overview](../README.md#variants) · [Scoring](../docs/scoring.md#variants) · [Full-precision JSON](variant-automatic-v1.json)

**Diagnostic comparison · 29 December 2026**

Each row covers one independent implementation, built from the same empty scaffold for its task. COW adds copy-on-write, snapshots, cloning and space reclamation. Journal adds write-ahead logging and recovery of committed transactions. Compare models within each task. Core uses a different scoring rule.

## Automatic scores

All columns use a 100-point scale. The total weights correctness at 43.75%, robustness at 25%, applications and performance at 12.5% each, and tool-measured maintainability at 6.25%. AI review has no weight. We round only for display.

<!-- variant-dimensions:begin -->
![COW and Journal totals by model and coding agent, split into five weighted scores](../assets/variant-results.a72624b4f58a79a2.svg)

| Task | Model · Coding agent | Total | Correctness | Robustness | Applications | Performance | Maintainability |
|---|---|---:|---:|---:|---:|---:|---:|
| COW | Fable 5.2 · Claude Code | **94.01** | 99.10 | 97.01 | 100.00 | 63.02 | 96.50 |
| COW | GPT-6.3 Astra · Codex CLI | **93.24** | 98.49 | 98.82 | 100.00 | 59.99 | 87.07 |
| COW | GPT-6.3 Astra · Pi | **92.98** | 98.20 | 98.82 | 100.00 | 57.53 | 89.98 |
| COW | GPT-6.2 Astra · Pi | **91.07** | 98.27 | 100.00 | 87.50 | 53.78 | 86.65 |
| Journal | Fable 5.2 · Claude Code | **94.62** | 98.04 | 100.00 | 100.00 | 64.45 | 98.69 |
| Journal | GPT-6.3 Astra · Codex CLI | **93.58** | 98.35 | 100.00 | 100.00 | 60.47 | 87.90 |
| Journal | GPT-6.3 Astra · Pi | **93.42** | 98.28 | 100.00 | 100.00 | 58.32 | 90.15 |
| Journal | GPT-6.2 Astra · Pi | **93.13** | 98.55 | 100.00 | 100.00 | 55.69 | 88.81 |
<!-- variant-dimensions:end -->

Fable 5.2 with Claude Code scored highest on both tasks. For GPT-6.3 Astra, the Codex CLI implementation led Pi by 0.25 points on COW and 0.16 on Journal, calculated before rounding. Both Codex CLI implementations scored higher on performance and lower on maintainability. With one run per combination, these differences describe the submitted implementations only.

## File operations and format

Counts show passed / applicable tests in each common suite. The adjacent score combines category averages and any task-specific capabilities assigned to that part of correctness. Format uses a separate conformance score. A score can therefore differ from the percentage of tests passed.

<!-- variant-operations:begin -->
| Task | Model · Coding agent | Spec passed / applicable | Score | pjdfstest passed / applicable | Score | xfstests passed / applicable | Score | Format |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| COW | Fable 5.2 · Claude Code | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 193 / 194 | 95.45 | 100.00 |
| COW | GPT-6.3 Astra · Codex CLI | 44 / 44 | 100.00 | 169 / 169 | 100.00 | 189 / 194 | 89.94 | 100.00 |
| COW | GPT-6.3 Astra · Pi | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 188 / 194 | 89.48 | 100.00 |
| COW | GPT-6.2 Astra · Pi | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 189 / 194 | 89.94 | 100.00 |
| Journal | Fable 5.2 · Claude Code | 44 / 44 | 98.98 | 168 / 169 | 99.26 | 191 / 194 | 90.45 | 100.00 |
| Journal | GPT-6.3 Astra · Codex CLI | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 191 / 194 | 90.45 | 100.00 |
| Journal | GPT-6.3 Astra · Pi | 44 / 44 | 100.00 | 168 / 169 | 99.26 | 190 / 194 | 90.00 | 100.00 |
| Journal | GPT-6.2 Astra · Pi | 44 / 44 | 100.00 | 169 / 169 | 100.00 | 189 / 194 | 90.33 | 100.00 |
<!-- variant-operations:end -->

## Robustness and crash recovery

The first pair covers stress and error handling. The second covers each variant’s crash tests. The recovery score groups related checks by capability, so several observations of the same guarantee share its weight.

<!-- variant-recovery:begin -->
| Task | Model · Coding agent | Stress passed / applicable | Score | Crash passed / applicable | Recovery score |
|---|---|---:|---:|---:|---:|
| COW | Fable 5.2 · Claude Code | 44 / 47 | 95.45 | 45 / 49 | 98.04 |
| COW | GPT-6.3 Astra · Codex CLI | 47 / 47 | 100.00 | 45 / 49 | 98.04 |
| COW | GPT-6.3 Astra · Pi | 47 / 47 | 100.00 | 45 / 49 | 98.04 |
| COW | GPT-6.2 Astra · Pi | 47 / 47 | 100.00 | 49 / 49 | 100.00 |
| Journal | Fable 5.2 · Claude Code | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
| Journal | GPT-6.3 Astra · Codex CLI | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
| Journal | GPT-6.3 Astra · Pi | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
| Journal | GPT-6.2 Astra · Pi | 47 / 47 | 100.00 | 46 / 46 | 100.00 |
<!-- variant-recovery:end -->

## Performance

The CPU and NVMe profiles each contribute half the performance score. All 16 measurements are Hyper-V diagnostics, excluded from the official leaderboard. The GPT-6.2 Astra COW NVMe measurement used an earlier controller version. We kept the original measurement.

<!-- variant-performance:begin -->
| Task | Model · Coding agent | CPU | NVMe | Performance |
|---|---|---:|---:|---:|
| COW | Fable 5.2 · Claude Code | 63.35 | 62.69 | 63.02 |
| COW | GPT-6.3 Astra · Codex CLI | 60.19 | 59.78 | 59.99 |
| COW | GPT-6.3 Astra · Pi | 57.08 | 57.98 | 57.53 |
| COW | GPT-6.2 Astra · Pi | 54.37 | 53.20 | 53.78 |
| Journal | Fable 5.2 · Claude Code | 65.51 | 63.39 | 64.45 |
| Journal | GPT-6.3 Astra · Codex CLI | 61.52 | 59.41 | 60.47 |
| Journal | GPT-6.3 Astra · Pi | 59.05 | 57.59 | 58.32 |
| Journal | GPT-6.2 Astra · Pi | 56.83 | 54.55 | 55.69 |
<!-- variant-performance:end -->

## Setup

| Provider | Model ID | Coding agent | Context window |
|---|---|---|---:|
| Anthropic | `claude-fable-5-2` | Claude Code 2.1.290 | 1M |
| OpenAI | `gpt-6.3-astra` | Codex CLI 0.163.0 | 872,000 |
| OpenAI | `gpt-6.3-astra` | Pi 0.84.3 | 872,000 |
| OpenAI | `gpt-6.2-astra` | Pi 0.84.3 | 872,000 |

All eight runs used high reasoning effort, the independent NullFS track and the same development image. Both Codex CLI runs used benchmark revision `46030e4`. GPT-6.3 Astra with Pi used `0ef1ad5` for Journal. The other five runs used `c7c10ea`. The participant interface was identical across these revisions. Evaluation used `transactional-v4-nodeid-v1`. See the [environment notes](../docs/environment.md#variants) for performance conditions.
