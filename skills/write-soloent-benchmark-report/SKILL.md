---
name: write-soloent-benchmark-report
description: Turn SoloEnt (灵蟹创作) model-test evidence into a publishable Chinese benchmark report covering Plan-to-Act execution, output quality, blind human review, GPT evidence scoring, calls, Token, real cost, timing, blocking and non-blocking errors, stability, and scenario recommendations. Use when consolidating multiple SoloEnt model runs, updating an existing comparison report, or writing a final external report from recordings, generated files, spreadsheets, and editor feedback.
---

# Write SoloEnt Benchmark Report

Produce an evidence-backed external report from SoloEnt test artifacts. Keep content quality, workflow reliability, and cost separate until the final interpretation.

## Collect the evidence

Request or locate as many of these inputs as exist:

- tested models, run order, prompt, mode, settings, stopping condition;
- Record & Replay event files or prior per-round reports;
- actual generated project files;
- call, Token, price, discount, and cost spreadsheets;
- human scores and comments, including whether judging was blind;
- operator notes about cancellations, accidental clicks, continuation, or recording splits.

Do not block on a missing input. State what is unavailable and narrow the claims accordingly.

Use this evidence priority:

1. actual files on disk;
2. SoloEnt event records for model, mode, timestamps, errors, cancellations, and approvals;
3. tool-call records;
4. model completion claims;
5. later recollection or inference.

If a human later scores an output that was not visibly completed inside the recording window, preserve the content score but mark the recorded workflow completion and time as unverified. Never invent a completion timestamp.

## Normalize the test

Document the common prompt, Plan to Act flow, supplementary answers, independent project folders, permissions, stopping condition, and number of runs. Record every deviation.

Exclude cancelled or superseded rounds from formal totals while retaining them as audit history. Do not attribute an operator's accidental continuation, recording split, or manual stop to the model.

## Calculate operational metrics

For each run and model, calculate when data permits:

- calls, Token, total cost, cost per call, and cost per 100,000 Token;
- valid outputs and cost per valid output;
- elapsed time and whether the timing starts at initial submission or Act;
- completion status, blocking errors, and recoverable errors;
- human-score total per yuan as an optional rough efficiency indicator.

Keep actual SoloEnt discounted cost distinct from official provider list price. State the tested input and output rates and discount when known.

Recalculate totals from source rows. Verify that model totals, run totals, valid-output counts, and grand totals reconcile.

## Audit errors

Separate errors into:

- blocking: prevents the shared stopping condition;
- non-blocking: fails but recovers through retry, fallback, self-correction, or minor intervention;
- aggregate warning: summarizes earlier failures and is not a new root error;
- operator or recording event: not a model error.

Attribute cautiously among model or agent execution, provider response, SoloEnt integration, and operator action. If attribution is ambiguous, name the plausible causes instead of selecting one.

Deduplicate accessibility-event logs. UI refreshes often repeat old error text. Count only root incidents tied to a distinct submission, tool call, or correction. Report a conservative lower bound such as “at least 5” when exact counts are not defensible.

Do not treat a visible “恢复任务” button as proof of an error by itself. Do not count “Too many consecutive errors” again when the underlying failures are already counted.

## Score without mixing unlike judgments

Keep human and GPT evaluation separate.

For human review:

- use the supplied scale and reproduce scores accurately;
- state whether judging was blind and what identities or cost data were hidden;
- summarize harsh comments in neutral production language without changing their meaning;
- calculate averages only from valid outputs.

For GPT evidence scoring, use the six equal-weight 1-to-5 dimensions in [scoring-and-error-rubric.md](references/scoring-and-error-rubric.md). Show every dimension and the arithmetic mean. Treat the first four as content-oriented and the last two as workflow-oriented.

Do not convert a human 100-point score into a GPT 5-point score. Do not average the two systems. Explain agreements and disagreements, especially when structural completeness receives a high GPT score but human reading quality is poor.

## Write the report

Read [report-template.md](references/report-template.md) and preserve its main section order unless the user requests another format.

Lead with the data and conclusion. Recommend winners by scenario rather than forcing one universal winner. A useful split is:

- default low-cost production;
- higher-value chapters or projects;
- monitored experimentation;
- models not yet suitable for unattended production.

Use direct, natural Chinese. Prefer concrete numbers and observed behavior over promotional adjectives. Distinguish “模型写作质量” from “SoloEnt 中的完整工作流表现”.

## Verify before delivery

Check all of the following:

- model names and run labels are consistent;
- prompt and mode match the actual test;
- superseded rounds are absent from formal totals;
- every failed run remains in cost totals but not content averages;
- time bases and contaminated timings are disclosed;
- blocking and non-blocking errors are separated;
- repeated UI error text is not double-counted;
- human blind-review status is stated correctly;
- GPT score averages are arithmetically correct;
- cost totals reconcile with the source spreadsheet;
- conclusions follow the evidence and include limitations;
- the final Markdown contains no duplicated sentences, accidental escaping such as `5\.1958`, or internal-only notes.

Deliver one canonical final report. Avoid maintaining two identical report files unless the user explicitly asks for both.
