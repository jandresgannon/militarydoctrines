# militarydoctrines (militarydoctrines.com)

Quarto site serving the NSS corpus. **measuring-asi is the only source of truth**; the update procedure, publish script and Dataverse script are in `README.md`. Branch: commit straight to `main`, push immediately (Dropbox repo); deploy only with `bash docs/02_publish.sh` (never `quarto publish`). Claude cannot run the publish or commit in measuring-asi under auto mode; Andres runs those.

> **▶ START HERE (2026-12-08): release 2026.12 is LIVE** (gh-pages deployed from `main` 34395ad; verified on the live domain). 893 documents / 119 issuers / 1962–2025; 600 measured (494 English + 106 translated), 293 not measured. Dataverse still holds 2026.11 (V1, DOI 10.7910/DVN/OHOMP8); `_citation.md` says so. Open items below.

## Open items (priority order)

1. **Dataverse V2 for 2026.12**: deferred until the paper is accepted (measuring-asi notes: "Dataverse deposit after acceptance"). Then `Rscript docs/03_dataverse-package.R 2026.12` and upload as a new version of the same DOI.
2. **Stale PDFs in the public folder** (`00_Archive/03_Hopper/data/doctrines/`): 29 files with no metadata row, including the nine duplicates deleted by the 2026-11-11/15 author rulings; also inside `doctrines.zip`. Harmless, still downloadable. Delete only on Andres's word.
3. **Claire Jeon** is on the About page but not in the paper's acknowledgments (author's call: paper may be the one missing her; fix at R&R if so).
4. `~/venv` (measuring-asi ML venv) has a broken python link; a full `docs/37` run (spaCy sentences) needs it rebuilt. `~/.venvs/rdmc2` works for `--skip-sentences`.
5. GitHub warns that `nss_txt_all.zip` / `nss_chunks_all.zip` exceed 50 MB (54 MB). Hard limit is 100 MB; split them if the corpus grows much.
6. `content/images/headshots/rosenbaum_simon.png` is actually AVIF with a .png name; browsers render it, PIL cannot.

## Session log

### 2026-12-08 — release 2026.12 published; Paper and About pages updated
- Final sync picked up the five bilingual English editions (Greece 2014, Italy 2005, Poland 2001/2017, Slovenia 2019) and Honduras 2005 as translated.
- **us_1982 (NSDD-32) was labelled measured** because measuring-asi's `data/release_manifest.csv` (11-19) predated the 11-26 removal. Fixed upstream by `docs/37 --skip-sentences --only us_1982_NationalSecurityStrategy` (one-line diff; `release_measure.csv` and `affective_salience.csv` byte-identical); Andres committed it (`d7da98915`). **Do not "fix" the other 29 measured documents with no rows in the measure**: they name no scoreable state (measuring-asi CLAUDE.md, measure counts line). Rejected option: deriving `measure_status` from measure membership in `01_sync-corpus.R`; that would make the site a second source of truth.
- 81 missing PDFs copied to the public folder (`--pdfs`); the public `us_2000` was the old 1999 duplicate (same filename, `--pdfs` skips existing files) and was replaced; `doctrines.zip` updated in place (914 entries = 913 PDFs + dir).
- Changelog 2026.12 entry written from a diff of the live (gh-pages) metadata against the new one.
- Paper page: submitted APSR abstract (from `measuring-asi/paper/MeasuringASI_Gannon.qmd`) and a de-anonymized preprint = working main (59 pp) + appendix (51 pp) via `pdfunite`, 110 pp, same source as the 12-04 anonymized submission copies, 0 TODO markers. Subset sentence corrected (translations are measured).
- About page: the five RAs in the paper's acknowledgments but missing from the site (Doyle, Hellebuyck, Ma, Wyman Cavone, Zhao) added with Andres's headshots; grid now `layout-ncol="3"` in surname order (Wyman Cavone under W). `zhao_margot_square.jpg` is a square crop of Andres's 3:4 original (kept).
- Live checks passed: 893 on the home page, data/measure/translation/sentence links 200, us_1982 `keep 0, not_measured`, About lists 20 RAs.
