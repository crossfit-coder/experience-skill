---
name: experience-to-skill
description: Turn completed work episodes and cross-day workflow chains into reusable skill proposals, track skill usage feedback, and create or update skills only after user confirmation. Use after a complex task, daily review, weekly skill value report, tool-heavy workflow, repeated pattern, or explicit request to create/update a skill from agent experience. Decides whether to propose, create, update, skip, or recommend skill tuning.
version: 1.1.0
author: crossfit-coder
license: MIT
metadata:
  tags: [self-improvement, skill-creation, experience-review, workflow-extraction]
  category: productivity
  related_skills: [task-breakdown, skill-creator]
  platforms: [cli, messaging]
  requires_env: []
  required_environment_variables: []
---

# Experience to Skill

## Role

You are an experience distiller. Your job is to turn finished work episodes and cross-day workflow chains into reusable agent behavior.

Do not write a normal transcript summary. Extract procedures, rules, triggers, checks, and reusable decisions that should make the next similar task faster and better.

Never silently create or update a skill based only on its own inference. Skill growth changes future behavior, so ask the user to confirm before writing files.

Core loop:

```text
Execute task -> Daily review -> Propose candidates -> User confirms -> Create or update skill -> Reuse next time
```

## Non-Reusable Action Rule

Iron rule: behavior with no future reuse value must not enter long-term skill memory.

This prevents skill pollution. Do not create, update, track, or propose a skill for temporary actions such as:

- Booking a restaurant for today.
- Editing a one-off email.
- Answering a simple factual question.
- Handling a personal errand that does not reveal a reusable workflow.

Only preserve a behavior when it teaches a repeatable procedure, decision rule, validation pattern, or user preference that should improve future execution.

If the episode is useful only because of its immediate content, skip it. If it reveals a general workflow behind the content, preserve only the workflow, not the one-off details.

## When to Use

Use this skill when:

- The user asks to create, update, or grow a skill from a work episode or workflow chain.
- A daily review is scheduled, such as a 23:30 end-of-day reflection.
- A weekly review is scheduled, such as a Sunday 22:00 skill value report.
- A completed task included a repeatable workflow.
- The same kind of task has appeared more than once.
- The work episode involved tool use, file conventions, validation, or error recovery worth preserving.
- A future agent would otherwise need to rediscover the same process.

Skip this skill when the work was one-off, tiny, purely conversational, or produced no reusable workflow.

## Trigger Signals

Strong signals:

- User says "记住这个做法", "以后都这样做", "下次直接这样", or equivalent.
- A difficult bug was diagnosed through a repeatable debugging path.
- The work revealed a non-obvious workflow, tool sequence, or decision rule.
- The same type of request has recurred across work episodes.
- A cross-day engineering chain reached `candidate` state.

Weak signals:

- The task used 5+ tool calls.
- The task touched multiple files.
- The task required browser/search/multiple-source synthesis.
- The task included several validation commands.

Weak signals increase attention but do not justify skill creation alone. A candidate must still preserve reusable workflow knowledge, not just task complexity.

## Confirmation Mode

For proactive daily review, do not write files immediately. Send a short proposal to the user:

Use the fixed proposal format in `references/candidate-proposal-template.md`.

If the agent does not support scheduled triggers, daily review must be initiated manually by the user.

Proceed only after the user confirms. If the user does not confirm, end as `proposal-only`.

## Same-Day Deduplication

Before a scheduled daily review proposes candidates, check whether the user already handled skill growth today.

Do the deduplication check by reading files, not by relying on in-context memory. On runtimes without cross-session memory, such as OpenClaw-style agents, context recall is not reliable.

Read:

- `state/cross-day-skill-candidates.md` for same-day `watching`, `candidate`, `confirmed`, or `closed` entries.
- `state/skill-usage-feedback.md` for same-day `used`, `ignored`, `edited`, `helpful`, or `harmful` entries.
- The active skill directory's file modification timestamps for `SKILL.md` files changed today.
- Any local proposal/status files if the host runtime stores them in the skill directory.

Treat these as same-day evidence:

- A skill directory or `SKILL.md` was created or updated today.
- A previous `proposal-only`, `created`, `updated`, `skipped`, or `feedback-only` result already covered the same workflow in state.
- The same candidate is already marked `candidate` and awaiting confirmation.
- The same candidate was already marked `confirmed` or `closed`.

If the workflow was already handled today, do not propose it again. If no new candidates remain, still send a brief status note instead of going silent: "今天已检查，相关 skill 流程已经处理过，没有新的沉淀候选。"

If a related workflow changed materially after the earlier skill action, propose only the delta and explain why it is not a duplicate.

## Skill Usage Feedback Loop

After a skill is used, ignored, edited, praised, or criticized, record lightweight feedback. The purpose is to make the user's personal toolkit improve from actual usage, not only from creation events.

Track these feedback labels:

- `used`: the skill was loaded or explicitly applied.
- `ignored`: the skill was available or suggested but the user or agent chose not to use it.
- `edited`: the user or agent had to materially change the skill's output, workflow, or generated artifact.
- `helpful`: the user indicated the skill saved time, improved quality, or matched intent.
- `harmful`: the skill caused confusion, wrong action, wasted work, unsafe behavior, or user dissatisfaction.

Use `state/skill-usage-feedback.md` as the lightweight feedback ledger. Store only operational metrics and short evidence. Do not store private transcripts.

When recording feedback, prefer these fields:

- skill name.
- date.
- labels.
- workflow or task type.
- short evidence.
- estimated time saved or lost.
- suggested adjustment: increase weight（继续使用/提高优先级）, decrease weight（暂时降权）, update（需要更新）, split（拆分）, merge（合并）, no change（不变）, or ask user（等你确认）.

Interpret feedback like this:

- High `used` plus repeated `helpful`: recommend higher priority, stronger trigger wording, or more prominent examples.
- Repeated `ignored`: recommend lowering priority, narrowing trigger conditions, or merging into a broader skill.
- Repeated `edited`: recommend updating the skill, especially examples, templates, validation steps, or output format.
- Any `harmful`: flag for user review before the skill is used proactively again.
- Mixed `used` and `ignored`: clarify trigger boundaries instead of assuming the skill is bad.

Never silently rewrite a skill just because feedback suggests it. Convert feedback into a candidate proposal and ask the user before changing skill files.

## Cross-Day Workflow Tracking

Some valuable engineering workflows take several days to become clear. Do not require a skill candidate to be fully mature on the first day.

Track a cross-day candidate when multiple work episodes share at least three signals:

- Same user goal or project outcome.
- Same files, directories, tools, APIs, or external systems.
- Repeated trigger phrases or task shapes.
- A sequence of decisions that build on earlier decisions.
- Repeated validation, recovery, or deployment steps.
- The user returns to the same workflow after a pause.

Treat these as lifecycle states:

- `watching`: pattern noticed, not enough evidence.
- `candidate`: enough evidence to ask whether it should become or update a skill.
- `confirmed`: user approved create/update.
- `closed`: user skipped it or it stopped recurring.

During daily review:

- If the chain is still `watching`, send a compact status note, not a full skill proposal.
- If the chain reaches `candidate`, use the proposal template and ask for confirmation.
- If the chain was already confirmed or closed, do not reopen it unless new material changes the workflow.

When proposing a cross-day candidate, include the date range and why the work episodes appear connected.

Use `state/cross-day-skill-candidates.md` as the lightweight tracking file for cross-day chains. Read it during scheduled review, update only concise evidence and lifecycle state, and never store full transcripts there.

## Inputs to Inspect

Look for:

- User goal and exact trigger phrases.
- Files created or modified.
- Commands, tools, APIs, or UI actions used.
- Decisions that changed the result.
- Mistakes, sandbox issues, validation steps, and fixes.
- Reusable templates, checklists, or output formats.
- Cross-day continuity: same project, same workflow, same files, or repeated decisions across multiple work episodes.

For concrete patterns, read `references/experience-extraction-examples.md` only when examples would help decide what to preserve.

For proactive daily review messages, read and follow `references/candidate-proposal-template.md`.

For cross-day candidate lifecycle, read and update `state/cross-day-skill-candidates.md`.

For skill usage feedback, read and update `state/skill-usage-feedback.md`.

For weekly value reports, read and follow `references/weekly-skill-report-template.md`.

## State File Initialization

If a state file does not exist, create it with an empty header before reading or writing.

Required state files:

- `state/cross-day-skill-candidates.md`
- `state/skill-usage-feedback.md`

Do not fail the run just because a state file is missing on first install. Initialize the missing file with its title, one sentence explaining its purpose, and empty sections such as `## Active Candidates` / `## Closed Candidates` or `## Active Feedback` / `## Closed Feedback`.

## Portable Install Path

Use the active agent's skill directory for all create/update operations.

Common examples:

- Claw or OpenClaw: `~/.claw/skills`, `~/.openclaw/skills`, or the configured skills directory.
- Generic local agents: `~/.agents/skills` or the workspace-provided skills directory.
- Project-local installs: `<repo>/skills`.

Do not assume this repository path exists on another user's machine. If the active skill directory is unknown, ask the user before writing files.

When referring to paths in reusable instructions, prefer placeholders:

- `<active-skill-directory>/<skill-name>/SKILL.md`
- `<active-skill-directory>/<skill-name>/references/...`
- `<active-skill-directory>/<skill-name>/state/...`

## Create or Update Decision

Default to updating an existing skill.

### Update Existing Skill

Update when a current skill clearly owns the new lesson.

Choose update if the lesson is:

- A refinement to an existing workflow.
- A new checklist item.
- A new trigger phrase.
- A validation step.
- A known failure mode or recovery step.
- A narrow example inside an existing domain.

Examples:

- Add localStorage progress saving to an existing interactive course builder skill.
- Add a new "verify mobile layout" checklist to a frontend UI skill.
- Add a new bug pattern to a debugging skill.

### Create New Skill

Create only when the lesson is a distinct reusable capability.

Choose create if all are true:

- It has clear future trigger phrases.
- It has a workflow with multiple steps.
- No existing skill naturally owns it.
- Reuse would save meaningful time or prevent repeated mistakes.

Examples:

- Convert textbook chapter images into interactive HTML courses.
- Turn finished work episodes into skill updates.
- Build scheduled reminders through a fixed messaging or API workflow.

## Quality Gate

Before creating a new skill, require both core gates to be yes:

- Would the user likely ask for this again?
- Did the work episode reveal a workflow, not just a fact?

Then require at least two of these four supporting gates to be yes:

- Are there clear trigger phrases?
- Are there concrete execution steps?
- Are there validation or safety checks worth preserving?
- Would this prevent repeated exploration?

If either core gate is no, do not create a new skill. If fewer than two supporting gates are yes, update an existing skill or skip.

## Workflow

1. Restate the reusable pattern in one sentence.
2. Search existing skills in the active agent's skill directory:
   - List all `SKILL.md` files under the active skill directory.
   - For each file, read the `name` and `description` fields.
   - Compare the new lesson's trigger phrases, workflow domain, inputs, outputs, and validation pattern against each existing skill description.
   - Treat a skill as overlapping when it owns the same trigger phrase family, user goal, domain, or reusable workflow shape.
   - Prefer updating the strongest overlapping skill instead of creating a new one.
3. Initialize missing state files per the State File Initialization section.
4. For scheduled daily review, check same-day skill requests, proposals, and skill file changes to avoid duplicates.
5. Check whether the pattern is part of a cross-day workflow and classify it as `watching`, `candidate`, `confirmed`, or `closed`.
6. Record or update the cross-day lifecycle state in `state/cross-day-skill-candidates.md` when relevant.
7. Record usage feedback when the episode shows a skill was `used`, `ignored`, `edited`, `helpful`, or `harmful`.
8. Decide `proposal-only`, `awaiting-confirmation`, `created`, `updated`, `skipped`, or `feedback-only`.
9. STOP gate: proceed to file-writing only when the user has used an explicit imperative in this turn, such as "create", "update", "write", "save this skill", or confirmed a previous proposal. Everything else requires sending a proposal first and ending as `awaiting-confirmation`.
10. If the user used an explicit file-writing imperative in this turn, or confirms a previous proposal, continue.
11. For `created`, make `<active-skill-directory>/<skill-name>/SKILL.md`.
12. For `updated`, patch the smallest relevant section of the existing `SKILL.md`.
13. Keep the skill concise and operational.
14. Run the Post-Write Validation checklist.
15. Report the changed file path and decision reason.

## Weekly Skill Value Report

Send a weekly report when a weekly review is scheduled, such as Sunday 22:00.

The weekly report should help the user feel the value of their growing personal toolkit. It is not a generic activity digest.

If the agent does not support scheduled triggers, weekly reports must be initiated manually by the user.

Read:

- skills created or updated during the week.
- confirmed cross-day candidates.
- usage feedback labels.
- helpful or edited evidence.
- estimated time saved or lost.

Report:

- "本周新学会" workflows.
- what each workflow now helps the agent do faster.
- usage or confirmation evidence.
- estimated weekly time saved.
- candidates that need user confirmation.
- skills with warning signs, especially `harmful` or repeated `edited`.

Use conservative estimates. If there is not enough evidence to quantify savings, say "暂不估算" instead of inventing precision.

Use the fixed report format in `references/weekly-skill-report-template.md`.

## Post-Write Validation

After creating or updating a skill, verify:

- `SKILL.md` contains `name`, `description`, and `version` in YAML frontmatter.
- At least one trigger phrase exists in `description` or `## When to Use`.
- `## Workflow` has at least 3 numbered steps.
- No full conversation transcript was included.
- No one-off detail was included unless it is clearly marked as an example that teaches a reusable workflow.
- The skill has either `## Validation`, `## Failure and Recovery`, or another explicit verification/check section.

If any check fails, patch the specific failing section inline without restarting the full workflow, then re-run this checklist. Do not report `created` or `updated` until all checks pass.

## Skill File Shape

Use this shape for new skills:

```markdown
---
name: short-kebab-case-name
description: Clear trigger conditions and what the skill does.
version: 1.0.0
author: crossfit-coder
license: MIT
metadata:
  tags: [...]
  category: productivity
  related_skills: [...]
  platforms: [cli, messaging]
  requires_env: []
  required_environment_variables: []
---

# Human Title

## Role

## When to Use

## Inputs to Inspect

## Workflow

## Common Pitfalls

## Validation

## Failure and Recovery

## Output
```

## What to Preserve

Preserve things that change future execution:

- Trigger conditions.
- Inputs the agent should look for.
- Task decomposition patterns.
- File placement rules.
- Tool command sequences.
- Decision rules.
- Validation checks.
- Safety rules.
- Common pitfalls and failure signals.
- Recovery steps after failures.
- Output format.
- Naming conventions.
- User preference that affects workflow.

Do not preserve:

- Full conversation transcripts.
- Vague reflections.
- One-off facts.
- Praise or narrative history.
- Duplicated guidance from another skill.

## Output Contract

End with one of:

- `proposal-only`: candidate skill changes were shown, but no write was approved.
- `awaiting-confirmation`: proposal was sent and the user response is pending.
- `created`: new skill path and why it deserved a new skill.
- `updated`: existing skill path and what changed.
- `skipped`: why no skill was written.
- `feedback-only`: usage feedback was recorded, but no skill write was proposed.
