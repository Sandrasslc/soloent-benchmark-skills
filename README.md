# SoloEnt Benchmark Skills

Two reusable Codex skills for controlled SoloEnt model evaluation and Chinese benchmark-report production.

## Included skills

- `soloent-compare-models`: run fair, repeatable SoloEnt model comparisons and collect workflow evidence.
- `write-soloent-benchmark-report`: consolidate recordings, generated files, costs, errors, GPT evidence scores, and blind human review into a publishable report.

## Installation

Copy both skill directories into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/soloent-compare-models ~/.codex/skills/
cp -R skills/write-soloent-benchmark-report ~/.codex/skills/
```

Restart Codex or open a new session after installation.

## Usage

Invoke either skill by name:

```text
[$soloent-compare-models] Compare these SoloEnt models with three controlled runs.
```

```text
[$write-soloent-benchmark-report] Produce the final report from the recordings, project files, cost sheet, and editor scores.
```

The comparison skill expects SoloEnt and desktop-control capabilities when UI operation is required. The report skill can still be used independently with existing evidence files.

## Privacy

Do not publish API keys, credentials, private source text, recordings containing personal information, or unrelated user data.

## License

MIT
