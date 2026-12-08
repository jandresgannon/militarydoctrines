# Dyad-year measure of salience and affinity: codebook

Version 2026.12 of the Military Doctrines corpus (militarydoctrines.com). This codebook
describes the dyad-year measure file, `nss_dyad_year_measure.csv`. The documents, full
texts, chunked texts, English translations and sentence files are described on the
website's codebook page.

## What the measure is

Each row records how one state's national security strategy (or equivalent document)
treats another state it names:

- **Salience**: how prominent the named state is in the document, from 0 to 1. It
  averages how early the document first names the state and how often it names it,
  relative to the state the document names most often.
- **Affinity**: how warmly or coldly the document describes the named state, from −1
  (hostile) to 1 (warm).

The measures and their validation are introduced in Gannon, "Measuring Expressed Relations: Salience and Affinity in National Security Strategies" (see Citation).

## Unit and coverage

**Unit: the directed dyad-year.** One row is one issuing state's document in one year
and one state that document names. The key is (`origin_country`, `year`,
`target_country`); `doc_name` identifies the source document.

As of version 2026.12:

- 17,594 rows from 572 documents, 1962–2025.
- 112 issuing states and territories, 200 named states, 5,472 distinct directed pairs.
- 2,548 rows come from 102 documents measured through English machine translation
  (`translated` = 1); the rest come from documents published in English, including the
  English columns of five bilingual two-column documents (Greece 2014, Italy 2005, Poland 2001
  and 2017, Slovenia 2019).
- The measure reads 601 documents from 116 countries and territories (495 in English, 106
  translated). Documents that name no state other than the issuer contribute no rows.
- Four issuers are not states in the Correlates of War system (Aruba, Bermuda, the Cook
  Islands, Greenland). Their rows are included, with `ccode1` missing.

A row exists only when a document names the target. A state the document does not name
has no row: silence is the absence of salience, and affinity is undefined without text
about the target. Rows exist only for years in which the issuing state published a
document; nothing is interpolated between publications.

## How the measures are built

1. **Passages.** Each document's text is split into chunks of about 128 tokens. Every
   sentence that names another state, with one sentence on either side, is a passage
   about that state. State names are matched with a list of names, short forms,
   capitals and demonyms for every state in the Correlates of War state system; a name
   that the chunking cuts in two ("Papua | New Guinea") is matched across the boundary
   and counted once, for the chunk it belongs to.
2. **Stance.** A natural language inference model fine-tuned on hand-coded passages from
   this corpus (Political DEBATE, a DeBERTa-based classifier) labels each passage's
   stance toward the named state as support, threat or neutral.
3. **Intensity.** The VADER sentiment lexicon scores how strongly the passage is worded.
4. **Affinity.** Each passage's VADER intensity is placed within its stance band:
   support in [0.5, 1], threat in [−1, −0.5], neutral in (−0.5, 0.5). Affinity is the
   mean over the state's passages in the document.
5. **Salience.** The average of two components, each scaled to [0, 1]: the position of
   the document's first passage about the state (1 = the first state the document
   names), and the state's number of passages divided by the number for the state the
   document names most often.
6. **Translation.** Documents that exist only in another language are machine-translated
   into English with open translation models at fixed versions (OPUS-MT; NLLB for
   Kyrgyz) before step 1. A document that also exists in English is always measured from
   its English text.

## Variables

The file holds the 18 variables the paper uses.

**Identifiers**

| Variable | Description |
|---|---|
| `origin_country` | Issuing state (name). Count and join dyads on names, not codes: four issuers have no COW code. |
| `year` | Year of the document. |
| `target_country` | State the document names. |
| `ccode1`, `ccode2` | Correlates of War codes of the issuing and named state. `ccode1` is missing for Aruba, Bermuda, the Cook Islands and Greenland. |
| `doc_name` | Source document (file stem `country_year_Title`; `_noneng_mten` marks a document measured through its English translation). |

**Salience**

| Variable | Description |
|---|---|
| `salience_addition` | **Salience**, in [0, 1]: 0.5 × `salienceB_firstchunkpercentile` + 0.5 × `max_normalized_countshare` (step 5). |
| `salienceB_firstchunkpercentile` | First-mention component: (L − f + 1) / L, where L is the number of the document's chunks that name some state and f is the position, among them, of the first chunk naming the target; 1 = named in the first one. |
| `max_normalized_countshare` | Frequency component: the target's number of passages divided by the number for the document's most-named state; 1 = the most-named state. |

**Affinity**

| Variable | Description |
|---|---|
| `affinity` | **Affinity**, in [−1, 1]: the mean passage score (step 4). |
| `affinity_anchored` | Affinity re-expressed against the issuing state's own baseline, for comparing levels across issuing states: (`affinity` − μ) / σ, where μ and σ are the mean and standard deviation, across all the targets the issuer names, of its affinity toward each target averaged over years. 0 is the issuer's average tone; 1 is one standard deviation warmer. Not bounded. Missing when the issuer names only one target. |
| `num_mentions` | Number of passages about the target: the *n* behind `affinity`. 39.5% of rows rest on a single passage. |
| `affinity_sd` | Standard deviation of the passage scores (missing when `num_mentions` = 1). Shows how mixed the passages are. |
| `se_directed_vader` | Standard error of `affinity` (= `affinity_sd` / √`num_mentions`). It shrinks with *n* even when passages are mixed; read it beside `affinity_sd`. |
| `avg_stance` | Mean stance label of the passages (support = 1, neutral = 0, threat = −1). |
| `avg_vader` | Mean raw VADER compound score of the passages, before the stance bands are applied. |

**Document attributes**

| Variable | Description |
|---|---|
| `genre` | `threat_intel`: national threat assessments and intelligence-service annual reports (Lithuania's National Threat Assessments, Estonia's *International Security and Estonia*); `annual`: periodic annual-report series (*Defense of Japan*, India's Ministry of Defence Annual Reports, Slovenia's Annual Defence Reports); `strategy`: everything else, the national security and defense strategies and white papers that make up most of the corpus. |
| `translated` | 1 if the document was measured through English machine translation. |

## Using the measure

The measure supports comparing how one state's salience and affinity toward a target
change across its own documents, comparing the targets named within one document, and
using the measures as directed covariates or outcomes in the years a state publishes.
Some uses call for care:

- **Levels across issuing states.** States differ in drafting style: some write warmly
  about everyone. Comparisons of affinity levels across issuers mix that style with the
  relationship, so use `affinity_anchored` for them; comparisons within an issuer can use
  `affinity`.
- **Genres.** Threat assessments name even close partners inside threat sentences, and
  annual defense reports are written in a more neutral register. Condition on `genre`
  before pooling.
- **Single passages.** Rows with `num_mentions` = 1 rest on one passage; use
  `num_mentions` and `affinity_sd` to weight or filter.
- **Translated documents.** Translation adds error, benchmarked language by language in
  the paper's appendix. Use `translated` to separate or compare them.
- **Years between documents.** The file does not fill them. Whether and how to carry a
  document forward is the user's analytical choice.
- **Silence.** A state's absence from a document is not neutral affinity.

The measure records what a government chooses to say publicly about other states. It
does not measure private preferences or intentions.

## Citation

Gannon, J Andrés. 2026. *Military Doctrines: A Corpus of National Security Strategy
Documents*. Version 2026.12. https://militarydoctrines.com/

Gannon, J Andrés. "Measuring Expressed Relations: Salience and Affinity in National Security Strategies." Working paper.
