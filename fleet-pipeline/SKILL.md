---
name: fleet-pipeline
description: Orchestration pipeline for running a fleet of LLM subagents that reverse-engineer Pony repos - spawn contracts, personal-verification audits, record folders, and bug-report discipline. Load when orchestrating multi-agent repo studies, auditing a subagent delivery, or drafting an upstream bug report from subagent findings.
disable-model-invocation: false
---

# Fleet Pipeline

A battle-tested loop for one orchestrator + many subagent "ponies"
studying Pony repositories. Battle scars included: three fabricated
deliverables caught, four false "confirmed bugs" refuted, two 429
model-collisions, one dirty pristine clone. The rules below exist
because each was violated at least once.

## The record lifecycle

One unit of work = one RECORD (a repo study). Statuses live on disk in
the record's `CONTEXT.md` frontmatter-style lines; never in chat
memory.

```
queued -> spawned -> delivered -> audited -> verdict
```

Verdicts: `posted(#N)` (real bug, issue filed), `draft-ready`,
`refuted` (claims false), `no-bugs` (clean, probes executed),
`fixed-upstream`, `study` (research-only record).

A failed audit STOPS the record: respawn with the failure evidence
appended to the prompt. Never hand-fix a pony's deliverable — the fix
hides the failure mode you need to teach the next prompt.

## Spawn contract (every prompt carries all of these)

See [references/spawn-contract.md](references/spawn-contract.md).
Highlights:

1. **File inventory first**: the prompt opens with the VERIFIED list of
   actual files in the target package. A pony that "studies" a package
   it never opened delivers fiction (real incident: 421-line "HTTP
   client" written for a 7-file Link-header parser).
2. **Clone sanctity**: zero writes under the pristine study clones;
   probe harnesses live in the record dir, compiled with `-p` against
   the clone. Audit step zero: `git status` the clone.
3. Skills to load first (pony-skills, pony-ref, pony-code-principles,
   pony-comments, pony-prose, pony-test-design; pony-debug for parser
   repos), early+incremental file writes, leave everything compiling.
4. Anti-fib clauses: never blame the compiler without a minimal repro;
   VERIFICATION.md lists only files that EXIST and output captured THIS
   session; the final report must AGREE with the files on disk.
5. Bug-hunt deliverable with an EXECUTED probe table (see below).
6. Model mapping: heavy multi-file implementation -> largest model only;
   medium research -> mid models; never two heavy models concurrently
   (provider 429s kill both); announce sessionID + model receipt.

## Audit protocol (orchestrator's hands, never delegated)

See [references/audit-protocol.md](references/audit-protocol.md).
Order matters:

1. `git status` the pristine clone (contamination check).
2. Disk truth: file inventory parity with the report (names, line
   counts, timestamps).
3. Rebuild + rerun personally; compare against claimed outputs.
4. Open the unmodified upstream at every claimed file:line.
5. Re-run every behavioral claim with runnable repro + negative
   controls. **Positive-control rule**: before attributing a failure to
   feature X, re-run with X as the ONLY difference (real incident:
   "broken escapes" and "missing tchar" bugs were both caused by probe
   inputs missing a required parameter).
6. Environment controls too: a suite that "fails on this platform" may
   just need the right CWD (real incident: TLS tests load
   `assets/*.pem` relative to the working directory; from the repo root
   they were 334/334 green).

## Bug-report discipline

- Real + duplicate-checked -> issue draft (TITLE + BODY) in the
  record's `issue<N>/`, gold-standard sections: description, affected
  versions (version-scoped!), repro with captured output, expected vs
  actual, impact, same-class sweep, fix direction.
- Fake -> `BUG_VERIFICATION.md` with the refutation evidence.
- Platform-only -> platform template.
- A human posts; the orchestrator drafts and logs.
- "Reports are claims; experiments are verdicts." An auxiliary agent's
  "0 gaps / all equivalent" verdict was once overturned by hand-applying
  a mutant — equivalence claims get manual confirmation before
  acceptance.

## API drift

Pony 0.78 changed enough surface that trained-model habits fail
compilation constantly (`Promise.then` gone, keywords `then`/`until`,
recover-end, object-literal captures, String/Map/File API shifts...).
The maintained list: [references/0.78-api-drift.md](references/0.78-api-drift.md).
Paste it into every spawn prompt.
