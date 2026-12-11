# Running the panel inside wayfinder

Load this when the session runs Matt Pocock's [`wayfinder`](https://github.com/mattpocock/skills/blob/main/skills/engineering/wayfinder/SKILL.md) skill, which the user starts with `/wayfinder`. Wayfinder charts a large effort as a **map** issue (label `wayfinder:map`) of **decision tickets** on the issue tracker and resolves one ticket per session.

Wayfinder controls the session. It decides which ticket is worked, what counts as resolved, and how the tracker is updated. The panel adds cross-reviewed recommendations at the points listed below. Everything else in wayfinder runs unchanged.

## Ground rules

These wayfinder rules take precedence over the consensus loop:

- **HITL stays human.** On `grilling` and `prototype` tickets, the user answers. The panel prepares recommendations and sharper questions. It never answers on the user's behalf, and a panel consensus never closes a HITL ticket by itself.
- **Plan, don't do.** Tell every delegate that it plans and must not write product code, push branches or edit the workspace. The only exception is a research delegate that writes findings to its `research/<name>` branch (see below). If the map's **Notes** carry execution into the map, ask the user to confirm that before you brief delegates to build anything.
- **The orchestrator owns the tracker.** Only the orchestrator claims, comments on, creates, wires, closes or edits issues. Delegates may read the tracker but never write to it. This keeps the claim and the Decisions-so-far index consistent while other sessions edit the tracker concurrently.
- **One ticket per session.** A topic in the consensus loop is the current ticket's question. Do not use the panel to work a second ticket. Research tickets remain the only exception.
- **Refer by name.** In briefs and reports, refer to the map and tickets by their titles, with the link inside the name, never by a bare `#42`.
- **Scope is fixed by the destination.** Items in **Decisions so far** and **Out of scope** are settled. Agents may challenge them only with significant new evidence, and the orchestrator brings that challenge to the user rather than acting on it.

## Panel setup across sessions

Wayfinder sessions are short, so Step 1 runs at the start of almost every session. To make this faster:

- If the map's **Notes** record a panel (for example `Planning panel: gpt-6.3-astra, claude-fable-5-2 (high)`), offer it as the first, recommended option in Step 1. Still ask, because availability and the user's preference can change.
- After the first configuration on a map, offer once to save the panel in **Notes**. Save it only if the user agrees, and write nothing else into Notes.
- If a session's ticket does not need the panel (see the table below), skip Step 1 entirely.

## Where the panel applies

| Wayfinder step | Panel role | Panel output |
| --- | --- | --- |
| Chart: name the destination | None. The destination is grilled with the user only. | — |
| Chart: map the frontier | Breadth-first consensus on the map's shape | Proposed tickets, types, blocking edges, fog and out-of-scope items |
| Work: `grilling` ticket | Consensus recommendation before and during the grill | A recommended answer, options with trade-offs, and the questions only the user can settle |
| Work: `research` ticket | Optional parallel investigation with cross-checking | Verified findings with sources, and disagreements flagged |
| Work: `prototype` ticket | Optional review of the variants after they are built | Strengths, risks and gaps per variant. No winner is picked. |
| Work: `task` ticket | None. There is nothing to decide. | — |
| Work: after resolution | Optional, folded into the same loop | Proposed new tickets, fog graduation, out-of-scope candidates, and invalidated tickets |

### Chart the map

1. Name the destination with the user, exactly as wayfinder says (grilling plus domain-modeling). Do not consult the panel yet: the destination fixes the scope for every brief.
2. For **Map the frontier**, run the consensus loop with the topic "the map for this destination". Brief each agent with the destination, the user's goals and constraints, and the codebase paths to read. Ask each agent to propose:
   - the tickets that can be stated precisely now, each as a question with a `wayfinder:<type>` label (`research`, `prototype`, `grilling` or `task`),
   - blocking edges between those tickets,
   - the **Not yet specified** fog, kept coarser than tickets,
   - the **Out of scope** items, each with a reason.

   Use the categories that fit map quality: for example sharpness of questions, correct typing (no `task` that is really a slice of the build), scope fit with the destination, and dependency correctness. Add that the map should stay small and bounded, because over-charted maps go stale.
3. Present the consensus map to the user as part of the breadth-first grill. The user edits and approves it.
4. **If the panel finds no fog**, report that, as wayfinder requires, and ask the user how to proceed. Do not create a map.
5. Create the map and tickets yourself with wayfinder's create-then-wire passes, then fire the research subagents.

### Work a `grilling` ticket

1. Claim the ticket first, as wayfinder requires.
2. Run the consensus loop on the ticket's question. Brief agents with the destination, Notes, the gists of relevant Decisions so far (fetch full closed tickets only where needed), the ticket question and the relevant code paths.
3. Ask each agent to also list the questions that only the user can answer. Merge those questions into the grill.
4. Grill the user with the grilling and domain-modeling skills. Use the panel's recommendation as your recommended answer for each question, together with the panel status and any dissent. Keep the questions short: grilling fatigue is the main complaint about wayfinder, and panel output makes it worse if it is pasted in full.
5. If the user's answers invalidate the panel's premise, run another iteration with the user's decisions in the brief, or continue without the panel if the remaining question is small.
6. The ticket resolves on the **user's** decision. Write the resolution comment as wayfinder requires, and add one short panel line: status (`Consensus at iteration N` or `No consensus`) and any material dissent the user overrode.

### Work a `research` ticket

Wayfinder resolves research with a subagent that uses the `research` skill, and research is the exception to one ticket per session. You can keep that as is, or ask the user whether to research with the panel:

- Brief each panel member, in parallel, to resolve the same research question with the `research` skill. Give each one its own `research/<name>-<agent>` branch.
- Instead of 1–100 scoring, run one cross-check iteration. Each agent verifies the others' key findings against the cited sources and marks each finding as confirmed, disputed or unverifiable.
- Consolidate the confirmed findings on the ticket's `research/<name>` branch, with disputed points listed separately. Push the branches but open no PR, as wayfinder requires. Then record the resolution.

### Work a `prototype` ticket

Build the prototype with the `prototype` skill as wayfinder requires. When there are several variants, you may ask the panel to review them against the ticket's question. Present the review to the user. **The user chooses the variant.** Never let the panel or yourself pick one and close the ticket.

### After the resolution

Wayfinder asks for newly surfaced tickets, fog graduation, out-of-scope rulings and updates to invalidated tickets. When the panel ran on this ticket, ask the agents to propose these in their final iteration. Present them to the user, then apply the approved changes yourself with create-then-wire. Do not run a separate loop for them.

## Reporting

Use the Step 3 report from the main skill, with these changes:

- Lead with the ticket's name and type, and the map's name.
- Under **Questions for the user**, list the HITL questions this ticket still needs answered.
- Add **Map changes proposed**: new tickets, fog to graduate, out-of-scope candidates and tickets to update or delete.
- End the session the way wayfinder does: one ticket resolved, the map updated, then stop. When the map is clear, point the user to `to-spec`, not to implementation.
