# [Report title]

## 摘要

State the platform, models, repeated runs, total calls, Token, actual cost, valid outputs, failed runs, human-review method, and the two or three most decision-relevant findings.

End the summary with an initial scenario-based recommendation.

## 测试方法

### 测试对象

List models and run counts.

### 任务与控制变量

Include the exact prompt, mode, Plan to Act procedure, supplementary answers, independent projects, stopping condition, and known deviations.

### 证据口径

State the evidence hierarchy and treatment of missing files, accidental continuation, cancellations, and later-obtained human samples.

### 人工评分

Describe reviewer qualifications, scale, dimensions, blind status, and valid-sample rule.

### GPT 独立证据评估

Describe the six equal-weight dimensions and explain why this score is not interchangeable with human review.

### 成本与计时口径

Distinguish tested discount rates from provider prices. State timing start points and contaminated or non-comparable timings.

## 每次运行的成本

| Run | Model | Calls | Token | Cost | Output status |
|---:|---|---:|---:|---:|---|

## 按模型汇总

| Model | Calls | Token | Total cost | Cost per call | Cost per 100k Token |
|---|---:|---:|---:|---:|---:|

## 执行时间与报错

Provide a per-run table containing elapsed time, completion status, and blocking errors.

### 非阻断错误汇总

| Model | Confirmed root-error lower bound | Evidence | Recovery | Attribution |
|---|---:|---|---|---|

Explain deduplication, aggregate warnings, and uncertainty in exact counts.

## 真人编辑评分

Provide per-run scores, effective averages, high and low scores, and ranges.

## 编辑意见整理

Summarize each model's repeated strengths, weaknesses, and variance without diluting the editor's meaning.

## GPT 独立证据评分

| Dimension | Model A | Model B | Model C |
|---|---:|---:|---:|
| Instruction adherence | | | |
| Content correctness | | | |
| Structure and coherence | | | |
| Deliverable usability | | | |
| Autonomous execution | | | |
| Workflow stability | | | |
| Equal-weight mean | | | |

Explain the evidence for each model and every stability penalty.

### 两套评价放在一起看

Compare human averages and GPT scores without combining them.

## 质量与成本

| Model | Valid outputs | Human average | Total cost | Cost per valid output | Human-score total per yuan |
|---|---:|---:|---:|---:|---:|

Explain the limitations of any efficiency ratio.

## 模型适用场景

Give a short production recommendation for each model.

## 推荐工作流

Recommend model allocation for low-cost drafting, high-value chapters, human editing, monitoring, and retesting.

## 局限

Cover sample size, review subjectivity, non-blind GPT scoring, timing differences, incomplete event streams, error attribution, outline effects, and non-official pricing.

## 最终结论

Answer which model to use by scenario, what evidence is strongest, and what remains uncertain.
