# 0006: Work in progress is recorded on GitHub, not only in a session

**Status:** proposed, 2026-12-06. Adopts decision 0004 of the owner's protocols repo,
`decisions/0004-work-in-progress-is-recorded-on-github.md`, which is accepted there.
Merging the PR that adds this record is the owner's acceptance for this project.
**Reversible?** yes. It is one line in `CLAUDE.md` and one label.
**Revisit when:** protocols decision 0004 is revisited, or the `waiting-on-owner`
label on this repo starts showing items the owner has already dealt with.

## Context

The owner's tools read GitHub, so a plan, a question for the owner or a leftover task
that lives only in a Claude Code session is invisible to them. Protocols decision 0004
asks every project to record that work on GitHub while it is in progress. The rollout
is tracked in shawncampbell/protocols#25.

## Decision

This project takes protocols decision 0004 as written:

1. A session with a plan opens a draft PR before it builds anything. Its first commit
   adds the `ROADMAP.md` Now line, linking the branch, and the PR description holds
   the plan. Work that will not change the repo yet goes in an issue.
2. When the next move is the owner's, the PR or issue carries the `waiting-on-owner`
   label, and the first line of its description says what is needed. The session
   removes the label once the owner has answered.
3. Before leaving a session, the owner can run `/wrap-up`.

The rule is line 10 of the conventions in `CLAUDE.md`, copied word for word.

## What this project changed

- **Line 9 is not here, so line 10 keeps its number.** This repo carries conventions 1
  to 8; line 9 belongs to another rollout. The numbers are kept equal to the protocols
  repo's so that a line is the same line everywhere. `CLAUDE.md` says so above the list.
- **No copy of the wrap-up skill.** This repo has no `.claude/skills/` folder, so the
  skill loads from the owner's account, as `area` and `eisenhower` already do.
- **The label was created with the description "The next move is the owner's".** On
  the day it was created this repo had no open PR or issue, so nothing else was
  labelled.
- **The open questions in `HANDOFF.md` are left where they are.** They were written for
  the owner by the session that built the connector, and the Now line in `ROADMAP.md`
  already points at them. Under this decision they would be an issue labelled
  `waiting-on-owner`. Moving them is left for the owner to agree to rather than done
  in the PR that adopts the rule.

## Consequences

Every session in this repo opens a draft PR a little earlier than it used to, and its
first commit touches `ROADMAP.md`. In return, a plan or a question for the owner shows
up on GitHub, where the owner's tools can find it.
