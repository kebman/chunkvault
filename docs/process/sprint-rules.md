# Sprint Rules

Date: 2026-03-01  
Project: chunkvault  
Status: Normative (applies to all future sprints)

## Purpose

Prevent:

- Scope creep
- Architecture drift
- Endless redesign loops
- Half-finished subsystems
- “Refactor before working” syndrome

chunkvault is a systems project (crypto + storage + accounting).
That means discipline > velocity.

These rules define how sprints work.

---

# 1. Sprint Structure

Each sprint MUST have:

1. A clear goal
2. A frozen scope
3. A written Definition of Done (DoD)
4. A test requirement
5. A hard stop

No sprint runs without those five.

---

# 2. Sprint Size

Maximum sprint duration:
- 1–2 weeks.

Maximum scope:
- One subsystem.
- Or one vertical slice.

Never both.

Examples of valid sprint scopes:

- “Chunk encryption + hash correctness”
- “Snapshot commit transaction + refcounts”
- “Basic HTTP chunk endpoints”
- “Snapshot accounting snapshot logic”

Invalid sprint scope:

- “Core engine”
- “Finish MVP”
- “Make it production ready”

---

# 3. Scope Freeze Rule

Once sprint begins:

- No adding new features.
- No redesigning already-accepted architecture.
- No speculative improvements.

If a new idea appears:
- Write it down.
- Add it to backlog.
- Do NOT implement it.

---

# 4. Design Change Rule

If during sprint you discover:

- Spec is flawed
- Manifest format must change
- DB schema wrong
- Crypto pipeline wrong

You must:

1. Stop.
2. Write a short decision doc update.
3. Explicitly mark spec as revised.
4. Then continue.

No silent spec changes.

---

# 5. Definition of Done (DoD) Requirements

Every sprint DoD MUST include:

- Code compiles.
- Tests pass.
- No TODOs in core logic.
- Logging present where needed.
- Docs updated if behavior changed.

And at least one:

- Integration test.
- End-to-end test.
- Reproducible manual test procedure.

---

# 6. Anti-Refactor Rule

You may refactor only if:

- It is required to finish sprint scope.
- It reduces complexity without expanding scope.
- It does not change public contracts.

You may NOT:

- Rewrite modules “because cleaner”.
- Replace libraries mid-sprint.
- Change crypto algorithms mid-sprint.

---

# 7. Hard Invariants Per Sprint

These must never regress:

- Chunk hash verification.
- Atomic snapshot commit.
- Accounting monotonicity.
- Encryption default-on.

If any regression appears:
- Sprint is blocked until fixed.

---

# 8. Branch Discipline

Each sprint:

- Create branch: `sprint-<short-name>`
- Merge only when DoD satisfied.
- No partial merges of unfinished subsystems.

Main branch must always:

- Compile
- Pass tests
- Be restore-capable

---

# 9. End-of-Sprint Ritual

Before merging:

1. Re-read:
   - `implementation-contract.md`
   - relevant architecture docs
2. Confirm no contract violations.
3. Run end-to-end restore test.
4. Tag commit:
   - `sprint-<name>-complete`

---

# 10. What We Do NOT Optimize Early

Until MVP complete:

- Performance tuning beyond obvious issues
- Fancy concurrency
- Sharing
- Payments
- Multi-node federation
- UI/UX polish

Correctness > features.
Simplicity > cleverness.
Shipping > theorizing.

---

# 11. MVP Exit Criteria

You are not allowed to declare MVP complete unless:

- You can:
  - Backup a directory.
  - Delete local directory.
  - Restore from server.
  - Byte-compare identical.
- Accounting shows non-zero correct values.
- Conflict scenario is tested.
- GC deletes unreferenced chunks safely.

Until that works, nothing else matters.

---

# 12. Guiding Principle

Every sprint must produce:

> A working, testable slice of the system.

Not a half-built abstraction.

Not an architectural experiment.

Not a diagram.

Working code or nothing.

