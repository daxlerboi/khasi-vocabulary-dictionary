---
language:
- kha
- en
task_categories:
- text-retrieval
pretty_name: Khasi Vocabulary and Dictionary
size_categories:
- 1K<n<10K
---

# Khasi Vocabulary and Dictionary Dataset

An expanding, source-attributed Khasi–English lexical resource containing **3,218 historical dictionary records**. It is designed for lexical lookup, vocabulary research, and retrieval support for Khasi language/NLP projects.

**This is not a complete or fully speaker-validated modern dictionary.** All 3,218 records are marked `source_attested_needs_modern_review`; historical attestation does not automatically establish present-day frequency, preferred spelling, or contemporary meaning.

## Current release

**Release 1.4.0 — 3,218 source-attested records (KVD0001–KVD3218).**

The latest expansion, KVD3001–KVD3218, adds 218 consecutive records from **Tylláí** through **Yngkúid**, covering printed pages 239–247 and completing the main alphabetical sequence of U. Nissor Singh's 1906 *Khasi-English Dictionary*. The subsequent Addenda returns to earlier alphabetic sections and is not included in this main-sequence count. OCR uncertainties and transcription differences are retained in record notes. The validation report distinguishes exact repeated written headwords from accent/punctuation-normalised collisions; collisions are not automatically deleted.

## Files

- `data/khasi_vocabulary.jsonl`: primary machine-readable dataset (one JSON object per line).
- `data/khasi_vocabulary.csv`: spreadsheet-friendly export.
- `data/categories.json`: broad lexical and grammatical categories.
- `sources/source_register.csv`: source metadata and access links.
- `sources/bibliography.md`: bibliographic notes.
- `validation/validation_report.json`: structural checks and known limitations.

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

- `source_attested_needs_modern_review`: the form/sense is attested in a cited historical source but has not been checked with contemporary speakers.
- `speaker_verified`: checked by a credited competent speaker or language specialist, with consent and a record of the review.
- `needs_review`: uncertain transcription, meaning, spelling, dialect, or part of speech.
- `rejected`: shown to be erroneous or unsupported.

Do not infer example sentences, dialect labels, or spelling variants. Use null/empty values when evidence is unavailable. Keep historical forms distinct from modern forms until their relationship is established.

## Sources and reuse

The current lexical entries are based primarily on U. Nissor Singh's 1906 *Khasi-English Dictionary*. Digitised source text: https://archive.org/stream/khasienglishdict00singrich/khasienglishdict00singrich_djvu.txt

No blanket reuse licence is asserted in this release. Check the rights and terms of each source before redistribution or substantial reuse; add an explicit dataset licence only after reviewing source rights and community-contribution terms.

## Intended uses

- Dictionary lookup and lexical search
- Khasi vocabulary learning
- Research on spelling and historical lexical variation
- Retrieval support for KhasiGPT
- Dataset development and evaluation

This dataset is not, by itself, a parallel translation corpus or a validated grammar.

## Contributing

Please submit corrections with the proposed form, meaning, part of speech, dialect/region (if known), source/page or speaker-review details, and permission to share the contribution. Avoid adding personal data without consent.
