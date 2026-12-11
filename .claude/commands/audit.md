---
description: Run the concept-auditor subagent on the design (and the code, if it exists) and summarize its findings
argument-hint: "[design | code | <ConceptName>]  (blank = everything relevant to the current phase)"
---

Use the **concept-auditor** subagent to review the project.

Scope: `$ARGUMENTS` (blank = everything relevant to the current phase in `phases/STATUS.md`).

Give the subagent the scope and the current phase number. When it returns:

1. Show its findings grouped as **Blocking**, **Should fix** and **Consider**,
   each with a file reference.
2. For each blocking finding, propose a concrete fix.
3. Ask the user which fixes to apply. Don't apply design changes without
   approval. If a fix changes a closed phase's artifacts, use the `/revise` flow.
