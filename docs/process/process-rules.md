# Process Rules (Anti-Drift Discipline)

Date: 2026-03-01  
Project: chunkvault  
Status: Normative

## Purpose

Prevent:

- Architectural erosion
- Silent spec changes
- Inconsistent naming
- Hidden crypto deviations
- Accidental public contract changes
- “Temporary” hacks that become permanent

These rules apply to all commits.

---

# 1. Public Contract Freeze Rule

The following are considered PUBLIC CONTRACT:

- Manifest format
- Wire format (HTTP + encoding rules)
- ID lengths and encodings
- Crypto suite defaults
- DB schema
- Accounting semantics

You may NOT change any of these without:

1. Updating corresponding doc.
2. Explicit commit message referencing the doc.
3. Version bump (manifest_version or migration).
4. Test updates.

If you forget to update docs, the PR is invalid.

---

# 2. One Concern Per Commit Rule

Each commit must change:

- One subsystem.
- Or one doc.
- Or one refactor.

Never mix:

- DB schema change + crypto change.
- Wire format change + accounting change.
- Refactor + feature.

This keeps regressions traceable.

---

# 3. Commit Message Structure (Mandatory)

Format:

```
:

Why:

- short explanation

Impact:

- public contract affected? yes/no
- manifest_version change? yes/no
- db migration? yes/no
- wire change? yes/no
```

Example:

```
crypto: enforce nonce length validation

Why:

- prevent accidental short nonce misuse

Impact:

- public contract affected? no
- manifest_version change? no
- db migration? no
- wire change? no
```

---

# 4. No Silent Behavior Changes

If runtime behavior changes but types do not:

- That still requires doc update.
- Especially for:
  - accounting increments
  - conflict behavior
  - GC timing
  - encryption flags

---

# 5. Schema Discipline

SQLite schema rules:

- Never modify existing table columns in-place.
- Add columns instead.
- Write migration.
- Bump `PRAGMA user_version`.
- Update `sqlite-schema.md`.

Never auto-recreate DB silently.

---

# 6. Crypto Discipline

You must NEVER:

- Change encryption algorithm mid-sprint.
- Change compression ordering.
- Change AAD construction.
- Remove integrity checks.
- Re-hash chunk IDs differently.

If crypto must change:

- Add new `crypto_suite` id.
- Keep old suite supported.
- Document migration path.

---

# 7. “Spec First, Then Code” Rule

If you need to change:

- Manifest structure
- AAD fields
- Wire headers
- Snapshot commit semantics

You must:

1. Update doc.
2. Commit doc change.
3. Then implement code in next commit.

Never code-first for contract changes.

---

# 8. Forbidden Shortcuts

You may not:

- Disable encryption “temporarily”.
- Skip hash validation for speed.
- Bypass refcount logic.
- Bypass accounting accumulation.
- Hardcode dev-only behavior in production path.

Temporary debugging must be behind feature flag and removed before merge.

---

# 9. Test Gate Rule

No merge unless:

- All unit tests pass.
- All integration tests pass.
- Restore test passes.

If no tests exist for changed subsystem:
- You must add one.

---

# 10. Logging Discipline

Logs must:

- Include request_id.
- Never include plaintext.
- Never include keys.
- Never include decrypted content.
- Not log full manifests (size + privacy).

---

# 11. Code Review Self-Checklist (Before Merge)

Ask yourself:

- Did I change a public contract?
- Did I update the docs?
- Did I bump version if needed?
- Did I add/adjust tests?
- Did I preserve encryption default?
- Did I preserve atomic snapshot commit?
- Did I preserve accounting invariants?

If unsure: do not merge.

---

# 12. Architectural Guardrail

If at any point you find yourself saying:

- “I’ll just tweak this a bit…”
- “This is simpler if I ignore spec…”
- “We can clean it up later…”

Stop.

Either:
- Update spec properly.
- Or stick to spec.

No middle ground.

---

# 13. Refactor Window Policy

Refactors are allowed only:

- Between sprints.
- When no feature sprint is active.
- With zero behavior change.
- With full test pass.

Never refactor during a feature sprint unless absolutely required.

---

# 14. Branch Naming Convention

- `sprint-<short-name>`
- `fix-<short-name>`
- `refactor-<short-name>`
- `spec-<short-name>`

Never commit directly to main except documentation typo fixes.

---

# 15. The Prime Directive

Correctness over speed.
Spec over convenience.
Explicit over implicit.
Determinism over cleverness.

If you obey these rules, chunkvault will not drift.
