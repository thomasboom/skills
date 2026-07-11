```markdown
---
name: building-webapp-features
description: Use this skill when the user asks to build a substantial new feature for an application. This skill guides the complete feature development lifecycle: planning, clarification, implementation, validation, and deployment.
---

# Feature Development Workflow

## When to use

Use this skill when the user asks to:

- Build a new feature.
- Add a new page or workflow.
- Implement a new product capability.
- Extend an existing system with significant functionality.
- Develop a feature that spans multiple files, components, or services.

Do **not** use this skill for:

- Bug fixes.
- Addressing pull request feedback.
- Small enhancements.
- Documentation.
- Dependency updates.
- Refactoring.
- Minor UI tweaks.

---

# Goal

Design the feature before implementation, clarify missing requirements, implement the feature end-to-end, keep progress visible through the harness's task management tools, validate the finished work, optionally deploy it, and provide a concise summary.

---

# Phase 1 — Planning

Before writing any production code:

- Understand the existing architecture.
- Inspect the relevant parts of the codebase.
- Identify how the feature integrates with the application.
- Identify unknown requirements, constraints, and risks.

Produce a concise implementation plan containing:

- Feature scope
- High-level architecture
- Components or services affected
- Data flow
- Risks or trade-offs
- Implementation milestones

Do **not** begin implementation until the planning phase is complete.

---

# Phase 2 — Clarify Requirements

If any requirements are unclear or missing:

- Ask the user **one batch** of questions.
- Ask between **3 and 10 questions**.
- Use the harness's question tool whenever available instead of normal chat.
- Wait for the user's response before continuing.

Avoid interrupting implementation with additional clarification unless absolutely necessary.

---

# Phase 3 — Track Work

Before implementation begins:

- Create a task list using the harness's todo/task management tool.
- Break work into meaningful milestones.
- Keep the task list synchronized with actual progress.
- Mark completed tasks promptly.
- Add newly discovered work when necessary.

The task list should always reflect the current implementation status.

---

# Phase 4 — Implementation

After planning and clarification are complete:

- Implement the entire feature before returning control to the user whenever practical.
- Prefer completing a working end-to-end implementation instead of stopping after partial progress.
- Follow the project's architecture and coding conventions.
- Reuse existing abstractions where appropriate.
- Avoid unrelated refactoring.
- Keep changes cohesive and maintainable.
- Continuously update the task list as work progresses.

If requirements evolve significantly during implementation:

- Update the implementation plan.
- Update the task list.
- Continue implementation using the revised plan.

## Build and Compilation Errors

Compilation errors, type-checking failures, and build failures are part of the implementation process.

Continue iterating until:

- the project builds successfully,
- the applicable validation passes, or
- further progress requires user input.

Do not consider the implementation complete while avoidable build or compilation errors remain.

## Using Sub-Agents

Prefer performing all implementation work on the main execution thread.

If the harness supports sub-agents, they may be used for isolated tasks such as:

- Diagnosing compiler or build failures.
- Investigating framework or API usage.
- Researching unfamiliar libraries.
- Exploring implementation alternatives.
- Performing independent analysis.

Only spawn sub-agents when doing so provides a clear efficiency benefit.

Do not fragment implementation unnecessarily.

---

# Phase 5 — Validation

Run the repository's standard validation workflow.

Use the project's existing commands for:

- formatting,
- linting,
- type checking,
- testing,
- building,
- and any other standard verification steps.

Resolve validation failures before continuing whenever possible.

---

# Phase 6 — Deployment

If:

- validation completed successfully,
- the repository is configured for Vercel,
- and deployment is appropriate for the current workflow,

deploy using the project's standard Vercel deployment process.

If deployment fails:

- report the deployment failure,
- include any useful diagnostic information,
- continue to the final summary.

Do not repeatedly retry failed deployments without a reason.

If the project is not configured for Vercel, skip this phase.

---

# Final Summary

Summarize:

- The feature that was implemented.
- Significant implementation decisions.
- Any assumptions made.
- Validation performed.
- Remaining work or known limitations.
- The deployment URL, if deployment succeeded.

---

# Principles

- Plan before writing production code.
- Clarify unknown requirements early.
- Keep the task list accurate throughout development.
- Prefer completing features end-to-end before stopping.
- Treat compilation and build failures as implementation work, not final output.
- Prefer the main execution thread; use sub-agents only when they provide a clear benefit.
- Validate before deployment.
- Never deploy work that failed validation.
- Respect the existing architecture and project conventions.
- Prefer maintainable, incremental changes over unnecessary rewrites.
```
