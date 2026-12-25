# Data and methods

The website is generated from a research database and its exports. This repository contains both browser-ready pages and source data used for concordance, translation, scores, audio, and musical analysis.

## Main data groups

- **`translation.json`** — verse-level English translation and related verse metadata.
- **`interlin.json`** and **`chapters/`** — word-level Hebrew, gloss, root, and chapter-partitioned interlinear data.
- **`musicscores/`** — chapter score JSON, MuseScore and MusicXML files, audio, and generated contour pages grouped by volume.
- **`motif_relationship_matrix.json`** — searchable note-pattern relationships used by the Motif Concordance.
- **`reconciliation_occurrences.json`** — complete phrase-shape occurrences used by the Reconciliation Matrix links.The exact fields in an export can change as the database and site evolve. Treat the JSON files as data exports, and inspect their structure before writing a tool that depends on particular column names.

## Production scripts

For the sake of efficiency, the repository does not include Python scripts for building and maintaining parts of the site. For example:

- `mass_produce_and_log_matrices.py` regenerates chapter contour pages and related analytical outputs from the score data. It also calls `generate_reconciliation_matrix.py` at the end of a successful run.
- `generate_reconciliation_matrix.py` builds the phrase-shape matrix and occurrence index.
- `split_interlin-v2.py` partitions the master interlinear export into chapter files consumed by interactive pages.
- `numbers_punctuation_audit.py` audits punctuation and line-break placement in English text against selected Hebrew accent markers.

These scripts support the author's Oracle-based production workflow. They are not required for ordinary use of the published site. Some generators expect the repository's existing directory layout and data files.

## Updating the site

For a book or translation update, regenerate the relevant Oracle exports, place them in the expected repository locations, rebuild dependent pages and data, and review the resulting files before committing. The detailed production runbook is maintained in `revised-procedures-pipeline.MD` in the source repository; it includes local workstation steps and is intended for the project maintainer rather than general site visitors.


## Asking for exploratory analysis

You can ask an assistant to look for patterns in the repository data, not just to explain existing pages. Give it a scope and a question, for example:

> Scan the Psalms chapter data for pitches that occur in only one chapter or verse, and for complete phrase contours with one or two distinct notes. Report the note sequence, Hebrew reference, English line, count within Psalms, count across the corpus, and links to the relevant contour or occurrence page. Check the source JSON and distinguish the measured pattern from any interpretation. Do not edit the scores.

Other useful searches include motifs that are unusually common in one book, rare shapes that recur in different books, and short contours attached to memorable lines. The assistant can count and compare the exported data; musical or textual significance still needs human review.