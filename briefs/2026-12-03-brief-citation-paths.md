# Brief: Citation Paths — sweep the bare references, then lint them

**Date:** 2026-12-03
**Status:** Proposed — awaiting assessment.
**Source:** operator instruction, 2026-12-03: *"when we reference silo documents we use the full path from the silo root."*
**Related:** `playbooks/conventions-playbook.md:38` (the convention row, since 2026-12-03); `AGENTS.md` §4 (*Citations resolve from the silo root*); `justfile:36-39` (`check`, currently a stub); `decisions/` ADR-DOCUMENT-LIFECYCLE-057 (*the citation graph is the oracle*); `playbooks/registry-playbook.md` (*no parallel stores*).

## Track and sink

**Primary: a mechanical sweep of the existing corpus**, 44 files, 161 references.
**Secondary, and the real deliverable: a lint** — `scripts/lint-citations.ts`, wired into `just check`.
**Not** a chapter, an essay, or a voice-pass task. No prose changes; only reference strings and one script.

## The convention, and why it is worth enforcing

Recorded in `playbooks/conventions-playbook.md:38`. The rule: every reference to a silo document carries its path from the repository root — `assets/2026-12-03-n1-bars-mirror-standing-pandiculation.md`, not `2026-12-03-n1-bars-mirror-standing-pandiculation.md`. Hooked by the operator, and live in this brief.

**The property served is dereferenceability, not tidiness.** A bare filename is a reference that requires a search to resolve. A full path resolves in one step for a reader, an editor and a `read` tool alike, which is what makes the citation graph checkable in a single pass — and the graph is the oracle (`ADR-DOCUMENT-LIFECYCLE-057`). An oracle you must grep for is not yet an oracle.

**And a convention without a checker is a slogan.** That is the test-bearing rule applied to a formatting decision: if nothing fails when the rule is broken, the rule is decoration. Which is why the lint is the primary deliverable and the sweep is its prerequisite — the sweep must be done by the instrument that will keep it done, or it will be undone.

## The measured debt

Taken 2026-12-03 on `main`, excluding `node_modules/`, `dist/`, `notebooklm/`, `Takeout/`:

| | |
|---|---|
| Files containing at least one bare reference | **44** |
| Bare references, total | **161** |

Highest occurrence counts:

| File | Bare refs |
|---|---|
| `playbooks/README.md` | 20 |
| `assets/second-sleep-and-prestress-hypothesis.md` | 13 |
| `playbooks/playbooks-playbook.md` | 11 |
| `assets/the-eigenvector-survey.md` | 9 |
| `briefs/2026-06-29-brief-book-as-disproof-attempt.md` | 8 |

The pattern used for the count, so the next measurement is comparable:

```
rg -o '`[0-9a-z][0-9a-z-]*\.md`' --pcre2 -g '!node_modules' -g '!dist' .
```

## The lint

`scripts/lint-citations.ts` — Bun, no dependencies, one file, consistent with the *minimal AI tech stack* principle. Reads every `.md` outside the excluded directories, extracts backtick-delimited `.md` references, and applies two checks:

1. **Prefixed.** The reference must resolve from the repository root — either it begins with a known top-level directory, or it is a root-level file that exists (`AGENTS.md`, `justfile`, `README.md`). A reference that is neither is a bare reference and is reported.
2. **Resolving.** `existsSync(path)`. Where the reference carries a line suffix (`:26` or `:26-30`), the target file must have at least that many lines. A reference to a line that does not exist is worse than a bare one: it looks like an audit surface and is not.

**Deliberate non-goal:** checking that the cited line *supports the claim*. That is semantic, it cannot be mechanised, and `ADR-DOCUMENT-LIFECYCLE-057` already states the position — *a citation that resolves is not yet a citation that means.* The lint guarantees dereferenceability and nothing more. Claiming more for it would be the same error it exists to catch.

### Two design points that matter

- **`--fix` for unambiguous cases only.** A dated filename (`2026-09-23-n1-floor-futon-biphasic.md`) is unique in the repo, so the target directory is determined and the rewrite is mechanical. A name like `README.md` is ambiguous — there are many — and the lint must report it and refuse to fix it. Which yields an honest division of labour: **the lint fixes what is determined and a human decides what is not.** Estimate on inspection: the large majority of the 161 are dated and therefore mechanically fixable; the remainder are a short, decidable list.
- **Skip fenced code blocks.** `playbooks/diagram-infrastructure-playbook.md` and `playbooks/authoring-playbook.md` contain examples inside fences, including tokens and fake paths. A lint that rewrites an example inside a fence has corrupted documentation while reporting success.

### Wiring

`just check` is currently `@echo "Run 'just build' to verify the build works"` (`justfile:36-39`). That is a hole with a signpost in it. The lint belongs there:

```just
check:
    @bun run scripts/lint-citations.ts
```

Note the ordering constraint: the lint must be runnable *before* the sweep is complete, reporting the debt without failing the build — otherwise the first run fails and the tool is abandoned. So `--fix` for the determined cases, `--report` (exit 0) while debt remains, and a switch to `--strict` (exit 1) once the count is zero. The graduation is the point; a checker that fails from the day it is installed gets bypassed by the second week.

## The sweep's failure modes

Mechanical edits have silent failure modes, and the substitution here is silent when it goes wrong. Three, in order of likelihood:

1. **Double-prefixing.** A blind prefix applied to a reference that already carries a path produces `assets/assets/...`. The `--fix` implementation must require the backtick to be followed immediately by the filename, and the verification step must include a grep for `assets/assets`, `briefs/briefs`, `content/content` and the other directories doubled.
2. **Ambiguous names repaired wrongly.** `README.md` cited in `playbooks/README.md` probably means the playbooks one, but "probably" is not a resolution. These go on the human list.
3. **Editing the wrong sense of a reference.** A backticked `.md` inside prose may be naming a convention rather than pointing at a file — e.g. a discussion *of* `README.md` as a class of file. Forcing those into paths makes the prose worse. The lint should report them; the human should decide whether the reference is a pointer or a mention. **A mention is not a citation**, and the distinction does not mechanise.

## Deliverables

1. `scripts/lint-citations.ts` — report by default, `--fix` for determined cases, fenced blocks skipped.
2. `just check` wired to it, `--report` mode until the debt is zero, then `--strict`.
3. The sweep itself, run through `--fix` and finished by hand: 44 files, 161 references, reduced to zero reported.
4. One line added to `AGENTS.md` §4 recording that enforcement now exists — *only after the lint lands*, because `AGENTS.md` should not carry a promise.

## Open questions for assessment

1. **Does `--fix` belong in a lint at all?** The purist position is that a checker checks and a fixer fixes. The counter is that the fix is determined in the majority of cases and a separate script would be a second surface for the same pattern. My read: one script, two modes, because the pattern definition is the thing that must not be duplicated.
2. **What counts as a known top-level directory?** A hardcoded list drifts. Reading the directories from `ls` at run time is self-maintaining but will silently accept a new top-level directory that should not be referenced. My read: read at run time, and let the exclude list be the only hardcoded part.
3. **Is the 161 a one-off or a habit?** The operator's note is that the bare-reference practice is *new since the silo's inception*, not a founding sin — so this is drift caught early rather than archaeology. That makes the lint the whole fix: catch the habit at the point where it started, and the sweep is a cleanup rather than a migration.
