# COW 与 Journal 评测结果

[English](variants.md) · [返回首页](../README.zh-CN.md#variants) · [评分方法](../docs/scoring.zh-CN.md#variants) · [完整精度 JSON](variant-automatic-v1.json)

**诊断性比较 · 2026 年 12 月 29 日**

每行代表从统一空框架独立开发的一份实现。COW 要求支持写时复制、快照、文件克隆和空间回收。Journal 要求使用预写日志，在崩溃后恢复已提交的事务。请在同一任务内比较，Core 另有评分规则。

## 自动评分

各列均为百分制。总分中，正确性占 43.75%，稳健性占 25%，真实应用和性能各占 12.5%，工具测量的可维护性占 6.25%。AI 评审不计分。仅在显示时舍入。

<!-- variant-dimensions:begin -->
![COW 与 Journal 各实现的总分和五项加权得分](../assets/variant-results.zh-CN.7aeafe6faddc59d7.svg)

| 变体 | 模型 · 编程工具 | 总分 | 正确性 | 稳健性 | 真实应用 | 性能 | 可维护性 |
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

Fable 5.2 搭配 Claude Code 在两项任务中总分最高。对 GPT-6.3 Astra，Codex CLI 版的 COW 比 Pi 版高 0.25 分，Journal 高 0.16 分，分差按舍入前的原值计算。两份 Codex CLI 实现的性能分都更高，可维护性分都更低。每个组合在每项任务上只运行一次，分差仅反映本批实现的表现。

## 文件操作与磁盘格式

每组的计数表示通用测试中通过的项数与适用项数。旁边的得分按类别汇总，并纳入分配给该项的变体专项能力。磁盘格式单独计算一致性分。因此，得分可能与通过率不同。

<!-- variant-operations:begin -->
| 变体 | 模型 · 编程工具 | 语义测试通过 / 适用 | 得分 | pjdfstest 通过 / 适用 | 得分 | xfstests 通过 / 适用 | 得分 | 格式分 |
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

## 稳健性与崩溃恢复

前两列数据对应压力测试和异常处理，后两列对应各变体的崩溃测试。恢复分按能力分组，同一项保证的多次观察共享权重。

<!-- variant-recovery:begin -->
| 变体 | 模型 · 编程工具 | 压力测试通过 / 适用 | 得分 | 崩溃测试通过 / 适用 | 恢复分 |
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

## 性能

CPU 和 NVMe 各占性能分的一半。16 组测量均在 Hyper-V 上完成，仅用于诊断比较，不计入正式榜单。GPT-6.2 Astra 的 COW NVMe 测量使用了较早版本的控制器，沿用其原始结果。

<!-- variant-performance:begin -->
| 变体 | 模型 · 编程工具 | CPU | NVMe | 性能分 |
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

## 实验设置

| 提供方 | 模型 ID | 编程工具 | 上下文窗口 |
|---|---|---|---:|
| Anthropic | `claude-fable-5-2` | Claude Code 2.1.290 | 1M |
| OpenAI | `gpt-6.3-astra` | Codex CLI 0.163.0 | 872,000 |
| OpenAI | `gpt-6.3-astra` | Pi 0.84.3 | 872,000 |
| OpenAI | `gpt-6.2-astra` | Pi 0.84.3 | 872,000 |

八次开发均使用高推理强度、相同的开发镜像和 NullFS 空框架。两次 Codex CLI 开发使用基准版本 `46030e4`，GPT-6.3 Astra 搭配 Pi 开发 Journal 时使用 `0ef1ad5`，其余五次使用 `c7c10ea`。三个版本提供给参赛实现的接口相同。评测统一使用 `transactional-v4-nodeid-v1`。性能测量条件见[实验环境](../docs/environment.zh-CN.md#variants)。
