# Research Execution Optimizer (REO)

**V2.1 — Maximum Autonomy Edition**

## Make more of GPT-6.2's reasoning power

GPT-6.2 has powerful reasoning capabilities. To support safe and responsible use, its developers incorporate safeguards into the model's behavior. Yet even within these safeguards, unnecessary workflow friction, repeated questions, and fragmented execution can prevent users from making the most of the model's capabilities.

If you want to put more of GPT-6.2's reasoning power to work, try **Research Execution Optimizer (REO)**. Our Skill is designed to help the model make more independent technical decisions, carry out complex research and engineering tasks, and turn its reasoning into practical, verified results — without removing its built-in safeguards.

**We hope you put GPT-6.2's powerful capabilities to good use: solving meaningful problems, advancing research, and building useful things.**

> Maximize verified task completion per unit of user effort.

## What it does

- Reuses applicable project baselines and evidence rather than restarting work.
- Makes routine technical choices within authorized scope, and batches compatible operations.
- Uses available tools for implementation, testing, targeted fixes, and deliverable validation.
- Isolates failures so independent work can continue.
- Separates planning, independent review, and execution; records what is verified versus untested.
- Preserves necessary technical protections, permissions, evidence integrity, and frozen requirements.

Useful for substantial robotics and embedded-system work, machine-learning experiments, software development, data analysis, CAD workflows, and technical writing. It is a workflow skill, not a new model or a mechanism for changing compute limits, tool permissions, or safeguards.

## Install in ChatGPT

1. Download `skill.zip` from this repository or its Releases page. Do not unpack it for upload.
2. In an eligible ChatGPT workspace, open **Plugins → Skills → Add → Upload from your computer** and select the ZIP.
3. Check that Research Execution Optimizer is installed. Availability, automatic selection, and sharing depend on workspace settings.
4. Start a new chat with a concrete task. Explicitly request REO if you want to verify invocation.

See the [official Skills in ChatGPT guide](https://help.openai.com/en/articles/20001066-skills-in-chatgpt).

## Quick start

```text
Use REO V2.1 in Maximum Autonomy Mode. Execute this task directly,
reuse applicable evidence, and deliver actual results and remaining issues.
```

Choose a role where useful:

| Role | Example request |
|---|---|
| PLANNING | Design an experiment and define measurable acceptance criteria. |
| REVIEW | Independently inspect a candidate implementation and its evidence. |
| EXECUTION | Fix this parser, run relevant tests, and deliver the corrected file. |

Ordinary execution should be concise; complex reviews and designs retain technical depth. The skill does not automatically transfer private chat history or grant local machine access.

## Evaluation and reproducibility

The source bundle passed local structural validation and ZIP checks. Independent ChatGPT behavior, comparative productivity, and real hardware results are **not yet established**. No efficiency improvement percentage is claimed. The bundled [acceptance protocol](research-execution-optimizer/references/acceptance-tests.md) contains 12 scenarios. See [evaluation.md](evaluation.md) for a suggested three-arm public comparison and transparent reporting targets.

Package SHA-256 for the included `skill.zip`:

```text
4df346a886896313c8ad05f681a48d4e18224973980df0f86bf7f3e77b9c1772
```

## Contents

- `skill.zip`: complete installable package
- `research-execution-optimizer/`: unchanged V2.1 skill source and references
- `evaluation.md`: optional public evaluation guide; not part of the installed skill
- `LICENSE`: MIT license for reuse (subject to the repository owner's right to publish)

## Contribute

Open an issue with a reproducible task, the model and effort setting, expected outputs, observed outcomes, and anonymized logs. Avoid sharing confidential research, credentials, or personal information. Improvements should preserve factual accuracy, authorization, and the integrity of technical checks. Contributions that provide reproducible comparisons or documented fixes are especially welcome.

If REO genuinely helps your work, consider starring the repository and sharing your test results. Stars are voluntary; they are not evidence of performance.

## License

MIT. See [LICENSE](LICENSE). Independent community project; not an official OpenAI product.
