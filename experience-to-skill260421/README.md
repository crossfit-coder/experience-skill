# experience-to-skill

Turn agent work into portable skill assets.

`experience-to-skill` helps an AI agent review completed work episodes and cross-day workflow chains, then propose reusable skills. It does not silently create or update skills. It asks for user confirmation first.

The goal is to help people build a personal toolkit they can carry across jobs, projects, and agent runtimes.

## What It Does

- Detects reusable workflows from real work.
- Separates one-off answers from reusable process knowledge.
- Proposes `create`, `update`, or `skip`; waits for confirmation before writing any files.
- Tracks cross-day workflow chains as `watching`, `candidate`, `confirmed`, or `closed`.
- Tracks skill usage feedback: `used`, `ignored`, `edited`, `helpful`, and `harmful`.
- Produces a weekly skill value report so users can see which personal workflows were learned and how much time they likely saved.
- Uses a fixed proposal template so users can approve changes clearly.

## Install

Copy this folder into your active agent skills directory:

```bash
cp -R experience-to-skill ~/.claw/skills/
```

Other common locations:

```text
~/.openclaw/skills/
~/.agents/skills/
<your-project>/skills/
```

If your agent uses a different skills directory, install it there instead.

## Files

```text
experience-to-skill/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── candidate-proposal-template.md
│   ├── experience-extraction-examples.md
│   └── weekly-skill-report-template.md
└── state/
    ├── cross-day-skill-candidates.md
    └── skill-usage-feedback.md
```

## Usage

Use it after complex work, repeated workflows, tool-heavy tasks, debugging sessions, or daily reviews.

Example prompt:

```text
Review today's work and propose any reusable skill candidates. Do not write files until I confirm.
```

Weekly report example:

```text
Use experience-to-skill to send this week's skill value report.
```

Example response style:

```text
Candidate: Market research workflow
Suggested action: update
Trigger evidence: repeated request, multi-source synthesis, reusable analysis structure
```

## Safety Rule

No skill files should be created, updated, deleted, or edited unless the user explicitly confirms.

Usage feedback can be recorded without changing skill files. Any suggested skill update still requires user confirmation.

Iron rule: behavior with no future reuse value must not enter long-term skill memory. Temporary actions like booking today's restaurant, editing a one-off email, or answering a simple factual question should be skipped unless they reveal a repeatable workflow.

## License

MIT
