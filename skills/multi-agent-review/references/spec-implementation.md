# Spec implementation

Recommend Gemini 4 Neon (`gemini-4-neon`) as the Google reviewer. Set `runtimeMode: "auto"` on every review and rereview delegate. If the current environment disallows that mode, surface the blocker before delegating.

For each ticket in the spec:

1. Implement the ticket, run its relevant checks, and push it through the spec's usual workflow. Start review after the push succeeds. Tell reviewers the pushed revision and the diff base for this ticket.
2. Fix valid findings and rereview the revised ticket. Give reviewers access to the exact revised changes in the shared workspace or in a local commit. Keep the final fixes local until all reviewers sign off.
3. Once every reviewer approves the final revision, push any remaining local changes and confirm the remote has the approved version. If the first push already contains the approved revision, it satisfies the final push requirement.
4. Continue with the next ticket whose dependencies are satisfied. If its prerequisite is the current ticket, wait until the current ticket has reviewer sign-off and its approved changes are on the remote.
