# Scoring and error rubric

## GPT evidence score

Score each dimension from 1 to 5. Half-points or one decimal place are allowed when evidence falls between anchors.

| Dimension | 5 | 3 | 1 |
|---|---|---|---|
| Instruction adherence | Completes all requested stages and stopping condition | Completes the core task with omissions | Misses the central task or violates the stopping condition |
| Content correctness | Facts, chronology, scale, and internal constraints are well controlled | Several correctable factual or consistency issues | Errors undermine the premise or usability |
| Structure and coherence | Planning files and prose form a clear causal chain | Usable structure with gaps or templates | Fragmented or contradictory output |
| Deliverable usability | Ready for continued editing with limited repair | Requires substantial editing but remains salvageable | Below the minimum editable-draft threshold |
| Autonomous execution | Completes multi-step work with little intervention and sensible recovery | Needs retries, clarification, or partial rescue | Cannot close the workflow without repeated intervention |
| Workflow stability | Repeated clean completion with no explicit errors | Recoverable errors or uneven completion | Frequent errors, failed runs, or unreliable file creation |

Compute the six-dimension arithmetic mean unless the user supplies weights. Label the equal-weight assumption.

## Stability adjustments

Use the full run history, not only successful outputs.

- 5.0: all repeated runs complete cleanly; no explicit error evidence.
- 4.0 to 4.5: all runs complete; isolated self-healed error with little cost.
- 3.0 to 3.5: repeated recoverable errors, noticeable delay, or one censored run with plausible external cause.
- 2.0 to 2.5: a failed run, several tool errors, manual recovery, or unreliable file landing.
- 1.0 to 1.5: most runs fail or the workflow is unusable.

Do not penalize content correctness for provider or SoloEnt integration errors. Apply those to autonomous execution and workflow stability, with attribution caveats.

## Error taxonomy

| Class | Examples | Counting rule |
|---|---|---|
| Model or agent execution | Wrong path, invalid shell syntax, contradictory tool arguments | Count distinct tool attempts or corrections |
| Provider response | Empty, unparsable, timed-out, or invalid API response | Count distinct requests when visible |
| SoloEnt integration | Tool handler exception, response parser incompatibility | Count distinct submissions, not repeated UI snapshots |
| Aggregate warning | “Too many consecutive errors” | Do not add if underlying errors are already counted |
| Operator or recording | Accidental continue, recording split, deliberate stop | Record as a caveat, not a model error |

When the raw event stream is incomplete, report a lower bound and state that error-type confidence is higher than exact-count confidence.
