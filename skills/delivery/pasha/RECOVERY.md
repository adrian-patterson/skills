# Resume the manager

After compaction, restart, takeover, missing reports, or interrupted workers, complete this sequence before dispatching or accepting:

1. Read the durable milestone, authority order, operating limits, acceptance records, and board path. Locate the existing board through those records or an active handoff, not by creating a replacement.
2. Query native agent and workspace state when available, including archived runtime records. Join unit and attempt metadata to saved handoffs. Read governing decisions and reports awaiting acceptance.
3. Reconcile each live handoff with its actual runtime worker and workspace. A finished agent without a schema-valid report is unresolved. A missing report, idle label, or archived conversation alone does not prove termination.
4. Check Git for reported, integrated, and released revisions independently. Legacy posts without current schema identifiers are historical evidence only; never use their filenames alone to infer live grants.
5. Establish the exact next dispatch, wait, acceptance, integration, recovery, or user decision. Update the durable milestone only when that reconciliation changes meaningful project state.

Completion criterion: pending acceptance, live grants, authority, limits, revisions, and next action are reconciled against their owning systems. A conversation summary alone establishes none of them.

# Recover an interrupted attempt

1. Match the handoff to the native runtime worker and workspace. Inspect actual status and recent activity when available. If the attempt has not reported and can safely continue, resume the same attempt through native messaging; use guaranteed or queued delivery when the instruction must arrive.
2. If it cannot continue, establish that the worker and its commands have stopped before reopening its boundary. Keep the boundary reserved while termination is uncertain.
3. Inspect the branch, commits, uncommitted changes, surviving artifacts, and tracker state. Preserve recoverable work and distinguish verified results from unverified changes. Missing temporary files are missing evidence.
4. Obtain a final report when the worker can provide one. Otherwise append a manager recovery decision and its durable copy. Name the handoff, termination evidence, surviving revision and workspace, verification gaps, and remainder. Do not impersonate the worker or infer acceptance from a closed tracker item.
5. A retry after a report or recovery decision gets a new attempt and identity. Reuse the workspace when its preserved state is useful, but create a fresh agent context and carry the prior report or recovery decision. Accept only through normal verification and integration checks.

Archive the old agent or workspace only after every recoverable revision and artifact is preserved and no live boundary depends on it.
