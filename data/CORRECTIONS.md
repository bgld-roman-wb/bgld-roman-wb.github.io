# Data corrections

This project applies a small set of **proposed corrections** to the dictionary
data at build time. They live in [`corrections.json`](corrections.json).

## How it works

- The professor's source spreadsheet, `data/current/dictionary.xlsx`, is
  **never modified.** Corrections are applied only in memory while the site is
  built, on top of the parsed spreadsheet.
- Each correction is a **hypothesis pending the professor's review**, recorded
  with a rationale in `corrections.json`. This file is the exact change-list to
  send the professor.
- When the professor incorporates a correction into a future snapshot, delete
  it from `corrections.json` — the build will then rely on the corrected source
  directly.

## Why this exists

The spreadsheet is a large, human-maintained dataset (~12,500 entries), so it
contains a few internal inconsistencies — mostly typos where a code is spelled
one way in the `GLOSSARY` sheet and another way in a lookup or paradigm sheet.
Left uncorrected, each such row loses a piece of its rendered entry (an
inflection table, a grammar label). Rather than wait for every one to be fixed
at the source before anything can go live, we apply well-evidenced corrections
now and track them transparently.

## Kinds of correction

- **Grammatical abbreviation additions** — a code used in `GLOSSARY` that is
  missing entirely from the `abbrs-gram` sheet (e.g. `INTR` / intransitive).
- **Grammatical abbreviation aliases** — a code that is a typo of one already
  defined in `abbrs-gram` (e.g. `INDECLold` → `INDECL-old`); the alias reuses
  the professor's own label.
- **Paradigm key aliases** — an inflection-paradigm key referenced in
  `GLOSSARY` that is a typo of a key defined in a `*-DECL` / `V-CONJG` sheet
  (e.g. `NME-i` → `NM-E-i`, affecting ~175 entries).
- **Paradigm DEU heading renames** — a row-2 heading in the DEU half of a
  paradigm sheet that differs from its INT twin, so the two halves of one
  paradigm no longer share a key (e.g. M-DECL `NM-E-i` in the DEU half vs
  `NME-i` in the INT half). Renamed by sheet + faulty heading text; reported as
  stale once the professor fixes the heading.
- **Cell overrides** — a single wrong `GLOSSARY` cell, too specific to
  express as a code alias, corrected by row + field (e.g. a DEU lemma whose
  hyphen sits one letter off, so every German-orthography form of its
  conjugation table was built on the wrong stem).

  **Always give an override its guards**: `expect` (the faulty value the cell
  must still hold) and `lemmaInt` (the row's ROMAN INT as it stands in the
  source). Row numbers shift between snapshots; with guards the build relocates
  the override to the one row that still matches, and skips it with a
  `stale-cell-override` warning once the professor has fixed the cell. Without
  guards a shifted override silently patches whatever word now sits on that row
  — this happened to the old row-1538 Word class override, which by the
  2026-11-19 snapshot was turning the adjective `breslún-o/-i` into a noun.

## The deploy gate

The build tolerates a small budget of **unresolved** errors
(`acceptedErrorBudget` in `corrections.json`) so the site can ship despite a
genuine long-tail of one-off data issues, while still failing loudly if a
future snapshot regresses badly (e.g. a shifted column producing hundreds of
errors). The full list of every remaining issue is written to
`src/data/generated/warnings.json` on every build.

## For the professor

All the corrections in `corrections.json` are proposed fixes to confirm and
fold back into the source spreadsheet, after which they can be deleted here.

The 2026-12-05 snapshot (verb contraction forms, new V-02a class) needed these
cell overrides:

- **DEU lemma hyphen of 18 V-02 verbs** (e.g. row 7 `ačá-vav`, DEU
  `atscháv-av` → `atschá-vav`): the hyphen sat one letter too far right, so
  every German-orthography form came out wrong (`atschávjs` instead of
  `atschájs`). Row 1444 also drops the accent on `ó` (`bóláv-av` →
  `bolá-vav`) to match INT.
- **Row 873** (`kommen lassen`): INT `aváv-vav` / DEU `aváv-av` → `avá-vav` in
  both columns.
- **Rows 6326 and 12011** (`kämmen`, `ankleiden`): DEU still held the old
  `-jav` lemma (`lá-jav`, `urtschá-jav`) while INT had moved to `-vav`.
- **Row 2337** (`dára-v`, `Angst haben`): Paradigm `V-IRR` → `V-IRR-03`, the new
  V-CONJG column whose forms are `dárav …`.

- **M-DECL cell AE2** (DEU half): heading `NM-E-i` → `NME-i`, matching the INT
  heading in M2 and the 176 GLOSSARY rows that use it. Until 2026-06-17 both
  halves read `NM-E-i` and an alias `NME-i` → `NM-E-i` bridged the gap; when
  the professor fixed only the INT heading (2026-11-19 snapshot), that alias
  left those 176 nouns with blank international forms. The alias is removed.

The earlier row-1538 Word class override (`briater-i/-kíja`) was removed: the
professor fixed the cell at the source (it now reads `N`).
