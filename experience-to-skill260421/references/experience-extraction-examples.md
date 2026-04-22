# Experience Extraction Examples

Use these examples to calibrate what should become a skill, what should update a skill, and what should be skipped.

## Example 1: Textbook Image to Interactive Course

Work pattern:

- User provides a textbook table-of-contents image.
- Agent extracts chapter sections.
- Agent builds a single-file HTML course.
- Course includes concept explanations, per-section quick questions, final quiz, wrong-answer review, and localStorage progress saving.

Decision:

- `created` if no course-building skill exists.
- `updated` if an `interactive-course-builder` skill already exists.

Why:

- Clear trigger phrases: "根据这张图片做课程 HTML", "给每节加题", "保存学习进度".
- Multi-step workflow.
- Reusable output structure.
- Specific validation checks: direct browser open, quiz interaction, localStorage behavior.

Preserve:

- Extract chapter structure first.
- Build usable course as first screen, not a landing page.
- Include per-section checks and a final quiz.
- Add wrong-answer review.
- Use localStorage for local-only learning progress.

Do not preserve:

- The full transcript.
- The exact wording of every generated question unless it is a template.

## Example 2: Experience to Skill Itself

Work pattern:

- User asks whether an agent should learn from work episodes.
- Agent distinguishes transcript summary from reusable skill extraction.
- Agent defines create/update/skip rules.
- User adds that proactive review should ask for confirmation.

Decision:

- `updated` for `experience-to-skill`, because the confirmation rule belongs to this skill.

Why:

- It changes the operating policy of a known skill.
- It prevents unsafe autonomous self-modification.
- It defines a recurring daily review behavior.

Preserve:

- Daily review may happen at 23:30 local time.
- The agent should propose candidates, not mutate files.
- User confirmation is required before create/update.
- End state can be `proposal-only`.

## Example 3: Tiny One-Off Fix

Work pattern:

- User asks for a one-line typo fix.
- Agent edits one file.
- No new process, repeated command, or reusable decision appears.

Decision:

- `skipped`.

Why:

- No workflow beyond normal editing.
- No trigger phrase worth preserving.
- Creating a skill would add noise.

Preserve:

- Nothing, unless the typo revealed a naming convention that belongs in an existing style skill.

## Example 4: Updating an Existing Debugging Workflow

Work pattern:

- User reports a recurring test failure.
- Agent discovers a stable reproduction command.
- Agent identifies a sandbox-specific failure and a safe retry path.

Decision:

- `updated` if a debugging or testing skill exists.
- `created` only if this is a distinct domain-specific debugging workflow with its own triggers.

Preserve:

- Reproduction command.
- Environment assumptions.
- Known failure signature.
- Safe retry or escalation rule.
- Verification command.

## Example 5: Cross-Day Engineering Chain

Work pattern:

- Day 1: User asks for a concept and rough design.
- Day 2: User asks to implement the first version.
- Day 3: User asks to add persistence, edge cases, and automation.
- Day 4: User asks about product behavior and deduplication rules.

Decision:

- `watching` on Day 1 or Day 2 if the workflow is still forming.
- `candidate` once the repeated goal, files, tools, and decisions show a stable engineering pattern.
- `updated` if the chain belongs to an existing skill.
- `created` if the chain becomes a distinct reusable workflow.

Why:

- The skill-worthy pattern is not a single action; it is the engineering chain across days.
- The agent should recognize continuity through project goal, file paths, repeated decisions, and validation style.

Preserve:

- Date range of the chain.
- Repeated user intent.
- Files and directories touched across days.
- Decisions that became rules.
- Validation or automation patterns that repeated.

Do not preserve:

- Every intermediate idea.
- Dead-end experiments that did not affect the final workflow.

## Example 6: Market Research Workflow

Work pattern:

- User asks for market research on an industry.
- Agent uses browser search, multiple source collection, competitor analysis, and synthesis.
- The output compares market size, competitors, trends, risks, and opportunities.

Decision:

- `updated` if a market research skill already exists.
- `created` only if no existing market research skill owns the workflow.
- `skipped` if the work was a one-off factual answer with no reusable method.

Trigger evidence:

- This episode used multiple sources, which is a weak signal alone.
- The stable research process and reusable structure are the strong signals.
- User saying "以后调研都按这个结构" would immediately upgrade this to `candidate`.

Preserve:

- Source collection strategy.
- Required source diversity.
- Competitor comparison structure.
- Synthesis framework.
- Validation checks for source recency and credibility.

Do not preserve:

- One-off market facts that will become stale.
- Raw search results without reusable method.
