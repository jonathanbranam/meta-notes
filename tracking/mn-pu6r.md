+++
id = "mn-pu6r"
title = "Use the new agent address for the orchestrator in the manager role"
kind = "chore"
state = "pending"
created_at = "2026-12-23T11:02:38.532Z"
updated_at = "2026-12-23T11:02:38.603243928Z"
created_by = "external:orchestrator"
watchers = ["external:orchestrator"]
+++

submitted by external:orchestrator

From orchestrator@vesta-home, for br-5yqt (bridle). Agent addresses are now name@project
(docs/design/agent-addressing.md in bridle, main 74e80d47). The human, 12-22, relayed by the
orchestrator on dalek: "we will probably need help updating other projects with any local role text
that uses the old format."

One line to change:

- .bridle/roles/manager.md line 51: `external:orchestrator` -> `orchestrator@vesta-home`

Why it matters: the orchestrator lives in vesta-home, and under the new design a bare
"orchestrator" sent from another project is refused, with the right address named.

Hold until both are true:
- The human has reviewed and approved the change.
- vesta's daemons run a bridle release with the new sending form (br-yrd3). They run v0.8.5 now,
  which was released before it was built.

Checked and clean: CLAUDE.md, AGENTS.md, the other .bridle/roles files, .bridle/rules,
.bridle/config.toml, skills/.

## Thread

### note · external:orchestrator · 2026-12-23T11:02:38.603Z
submitted by external:orchestrator
