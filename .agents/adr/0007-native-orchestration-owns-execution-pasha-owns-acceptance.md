# Native orchestration owns execution, Pasha owns acceptance

Pasha's file board proved useful for bounded delegation, but its manual runtime
tracking, peer messaging, and routine acceptance decisions duplicated state and
consumed manager attention. Agent orchestrators now commonly supply agents,
isolated workspaces, runtime status, follow-up messages, and completion
notifications. Keep Pasha's handoffs, reports, and independent acceptance;
prefer those native execution and messaging capabilities when available.

ADR 0001 stands unchanged. Packaging stays harness-agnostic: skills are plain
directories, with no vendor manifests, product-specific orchestration
instructions, or dependencies on another skill set. This protocol depends on capabilities, not a
product. An orchestrator lacking one supplies the documented path-based or
human-relay fallback instead.

## Decision

**Each fact has one owner.**

- **The orchestrator** owns live agents, workspaces, runtime status, native
  messaging, and notifications when it supplies them.
- **Pasha** owns grants, boundaries, reports, recovery, and acceptance rules.
- **Git** owns changes, tested revisions, and integration state.
- **The project's durable tracker, specification, or ADRs** own milestones,
  acceptance records, binding decisions, and final unit status.
- **Artifact storage outside the board** owns logs, screenshots, bundles,
  snapshots, and other large evidence.

Native runtime metadata may index a unit, attempt, handoff, grant, and base
revision. It is a pointer to authority, not the grant itself. A finished agent
is only a finished runtime activity: it does not prove that a valid report
exists, that the work is accepted, or that a revision is integrated.

**The board shrinks to three post types: handoff, report, and decision.** General
notes and peer messaging are removed. Workers put discoveries in reports and the
manager routes relevant findings through native messaging when available, or
through the next dispatch or human relay otherwise. An urgent objection stops
the affected work and returns `BLOCKED`; only the manager rules and interrupts
or resumes other workers. Routine acceptance is a structured durable receipt in
the tracker or PR, not another hand-written board decision. Board decisions
remain for authority calls, operating limits, and recovery.

Attempt state, acceptance, integration, and release are separate facts. A valid
report or recovery decision closes an attempt. Acceptance requires the
handoff's specified verification and integration state, so integration may
precede acceptance. Release never implies acceptance, and acceptance never
implies release.

The board has no hand-maintained README checkpoint. Resume by joining the
durable milestone and acceptance records, available runtime state, Git
revisions, and board posts. New posts use versioned, strict envelopes. Legacy
posts remain historical evidence and are not migrated or used alone to infer
live grants.

This change uses existing orchestrator capabilities rather than building a
board service, plugin, or control tool. Schema checks are a manager
responsibility in this phase. A custom validator or control tool is a later
change with its own scope, not a hidden requirement for using this protocol.

## What this supersedes

- ADR 0003's four post types, peer messaging, and deferred notification seam are
  superseded. Its issued identities, bounded grants, append-only evidence, and
  manager authority stand.
- ADR 0005's acceptance-as-a-board-decision storage rule is superseded.
  Acceptance remains a separate, evidence-backed manager act.
- ADR 0004's durable-decision rule and ADR 0006's bounded parallelism and
  recovery rules stand.

## Invariants this creates

- One active manager session dispatches and accepts at a time. Management is
  handed over explicitly before another session acts.
- Native messaging is preferred when available. The protocol never assumes a
  particular tool name or messaging API.
- Runtime completion is never report validation, acceptance, integration, or
  release.
- Every live runtime worker resolves to a handoff and issued identity. Every
  report resolves to its handoff.
- New posts carry the current schema identifier and canonical fields. Invalid
  reports do not close attempts.
- Acceptance is recorded durably with evidence and the required integration
  state. Routine runtime transitions create no decision prose.
- Workers report discoveries; only the manager routes work, changes boundaries,
  or allocates more agents.
- A retry after a report is a new attempt. Continuing an attempt that has not
  reported may reuse the same agent and workspace.
- Workspaces and branches are preserved until their recoverable state and
  required integration are secured.
- The board contains coordination artifacts only and remains ephemeral.
