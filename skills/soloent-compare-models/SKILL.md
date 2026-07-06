---
name: soloent-compare-models
description: Run controlled side-by-side evaluations of two or more AI models in SoloEnt (灵蟹创作), preserving the same task and settings, collecting workflow and output evidence, and producing a structured comparison report. Use when testing, benchmarking, switching, or comparing SoloEnt models on writing, planning, coding, or agentic file-generation tasks.
---

# SoloEnt Model Comparison

Use Computer Use to operate SoloEnt because model selection, task execution, approvals, and output inspection are UI-dependent.

## Prepare the comparison

1. Define the tested models, shared task, success criteria, and stopping condition.
2. Create one clean folder or project per model, such as `compare01` and `compare02`.
3. Keep the starting files, task prompt, mode, context, permissions, and follow-up answers identical. Record any unavoidable difference.
4. Decide whether to test Plan, Act, or both. If SoloEnt uses separate Plan and Act models, record both selections.
5. Define timing start and end events before testing. For file tasks, prefer initial-prompt submission to the target file's actual landing, not the completion message.
6. Decide whether the comparison is capability-matched or price-matched. Record selection rationale, currency, price snapshot, platform markup/discount, cache treatment, and exchange rate when available; otherwise state that official-price comparison was not collected.
7. Prepare a run sheet for prompts, prepared answers, run order, operator, recording/session ID, project path, and pause or contamination intervals.

## Run each model

For every model:

1. Open its clean project in SoloEnt.
2. Open the Cline/SoloEnt model control, choose the model by its visible name, and click **完成**.
3. Verify the active-model button shows the intended model before submitting the task.
4. Select the same execution mode and submit the exact baseline prompt.
5. Answer clarification questions with the same prepared answers. If questions differ, preserve their wording and note the extra interaction cost.
6. Allow the model to work until the shared stopping condition. Approve equivalent file operations consistently.
7. Capture elapsed time, clarification turns, interruptions/errors, token or cost indicators shown by SoloEnt, created files, completion depth, and notable behavior.
8. Inspect representative outputs rather than relying only on a completion message. Check structure, correctness, consistency, usefulness, and instruction adherence.
9. Count files after excluding system files such as `.DS_Store`. Record file count and completion depth; never use file count as a proxy for prose quality.
10. Preserve short representative excerpts that support scoring. Keep excerpts separate from operator observations and human-editor comments.
11. For operator pauses or unrelated activity, record raw duration, excluded intervals, adjusted duration, and rationale. Never silently subtract time.
12. Mark whether cancellation occurred before or after the stopping condition. A deliberate stop after the target file lands is an operator event, not a model failure.

## Keep the test fair

- Do not let one run read the other run's generated files.
- Do not revise the prompt for only one model.
- Separate model quality from operator choices, network failures, context differences, and early cancellation.
- If a run is cancelled or hits a limit, report it as censored/incomplete instead of treating missing work as low quality.
- Repeat high-stakes comparisons or close results at least three times with rotated run order.
- Distinguish wall-clock delivery time, billing-activity span, and inference latency. Do not average mixed timing definitions.
- Preserve differing clarification behavior as author-guidance evidence while keeping prepared answers consistent.

## Score and report

Read [references/report-template.md](references/report-template.md). Fill it with observed evidence.

Use a 1–5 scale for quality dimensions and show the scoring rationale. Report raw operational metrics separately from subjective scores. Calculate a weighted total only after the user supplies weights; otherwise use equal weights and label that assumption.

The report should include, when evidence exists:

- per-run calls, Token, actual cost, output validity, elapsed time, non-system file count, and blocking errors;
- per-model totals, cost per call, cost per 100k Token, cost per valid output, and timing mean/min/max/range using one timing definition;
- separate blocking errors, recoverable root errors, aggregate warnings, provider/SoloEnt issues, and operator events;
- human blind-review scores and comments, separate from model evidence scores; leave placeholders instead of inventing missing scores;
- six equal-weight evidence dimensions: instruction adherence, content correctness, structure and coherence, deliverable usability, autonomous execution, and workflow stability;
- separate Plan-mode author-guidance scores: consistency, effectiveness, and reasonableness;
- short representative excerpts for every model, explaining what each proves and does not prove;
- model-selection and pricing rationale, or a clear statement that official price matching was not collected.

Do not merge human, model-evidence, and author-guidance scores. Do not declare a quality or value winner while required human review is missing.

End with:

- a winner by scenario, not only one universal winner;
- the strongest evidence for the decision;
- fairness caveats and missing data;
- a recommended follow-up test when confidence is low.

Never include API keys, credentials, private source text, or unrelated personal data in the report.
