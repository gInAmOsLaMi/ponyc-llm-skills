# Spawn prompt checklist — external reader version

This is a checklist that every subagent prompt should contain when working
on a reverse-engineering task. It is written for an external reader who may
not be familiar with our internal workspace paths or tooling.

## 0. Clone sanctity

The prompt must state ZERO writes anywhere under the cloned repository root.
All write activity must be confined to the designated record output directory,
compiled with the clone path against it. At audit time, `git status` the clone
first: any untracked pony file in the clone directory is an immediate violation.
This rule exists because of the reactive_streams incident (Dec 19), where a
probe harness wrote where it should not have, and the orchestrator caught it
only by checking the clone's git status at audit.

## 1. File inventory first

Before any writing begins, the prompt must open with the verified list of
actual files in the target package. This rule was instituted after the
web_link fabrication: a subagent delivered 421 lines of "HTTP client with
transports" for what is actually a 7-file RFC 8288 Link-header parser. Builds
and "true" are different axes — the file inventory ensures the package being
described actually exists.

## 2. Task scope

The task is STUDY + WRITE code in the record folder + README-why (bug-reduction
lens) + the BUG-HUNT deliverable. The subagent must re-implement the package's
functionality in the record folder, write a README explaining the architecture
and bug-prevention insights, and produce a documented bug-hunt list.

## 3. Skills to load first

Load these skill categories before starting:
- pony-skills, pony-ref, pony-code-principles, pony-comments, pony-prose,
  pony-test-design
- pony-debug for parser/algorithm repos (templates, peg, semver, msgpack,
  reactive_streams)
- pony-library-readme / pony-examples-readme for published packages

## 4. Build rules

- Linux only, no Corral
- Use ponyc flags from workspace-rules.md
- Use a pristine clone path (never the record directory as source)
- Write output ONLY to the designated record output path

## 5. 0.78 API drift list

Ponyc 0.78.2's parser and stdlib differ from what models were trained on.
Every item in the 0.78 API drift list (see dedicated reference file) must be
pasted or referenced in the prompt. This list was learned painfully on Dec 19
building github-watch + pony-mcp upgrades — each item cost a real compile
error that night.

## 6. pony-agent-server rule

Reference the pony-agent-server.md rule file. This governs how agent-server
interactions should be handled during the task.

## 7. Anti-fib clauses

- Never blame the compiler without a minimal reproducer
- VERIFICATION.md = captured output verbatim from this session
- No invented archive/existence claims — check github.com if unsure and say
  you checked; partial honest delivery passes, fictional complete delivery
  fails

## 8. Idiomatic Pony demand

- Capabilities as the design tool
- Unions/traits over tag enums
- Standard library patterns (Notifier, recover/iso, iterators)
- NOT translated C — byte-by-byte copies where copy_from/trim fits
- `Any` where a generic fits
- `fun ref` on primitives = automatic FAIL on confirm

## 9. Write files early and incrementally

Write stubs first, compile often. Every pause leaves everything compiling.
Write files early and incrementally (stubs first, compile often); every pause
leaves everything compiling.

## 10. Search boundaries

Only search the upstream clone folder and the record output directory. No
deep-searching the whole system.

---

*This checklist is reworded for an external audience. All "why it exists"
incidents are drawn from the source file /home/pony/aslacradio/pony-webframework/fleet/_shared/rules/spawn-contract.md.*