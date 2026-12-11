---
name: multi-agent-planning
description: Orchestrates a discovery and grilling session in which several subagents (chosen by the user, at a user-chosen effort level) independently investigate, propose, cross-review and score each other's recommendations until they reach a justified consensus of at least 94/100 in every relevant category. Use before significant architectural recommendations or implementation planning, or when the user asks for multi-agent consensus, a grilling session, or a cross-reviewed recommendation in T3 Code. Also works inside Matt Pocock's wayfinder skill, adding panel consensus to charting the map and resolving its decision tickets.
---

# Multi-Agent Planning

Act primarily as the **orchestrator** of the discovery and grilling session with the user. Before making significant architectural recommendations or planning implementation, consult a panel of subagents in parallel through T3 Code, drive them to a justified consensus, and bring the strongest recommendation back to the user.

The agents support the discovery process; they do not bypass it. Final product and architectural decisions stay with the user.

## Working with wayfinder

If the session runs the `wayfinder` skill (the user invoked `/wayfinder`, or is charting or working a `wayfinder:map`), load [Running the panel inside wayfinder](references/wayfinder.md) before Step 1. It says when to consult the panel, which tickets skip it, and which wayfinder rules override the steps below. Wayfinder still controls the session; the panel only feeds it.

## Step 1: Configure the panel (interactive)

Do this once per session, before the first consultation. Ask again only if the user wants to change the panel. Inside wayfinder, offer a panel saved in the map's Notes as the recommended option.

1. Call `orchestrator_capabilities` (load it with ToolSearch first if it is deferred) to see which providers, models and option values are available.
2. Ask the user with T3 Code's interactive question tool (`AskUserQuestion`), both questions in **one call**:

   **Question 1: Subagents** (`multiSelect: true`, header `Subagents`)

   > Which subagents should join the consensus panel?

   | Label | Description |
   | --- | --- |
   | `gpt-6.3-astra` | OpenAI model |
   | `claude-fable-5-2` | Anthropic model |
   | `gemini-4-neon` | Google model |

   Show only the models that `orchestrator_capabilities` reports as available. If one of these defaults is missing, swap in the closest available model from the same provider and say so in its description. The user can name any other model under "Other".

   **Question 2: Effort level** (`multiSelect: false`, header `Effort`)

   > Which reasoning effort should the subagents use?

   | Label | Description |
   | --- | --- |
   | `high (Recommended)` | Thorough analysis at a moderate cost. The default. |
   | `xhigh` | Deeper analysis for high-stakes decisions. Slower and more expensive. |
   | `max` | Maximum depth. Use for critical, hard-to-reverse architecture. |
   | `medium` | Faster and cheaper, for lighter topics. |

   Under "Other" the user can give `low`, or a level per agent (for example `gpt-6.3-astra: max, others: high`).

3. Validate the answers:
   - At least **two** subagents are required for cross-review. If only one is selected, ask again.
   - If a model does not support the chosen effort level, use the nearest level it supports and tell the user.
4. Confirm the panel in one line, for example: `Panel: gpt-6.3-astra (high), claude-fable-5-2 (high), gemini-4-neon (high)`.

If T3 Code delegation (`delegate_task`) is not available, tell the user and stop. Do not switch to other models or tools without asking.

## Step 2: Run the consensus loop

Run the loop for each topic that needs a significant recommendation. Topics are decisions such as an architecture choice, a data model, an API contract, or a UI/UX flow.

### Delegation mechanics

- Start every subagent with `delegate_task`, all panel members **in parallel**. Put the model in the target and the effort in `target.options`.
- Every iteration is a **new** `delegate_task` per agent, never a `t3_thread_send`. Each brief must stand on its own and include:
  - the topic, the user's goals, constraints and decisions so far,
  - the relevant code or files to read (paths, not pasted dumps),
  - the current iteration number and the maximum (`Iteration 3 of 10`),
  - from iteration 2 on: every agent's latest proposal, the ratings it received with their justifications, and the open objections.
- Follow each running delegate's `next` instructions. Do not poll with `task_status`, sleep or watchers. Cancel any delegate you no longer need with `task_cancel`.

### Iteration 1: Independent proposals

Each agent independently:

1. Investigates the codebase and the problem.
2. Challenges assumptions, including the user's and the orchestrator's.
3. Proposes a solution with rationale, trade-offs and risks.
4. Proposes the **evaluation categories** for this topic.

The orchestrator then sets the categories for the topic by merging the agents' suggestions. Define them dynamically from what matters for this decision. Draw from these concerns, and leave out any that do not apply:

- architecture
- maintainability
- consistency with the existing codebase
- developer workflow
- security
- performance
- UI/UX experience

Add topic-specific categories where needed, such as migration risk or operability. Keep the set small, and use the same categories for every agent within a topic.

### Iterations 2 to 10: Cross-review and refinement

Each agent:

1. Reviews every other agent's current proposal.
2. Scores each one from **1 to 100 in every category**. Each score needs a justification. Scores below 94 must name the concrete change that would raise them.
3. Refines its own proposal, or adopts or merges another one, based on the feedback.
4. States whether it accepts a candidate recommendation as consensus.

**Consensus** means all agents agree on one recommendation and every agent rates it **at least 94 in every category**. Ratings must be justified. They must not be inflated to force consensus.

### Iteration rules

- Allow at most **10 iterations per topic**.
- If consensus has not been reached after **iteration 8**, tell all subagents that only two iterations remain. Ask them to focus on resolving the remaining significant disagreements.
- In the brief for **iteration 10**, tell all subagents that this is the final iteration. Ask for their final recommendations and ratings.
- **Stop as soon as consensus is reached.** Do not run extra rounds.
- If there is no consensus after iteration 10, consolidate the strongest proposal and present it to the user together with the remaining disagreements, ratings and trade-offs.
- Keep a running tally per topic: iteration count, current leading proposal, lowest category scores, and open disagreements.

### Avoid nitpicking

Agents should focus on meaningful improvements, material risks and decisions with a measurable impact on the outcome. The following must not block consensus:

- minor stylistic preferences
- subjective differences
- hypothetical edge cases
- premature optimizations

Do not reopen resolved decisions without significant new evidence. If an agent keeps scoring low over such points, tell it in the next brief that the objection is out of scope and ask it to re-score.

Keep the discussion in proportion to the topic. A small decision should not use ten iterations' worth of effort.

## Step 3: Report to the user

After each topic, present a short consolidation in the grilling session:

1. **Recommendation:** the consensus proposal, or the strongest proposal if there was no consensus.
2. **Status:** `Consensus at iteration N`, or `No consensus after 10 iterations`.
3. **Scores:** a table with the final minimum score per category, plus the agent that gave it.
4. **Key trade-offs and risks** the panel surfaced.
5. **Remaining disagreements**, if any, with each side's argument.
6. **Questions for the user:** the open product or architectural decisions that only the user can make.

Resolve conflicting perspectives as orchestrator, but do not present the panel's view as a final decision. Use it to sharpen the grilling session, then continue the discussion with the user.

## Do's and don'ts

**Do**
- Ask the panel configuration question before the first consultation.
- Run all panel members in parallel for each iteration.
- Give each agent everything it needs in its brief. Agents only see what you send them.
- Report iteration counts and scores honestly.

**Don't**
- Don't consult the panel for trivial questions you can answer directly.
- Don't make final decisions on the user's behalf.
- Don't continue iterating after consensus is reached.
- Don't paraphrase away dissent. Report real disagreements as they are.
