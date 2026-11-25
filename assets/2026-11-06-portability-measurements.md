# Portability measurements — what a bound one-file volume would cost

*Persisted 6 November 2026. Written by an okuda session at the operator's request
and landed here as a **message**, not a shared file: the receiver owns this copy
and its commit. Raw material — no voice pass has run. It is a measurement record,
so it deliberately does not re-derive what `decisions/` has already decided: read
`012` and `011` first, then use the numbers.*

---

## Why it exists

okuda's `cahier` binds a document and its one-hop references into a single HTML
file. The operator asked whether the book could be one. Answering that needed
numbers about this repo that nobody had taken, so they were taken. They live here
so the next session measures rather than re-derives.

**What this is not:** a decision, a proposal to adopt a second pipeline, or a
re-litigation of ADR-009/011/012. If you are about to argue that the `:::`
dialect is a portability tax, read `012` §2 first — it is already argued there,
and better.

## Already on record — do not re-derive

| Record | What it settles |
|---|---|
| `decisions/011` §2 | The LaTeX source is the truth; the renderer is downstream of it and KaTeX never modifies it. Three consumers: KaTeX, Wolfram, the reader. |
| `decisions/011` §4 | KaTeX gaps: no equation numbering, no automatic line-breaking, `throwOnError:false` ships a broken equation silently. 225 expressions already extractable (`scripts/extract-display-equations.ts`). |
| `decisions/012` | **The gap is assembly** — nothing composes N documents into one ordered volume. §1 manual anchors, unverified (`build.ts:277`); §2 the dialect is not Markdown; §3 inline SVG has no native LaTeX. |
| `decisions/009` | `marked` + KaTeX retained against Sätteri. |

The measurements below confirm `012` §1–§3 **from outside** — a different repo's
renderer, a different afternoon. That corroboration, plus four byte counts, is the
whole of what they add. They overturn nothing.

## The measurements

Taken 2026-11-06 on `main` @ `187a656`, working tree clean. `dist/` was **not**
rebuilt for this record; its files carry the 2026-10-20 mtime, matching HEAD.

| # | Measured | Value | Instrument |
|---|---|---|---|
| 1 | Manuscript: `briefs/chapter-*.md` + `appendix-*.md` | 25 files, 177,674 B | `wc -c` |
| 2 | Display maths in the manuscript | 41 `$$` blocks | `rg -c '^\s*\$\$'` |
| 3 | `:::` blocks in the manuscript | **0** | `rg -o ':::[a-z-]+'` |
| 4 | Links from a manuscript file to another source | **0** | `rg -o '\]\([^)]*\.md\)'` |
| 5 | Links from `content/` to another document | **56 — all `.html`, all root-relative** | `rg -o '\]\([^)]*\.html\)'` |
| 6 | Built pages | 104 `.html`, 2,107,881 B | `ls`, `wc -c` |
| 7 | Built pages carrying inline `<svg>` | 10 of 104 | `grep -l '<svg'` |
| 8 | KaTeX's bill | `katex.min.css` 23,826 B + `dist/fonts/` 1.1 MB | `ls -l`, `du -sh` |

## The load-bearing pair

Findings 4 and 5 are one fact: **the book's graph is authored as URLs into the
compiled artefact.**

```
content/part-04-detective-case-files.md
  /chapter-20-the-clavicular-fuse-and-the-tensor-of-impact.html
```

A source file naming its sibling's *build product*. The manuscript itself is 25
disconnected leaves with no links of any kind. So no consumer of the sources — a
cahier, an ePub, pandoc, Sphinx, anything — can resolve the book's edges without
rewriting them, because **the edges do not exist over the sources.**

This is `012` §1's unverified-anchor problem in the form that bites a second
consumer, and it is the cheapest obstacle on the list to clear: a path that names
a source instead of an artefact is a one-line edit in `content/`, and a graph of
sources is a thing a gate can check. Contrast `011` §2, which already holds the
right principle one level down — the LaTeX source is the truth and the renderer is
downstream. The book's *links* are the exception that still points downstream.

## What the asking medium cost

Measured by rendering `content/01-riemannian-geometry.md` through okuda's
CommonMark + unicode-glyph pipeline (`cahier`):

- **A `$$…$$` block survives as literal LaTeX** — 64 raw `\word` command tokens
  against 11 translated Greek glyphs in that chapter. okuda's maths instrument is
  glyph substitution for *inline* spans; display maths is neither inline nor
  single-line, so it passes through untouched.
- **KaTeX cannot travel.** 23,826 B of CSS and 1.1 MB of fonts are the price of
  the current route (measurement 8). A single-file medium must carry them — and
  stop being one file — or pre-render to MathML/SVG, whose size is **not measured
  here.** That is the open number, and the decision under it is `011`'s, not a
  consumer's.
- **The HTML product is not importable.** Point a markdown-only renderer at
  `dist/00-table-of-contents.html` and it reports success while producing a nested
  document: `<!DOCTYPE html>`, its own `<head>`, its own `<style>`, and a
  `<link rel="stylesheet" href="katex.min.css">` that resolves to nothing.

## Open questions, each with its test

1. **Publish the graph as data.** Should the build emit the manuscript's document
   graph (source path → source path) beside the HTML? *Test:* name a consumer that
   resolves it. If none exists this year, it is a structure for nobody — do not
   build it.
2. **Maths in a second medium.** Pre-render, or refuse to leave HTML? *Test:* the
   byte size of a KaTeX→MathML pass over the 225 expressions. If it is under the
   KaTeX bill, the pre-render is free and the question closes.
3. **Is "one file" a fifth trigger for `012`?** That record lists four triggers for
   revisiting the pipeline — a print artefact, ePub, cross-reference integrity at
   scale, and the `:::` dialect ceasing to pay for itself. None of them is *a bound
   one-file volume*, which is what was actually asked for. *Test:* does a reader
   need the book with no network and no build? If yes it is a trigger and `012`
   should say so; if it is a convenience, it is not one.

## Related, in the other silo

- **The cahier is not a ready consumer.** okuda's `cahier` has no input contract:
  a non-markdown main document is parsed as markdown and reported as success
  (`scripts/html-package.ts:567`), while the terminal's own rule for the same
  file — `isWholeFileFence`, `src/render.ts:1172` — goes uncalled. Filed there as
  `td-f944c5`, not here, because it is theirs to fix. Until it is, do not evaluate
  the cahier by pointing it at `dist/`.
- **The transfer lessons** are `docs/2026-11-05-lessons-from-the-port.md` in
  okuda. Only the quiet-failure lesson bears on this repo, and `012` §1 already
  states it.

## Boundary

The numbers are a reading of one tree on one day, not a property of the repo —
re-run them rather than trusting them. 4 and 5 are exhaustive counts over the
named directories; 8 is a `du` on this machine; 6 and 7 are of a build that was not
rebuilt for the record. The rendering observations are one chapter and one
consumer, and they are observations of a defect in the *consumer* as much as of
this repo: `:::` turned out to be absent from the manuscript (measurement 3),
which corrects an earlier over-claim made in conversation this same session — the
dialect taxes `content/`'s demos, and the obstacle is `$$`, not `:::`.
