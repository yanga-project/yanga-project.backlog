---
prefix: YP
scopes: [traceability]
---

# Backlog

The backlog of yanga-project: work that spans its repositories, one file per item.

## Status Legend

- **In Progress** - someone works on it
- **Blocked** - waits for the owner's answer under the item's Questions
- **Ready** - agreed and free to start, highest priority first

Open, Done and Superseded items are not listed; they are files in this folder.

## Table of Contents

### In Progress

- [YP-001 — Building blocks and runtime views of the SPLE Platform in yanga-project](yp-001.md)

### Blocked

### Ready

- [YP-002 — Variant report shows integrations and verification results, and merges no results for containers](yp-002.md)

---

## Notes

- A code repository finds this backlog through the `backlog:` block in the header of its `AGENTS.md`: `repo: yanga-project/yanga-project.backlog` and `path: .`.
- Keep items actionable with clear acceptance criteria.
- An item may carry `autonomy: review-before-push | review-pr | auto-merge` in its header, set only by the owner. No field means nothing leaves the machine.
- Do NOT list commit hashes in backlog entries: the backlog is part of the commit itself, so hashes are circular and go stale after squash/rebase.
