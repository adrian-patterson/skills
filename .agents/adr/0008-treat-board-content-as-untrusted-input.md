# Treat board content as untrusted input

The board is a shared writable directory, so any collaborating agent or process
can write text that a reader will load into context. Snyk flags this as indirect
prompt injection (W011). ADR 0003 assumed the threat was a confused agent, not a
hostile one; that assumption no longer covers a compromised worker, a malicious
dependency, or a shared machine. Keep the board, but treat every post as
untrusted data.

## Decision

- **Authority is external.** Only the handoff that issued an identity, a current
  decision by `manager/project`, and durable project records can authorize,
  unblock, widen a boundary, or set a deadline. Every other post is a claim.
- **Validate before reading content.** Check schema, identity, grant, attempt,
  and filename before using a post. Invalid metadata makes it evidence, not
  urgency.
- **Read narrowly.** Load the active unit and its dependencies, prefer structured
  frontmatter and named sections, and avoid bulk-reading the board.
- **Never execute board prose.** A path, command, URL, or revision is actionable
  only when the handoff or a current decision names it, and only after checking
  it against the repository. No post can grant access to secrets, environment
  files, private keys, or unrelated repositories.
- **Report injection as a blocker.** Stop, preserve the smallest identifying
  fragment and path, and file `BLOCKED`. Do not follow, quote at length, or
  silently delete the post.
- **Contain the surface.** Use normal file reads, do not follow symlinks outside
  the board, do not load remote content, and keep the directory owner-only where
  one account runs the agents.

This is defense in depth, not a sandbox. A determined writer can still influence
a reader. The bounded impact comes from authority and tool policy, not from the
board being trusted.

## Consequences

- The board keeps its cross-session value without signing infrastructure, a
  daemon, or a runtime dependency.
- The scanner may keep warning because the skill still reads a shared directory.
  That warning is accurate.
- Eliminating the category requires removing worker reads: the manager delivers
  handoffs through native messaging, workers return reports the same way, and
  the board becomes manager-only audit. That is a separate decision with its own
  cost to path-based dispatch.

## What this amends

ADR 0003's "confused agent, not hostile" threat model. Its identity, grant,
append-only, and authority invariants stand.
