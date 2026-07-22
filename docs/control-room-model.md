# Control Room Model

An agent control room is the operating layer around autonomous or semi-autonomous agent work.

It answers five questions:

- Identity: who requested the run and which role is the agent acting under?
- Permission: what can the agent read, write, execute, publish, or call?
- Budget: what token, wall-clock, tool-call, and reviewer-time limits apply?
- Evidence: what plan, commands, diffs, approvals, and uncertainty must be recorded?
- Escalation: when must the agent stop and ask a human?

The goal is not to block automation. The goal is to make automation reviewable.
