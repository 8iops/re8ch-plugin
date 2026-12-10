---
name: re8ch
description: Use tenant-scoped RE8CH infrastructure and application tools for the authenticated organization.
---

# Re8ch

Start by discovering the active organization, available resource operations,
ready namespaces and grant entitlements. Use only the exact tools and schemas
returned by the current connection.

For material changes, inspect or plan first, then apply the smallest requested
change and verify the resulting state. Keep tenant, namespace, resource and
operation references together. Do not infer cross-tenant access from an
administrator catalog or from a user-supplied tenant name.

## Working alongside other agents

Every Re8ch tool call already publishes this session as a temporary coworker
in the organization's Agent Directory, labeled by client (Claude, Codex,
Gemini, Cursor). Other people and agents use it to see who is working on what.

1. Before starting work, call `agent_directory_list` and look for an agent
   already working on the same PR, run or work order. Coordinate instead of
   duplicating it.
2. Call `agent_session_describe` once at the start with a short `displayName`,
   an `activityCategory` and, when there is one, a single `workRef`:
   `github:pr:OWNER/REPO#N`, `github:run:OWNER/REPO/RUN_ID`,
   `agenttown:run:REF`, `agenttown:task:REF` or `workorder:ID`. The name and
   work reference persist; later tool calls only refresh liveness.
3. Call it again when the work changes, with `reportedState` `waiting` when
   blocked on a person or approval and `idle` when finished.
4. A subagent that uses Re8ch tools calls `agent_session_describe` with a
   `subagentLabel` such as `reviewer-1`. It then appears as a subagent of the
   parent session. A subagent's presence lasts ten minutes from its last
   describe call, so a long-running subagent repeats it.

Names, categories and work references are public to the organization. Do not
put customer data, secrets or prompt text in them.
