---
name: right-size-subagents
description: Spawn a subagent only for a substantial piece of work, never for a small step the current agent can do with the context it already holds.
---

Every subagent re-reads the context it needs (plan, brief, code) before it starts, so each spawn
pays that read again. Size subagents to the work:

- A step the current agent can do with the context it holds stays with it: integrating, running
  checks, reviewing its own change, fixing findings, committing.
- Fan out only when each parallel agent gets a substantial piece of a really big task, or when an
  independent view is the point: then one fresh reviewer, not a panel plus verify and re-review
  passes.
- Check the split before launching any orchestration, including a reused script or one an
  approved plan prescribes, and stay within any agent limit the harness sets.
