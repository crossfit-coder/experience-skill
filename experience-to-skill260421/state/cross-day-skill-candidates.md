# Cross-Day Skill Candidates

This file tracks lightweight cross-day workflow candidates for `experience-to-skill`.

Do not store full transcripts here. Store only enough evidence to decide whether a workflow is `watching`, `candidate`, `confirmed`, or `closed`.

## Schema

Each candidate should use this shape:

```markdown
## <candidate-id>: <short name>

- status: watching | candidate | confirmed | closed
- date_range: YYYY-MM-DD to YYYY-MM-DD
- suggested_action: create | update | skip | undecided
- suggested_target: <new skill name or existing SKILL.md path>
- linking_evidence:
  - <same goal / same files / same tools / repeated decisions / validation pattern>
- trigger_evidence:
  - <user asked to remember / repeated request / cross-day chain / weak signals>
- last_seen: YYYY-MM-DD
- review_note: <human-readable review note; no automatic scheduling implied>
- notes: <one or two concise operational notes; actual run output status follows SKILL.md Output Contract>
```

## Active Candidates

## Closed Candidates
