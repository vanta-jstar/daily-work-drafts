# Daily Work Drafts

Public draft archive for local code-work recaps and social post drafts.

## Workflow

- Vanta scans local git history first, mainly commit messages.
- Default review period is the previous calendar day unless John specifies otherwise.
- Code is only inspected when commit messages are weak, risk is unclear, or uncommitted changes need context.
- Each recap is proposed through a pull request.

## PR meaning

- Open PR = draft waiting for review.
- Merged PR = approved/used/archive-worthy.
- Closed PR = discarded draft.

## Output structure

```text
YYYY/
  MM/
    YYYY-MM-DD/
      recap.md
      linkedin.md
      x.md
      x-thread.md
      source-log.md
```

## Public-safety rules

Because this repo is public, drafts must avoid:

- secrets, tokens, env values, private URLs
- sensitive client names unless explicitly approved
- raw internal paths when unnecessary
- private architecture details that should not be public
- raw dumps of commits from private repositories

The goal is to turn real work into clean public storytelling without leaking the engine room.
