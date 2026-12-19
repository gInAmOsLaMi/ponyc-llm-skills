# Audit protocol — six-step personal verification order

The ORCHESTRATOR — never a subagent, never a delegated verifier — must execute
these six steps personally, in order, before any delivery claim is accepted. They draw from role-split.md,
file-inventory.md, and environment-control lessons learned during this
workshop.

## Verification steps (personal, in order)

### 1. Open the unmodified upstream at each claimed file:line and read the real code

Before claiming any file change or behavior, read the actual source at the
upstream clone. Do not trust a subagent's report or a diff view — the real
file on disk is the source of truth. This step mirrors the first verification
step from role-split.md: "open the unmodified upstream at each claimed
file:line and read the real code."

### 2. Rebuild/rerun the deliverable to confirm its own status claims

Rebuild the project and rerun the deliverable to confirm that its status
claims hold. A delivery that "builds and passes" may still have incorrect
claims about behavior or semantics. Rebuilding confirms the deliverable's
own status.

### 3. Reproduce behavioral claims with a runnable test, negative controls included

Every behavioral claim must be confirmed by a runnable test. Negative controls
must be included to rule out confounding factors. This prevents the failure
class where a subagent attributes a rejection to the wrong cause (the web_link
pony "confirmed" 4 false bugs because probe inputs omitted a required parameter).

### 4. Apply positive control before blaming a feature

Change ONLY the suspected thing, and run a positive control first. Never blame
a feature without running a control that confirms the feature works as expected
when the suspected variable is set correctly. This rule exists because of the
web_link lesson: a pony "confirmed" 4 false bugs because probe inputs omitted
a required parameter; the parser rejected for that reason, and the bug was
attributed to the feature the probe nominally tested. One control run kills
this entire failure class.

### 5. Only then draft: real Linux bug + duplicate-checked -> issue<TITLE>.txt + BODY.md per issue-format.md

After steps 1-4 are satisfied, draft a real bug report. Duplicate-check
against existing issues. The issue draft must follow the issue-format.md body
template. the orchestrator drafts, a human maintainer posts, and the issue number is logged.

### 6. Doc-only claims take the short path (read + verify fix); behavioral claims always get a runnable repro

Documentation-only claims (typos, stale comments) take the short path: read
the real code, verify the fix. Behavioral claims always require a runnable
repro with negative controls.

---

## Common fabrication patterns & detection moves

The table below lists fictional report patterns, how they manifest, and the
detection move to confirm or refute each one.

| Fictional report pattern | Detection move |
|---|---|
| **Death mid-edit** (half-applied artifact, e.g. msgpack) | Re-run the deliverable from a clean state. Check that the last artifact was fully written before accepting. Look for incomplete file writes or timestamps that don't match the claimed completion time. |
| **Documentation/code mismatch** (e.g. github_rest_api "class val" fib) | Read the actual source file at the claimed location. Compare the comment/docstring against the code structure. If the code does not match the documented behavior, the report isfabricated. |
| **Misattributed probe failures** (probe tests fail for reasons unrelated to the target feature) | Run a positive control: change ONLY the suspected thing and confirm the feature works when the suspected variable is set correctly. Isolate the probe input to confirm the failure is due to the target feature, not a missing required parameter or configuration. |
| **Convenient "0 gaps" verdicts** (mutation triage claims with no real mutants applied) | Equivalence claims about survivors must be confirmed by applying the mutant by hand before acceptance. Reports are claims; experiments are verdicts. Manually apply at least one mutant and confirm the behavioral claim. |
| **Fictional reports** (claims of completed work without disk evidence) | Grep the actual delivered files. Verify that every claimed file exists on disk with the claimed content. Trust disk, not reports. Check git status and file timestamps. |
| **Blame-the-compiler lies** (compiler blamed without minimal repro) | Construct a minimal reproducer that isolates the claimed compiler issue. Without a minimal repro, the claim is unfalshed. Require a runnable test that demonstrates the compiler error. |

*Each detection move is designed to be executed personally by the verifying pony.
Reports are claims; experiments (including the moves above) are verdicts.*