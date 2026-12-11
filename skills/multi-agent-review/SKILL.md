---
name: multi-agent-review
description: Run independent T3 Code subagent reviews after implementing a single ticket or each ticket in an implement-spec session. Use when asked to apply this review workflow to implementation, fix valid findings, and get the revised code reviewed.
---

# Multi-Agent Review

## Identify the implementation context

Use the active request and workflow to choose the mode, even if the code has already been implemented.

- If the task is part of an active spec rollout with a ticket sequence or dependencies, load [Spec implementation](references/spec-implementation.md). This applies even when only one ticket is currently unblocked.
- If the request is scoped to one standalone ticket or change, load [Single-ticket implementation](references/single-ticket-implementation.md). A spec used as background for a standalone ticket still fits this mode.

If the scope is ambiguous and a push or another ticket depends on the distinction, ask which workflow applies before taking that action.

## Configure the review panel

Configure the panel once per implementation session before the first review. Reuse it for rereviews and subsequent spec tickets unless the user changes it.

1. Call `orchestrator_capabilities` to discover available child providers, model IDs, reasoning options, and permission modes. Use the actual provider-specific option IDs and values in `target.options`.
2. Ask both questions in one call using the available interactive question tool:
   - **Subagents** (multi-select). Offer GPT-6.3 Astra, the Google model recommended in the selected mode, and Claude Opus 5.5. Recommend Astra and the mode's Google model as the default pair. Allow the user to specify another catalog model. If the tool supports only one selection per question, offer the default pair and an available pair that includes Opus as presets, and accept a custom list in free text.
   - **Effort** (single-select). Recommend **medium** and show other supported options such as high, xhigh, or max. Accept a per-model override in free text.
3. Offer only models the catalog reports as available. If a preferred model is missing, identify it and offer any available same-provider alternatives for explicit selection. If a selected model lacks the requested effort, ask the user to choose one of its supported levels. Confirm the selected models and efforts before dispatching. Use at least two reviewers.

If delegation or a required permission mode is unavailable, state the blocker and surface any available options for the user to choose.

## Review the implementation

Use the selected mode's timing and permission settings. Run all reviewers independently in parallel with `delegate_task` and role `review`. Give each reviewer the ticket and acceptance criteria, the changed files or diff base and revision, and the verification already performed. If changes are uncommitted, use the shared workspace and explicitly identify the in-scope diff. Ask reviewers to leave the workspace and remote untouched.

Ask for actionable findings with file locations, impact, and evidence, plus an explicit pass or remaining objections. Follow each delegate's continuation instructions. Check the findings against the implementation and fix valid issues yourself. Run relevant checks and start a fresh review round with the same panel after any fix. Give each reviewer the revised snapshot, prior findings, and what changed. Create new delegate tasks for each round.

Finish the review when every selected reviewer signs off on the same implementation snapshot. If the panel stalls on an unresolved objection with no actionable change, surface the disagreement and pause that ticket. Report the review outcome and flag any missing sign-off.
