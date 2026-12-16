# Changelog

Record decisions newest first. Explain what prompted each change and what to look for in practice. Add a dated follow-up when the outcome is known.

## 2026-12-16 — Focused checks and manual UI review

**Why.** The previous rule covered adding tests and reporting test runs, but left the choice of checks unclear. Repeating a visual check in a second browser can slow down an iteration. Skipping every check can leave a type error for the next manual pass.

**Decision.** Let the agent run focused checks and review the diff. Leave browser work to the user by default, with a short checklist of expected results. Reserve full builds and broad suites for explicit requests or project requirements.

**Related changes.** Ask the agent to explain the cause of a bug and revisit it when feedback contradicts the diagnosis. A fix should cover other cases governed by the same rule while preserving existing contracts. Questions alone should leave files untouched, and pushing requires an explicit request.

**Review.** A question about wording could still trigger a documentation edit, so the rule now covers all files. Even a clear request can have unexpected, irreversible consequences. Ask before taking such actions. To resolve conflicting instructions, follow explicit user requests first, then project rules, then global defaults.

**Revisit after five UI tasks.** Did the first change arrive sooner? How many follow-up fixes were needed? Which failures did focused checks catch, and which reached manual review or CI? Record examples before tightening or relaxing the defaults.

## 2026-01-12 — Allow repository inspection

[Removed the blanket CLI restriction](https://github.com/hvab/promptfiles/commit/a07c98e719f6e82b3a375e945343b1e768da37e1). It also blocked read-only searches and file inspection, forcing the user to paste source code the agent could already access.
