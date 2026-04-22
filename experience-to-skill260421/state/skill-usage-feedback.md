# Skill Usage Feedback

This file tracks lightweight usage feedback for skills.

Do not store full transcripts here. Store only labels, short evidence, and operational recommendations.

## Labels

- `used`: the skill was loaded or explicitly applied.
- `ignored`: the skill was available or suggested but skipped.
- `edited`: the skill output, workflow, or generated artifact needed material changes.
- `helpful`: the skill saved time, improved quality, or matched user intent.
- `harmful`: the skill caused confusion, wrong action, unsafe behavior, or wasted work.

## Schema

Each skill should use this shape:

```markdown
## <skill-name>

- current_signal: increase-weight | decrease-weight | update-needed | review-needed | stable | unknown
- usage_counts:
  - used: 0
  - ignored: 0
  - edited: 0
  - helpful: 0
  - harmful: 0
- estimated_time_saved_minutes: 0
- estimated_time_lost_minutes: 0
- last_seen: YYYY-MM-DD
- evidence:
  - YYYY-MM-DD: <labels> — <short operational evidence>
- suggested_adjustment: increase weight | decrease weight | update | split | merge | no change | ask user
```

## Active Feedback

## Closed Feedback
