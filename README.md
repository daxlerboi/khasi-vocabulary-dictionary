---
language:
- kha
- en
task_categories:
- text-classification
- text-retrieval
pretty_name: Khasi Vocabulary and Dictionary
size_categories:
- 1K<n<10K
---

# Khasi Vocabulary and Dictionary Dataset

An expanding, source-attributed Khasi–English lexical resource. **Phase-one collection target: 2,250 lexical records**, with continued expansion possible beyond that. The project records Khasi headwords, English glosses, grammatical labels, examples when supported by sources, spelling variants, dialect information, and provenance.

**This is a research dataset, not a complete or fully speaker-validated dictionary.** The current 2,250 records are marked `source_attested_needs_modern_review`; historical attestation does not automatically establish present-day frequency, preferred spelling, or contemporary meaning.

## Current release

**2,250 source-attested records** are included in this release (1,750 previous records plus 250 additional entries continuing through the S section of the 1906 dictionary). The collection remains pending contemporary Khasi speaker review.

## Files

- `data/khasi_vocabulary.jsonl`: primary machine-readable dataset (one JSON object per line).
- `data/khasi_vocabulary.csv`: spreadsheet-friendly export.
- `data/categories.json`: broad lexical and grammatical categories.
- `sources/source_register.csv`: source metadata and access links.
- `sources/bibliography.md`: bibliographic notes.
- `validation/validation_report.json`: basic structural checks and known limitations.

## Schema

| Field | Description |
|---|---|
| id | Stable record identifier |
| khasi_word | Headword as transcribed/normalised |
| english_meaning | English gloss or definition |
| part_of_speech | Lexical/grammatical label |
| example_khasi | Source-backed Khasi example, otherwise null |
| example_english | Translation of the example, otherwise null |
| spelling_variants | Attested variants; empty if not established |
| dialect_or_region | Dialect/region when known |
| source_ids | One or more source identifiers |
| source_location | Entry/section/page locator |
| verification_status | Evidence and review status |
| notes | Editorial and verification notes |

## Verification policy

- `source_attested_needs_modern_review`: the form/sense is attested in a cited source but has not yet been checked with contemporary speakers.
- `speaker_verified`: checked by a named/credited competent speaker or language specialist, with consent and a record of the review.
- `needs_review`: uncertain transcription, meaning, spelling, dialect, or part of speech.
- `rejected`: shown to be erroneous or unsupported.

Do not infer example sentences, dialect labels, or spelling variants. Use null/empty values when evidence is unavailable. Keep historical forms distinct from modern forms until their relationship is established.

## Sources and reuse

No blanket reuse licence is asserted in this initial release. Check the rights and terms of each source before redistribution or substantial reuse; add an explicit dataset licence after reviewing source rights and deciding how community contributions will be licensed.

The current lexical entries are based on U. Nissor Singh's 1906 *Khasi-English Dictionary*, a historical source. The source register links to the digitised text. Modern standard and regional vocabulary resources are listed for future cross-checking. Always check source terms and reuse conditions before importing substantial material from newer publications.

## Intended uses

- Dictionary lookup and lexical search
- Khasi vocabulary learning
- Research on spelling and dialect variation
- Retrieval support for KhasiGPT
- Dataset development and evaluation

This dataset is not, by itself, a parallel translation corpus or a validated grammar.

## Contributing

Please submit corrections with the proposed form, meaning, part of speech, dialect/region (if known), source/page or speaker-review details, and permission to share the contribution. Avoid adding personal data without consent.

## Collection target and current release

**Phase-one target: up to 2,250 lexical records.** This is a collection target, not a claim that 2,250 verified records already exist.

Current release: **2,250 source-attested records** (KVD0001–KVD2000). The latest 250-record batch adds entries continuing from Shalan through the S section, transcribed from the Internet Archive OCR text of U. Nissor Singh's 1906 dictionary (approximately printed pages 189–201). All records remain marked for contemporary Khasi speaker review; none are currently speaker-verified. The latest OCR-derived batch requires page-scan correction before it should be treated as clean transcription. Entries retain provenance and an explicit verification status; no unsupported examples or invented dialect labels are added.


## Latest expansion

Release 1.0.0 contains 2,250 records (KVD0001–KVD2250). The latest 250 entries continue from **Shyrwat** through **Spar**, based on printed pages 201–211 of the 1906 dictionary OCR. OCR uncertainties are recorded in each entry's notes and must be checked against page scans and contemporary Khasi usage.
