---
language:
- kha
- en
license: unknown
task_categories:
- text-retrieval
pretty_name: Khasi Vocabulary and Dictionary
size_categories:
- 1K<n<10K
tags:
- khasi
- low-resource-language
- dictionary
- lexical-resource
configs:
- config_name: default
  data_files:
  - split: train
    path: data/khasi_vocabulary.jsonl
---

# Khasi Vocabulary and Dictionary

A source-attributed Khasi–English lexical dataset containing **3,218 historical dictionary records**. Created and maintained by **daxlerboi (Iakitbok Nongrum)** for Khasi vocabulary research and language-technology development.

> **Important:** This is a historical-source dataset, not a complete or speaker-validated modern Khasi dictionary. Every record currently has the status `source_attested_needs_modern_review`. Historical attestation does not establish present-day frequency, preferred spelling, dialect, or contemporary meaning.

## Dataset at a glance

| Property | Value |
|---|---|
| Records | 3,218 |
| Record IDs | `KVD0001`–`KVD3218` |
| Languages | Khasi and English |
| Main source | U. Nissor Singh, *Khasi-English Dictionary* (1906) |
| Release | 1.4.0 |
| Primary format | JSON Lines (JSONL) |
| Secondary format | CSV |
| Speaker-verified records | 0 |
| Khasi example sentences | None currently supplied |

The current release completes the main alphabetical sequence of the 1906 dictionary through **Yngkúid**. The source's subsequent Addenda returns to earlier alphabetic sections and is not included in this 3,218-record main-sequence count.

## Files

- `data/khasi_vocabulary.jsonl` — primary dataset file; one JSON object per line. This is the file configured for the Hugging Face Dataset Viewer.
- `data/khasi_vocabulary.csv` — spreadsheet-friendly export of the same records.
- `data/categories.json` — broad lexical and grammatical categories.
- `sources/source_register.csv` — source metadata and access links.
- `sources/bibliography.md` — bibliographic notes and extraction history.
- `validation/validation_report.json` — structural checks, duplicate audit, and known limitations.

## Loading the dataset

The Hugging Face repository is configured to load the JSONL file as the `train` split.

```python
from datasets import load_dataset

dataset = load_dataset("daxlerboi/khasi-vocabulary-dictionary")
print(dataset)
print(dataset["train"][0])
```

You can also load the JSONL file directly:

```python
import json

records = []
with open("data/khasi_vocabulary.jsonl", encoding="utf-8") as f:
    for line in f:
        records.append(json.loads(line))
```

## Schema

| Field | Type | Description |
|---|---|---|
| `id` | string | Stable record identifier |
| `khasi_word` | string | Headword as transcribed or normalised from the source |
| `english_meaning` | string | English gloss or definition |
| `part_of_speech` | string | Lexical or grammatical label |
| `example_khasi` | string/null | Source-backed Khasi example; currently null |
| `example_english` | string/null | Translation of an example; currently null |
| `spelling_variants` | array | Attested variants; empty when not established |
| `dialect_or_region` | string/null | Dialect or region only when supported by evidence |
| `source_ids` | array[string] | Source identifier(s) |
| `source_location` | string | Entry, section, or page locator |
| `verification_status` | string | Evidence and review status |
| `notes` | string | Editorial and verification notes |

## Verification status

- `source_attested_needs_modern_review` — the form or sense is attested in a cited historical source but has not been checked with contemporary Khasi speakers.
- `speaker_verified` — checked by a credited competent speaker or language specialist, with consent and a record of the review.
- `needs_review` — uncertain transcription, meaning, spelling, dialect, or part of speech.
- `rejected` — shown to be erroneous or unsupported.

Do not treat the historical spellings or glosses as authoritative modern usage. Do not infer example sentences, dialect labels, or spelling variants. Preserve uncertain readings in notes until checked against the source and reviewed by speakers.

## Source and methodology

The main source is:

Singh, U. Nissor. (1906). *Khasi-English Dictionary*. Shillong: Eastern Bengal and Assam Secretariat Press.

Digitised source text: https://archive.org/stream/khasienglishdict00singrich/khasienglishdict00singrich_djvu.txt

The latest batch (KVD3001–KVD3218) was compared with Internet Archive OCR and page-specific Wikisource transcriptions of the same scan, covering printed pages 239–247. This was not an independent glyph-by-glyph visual collation of the page images. OCR and accent/spelling uncertainties are retained in notes. The Addenda is excluded from the main alphabetical sequence.

See `sources/bibliography.md` and `sources/source_register.csv` for additional bibliographic context.

## Duplicate handling

The validation report identifies exact repeated written headwords and accent/punctuation-normalised collisions. These are retained rather than automatically deleted: a repeated spelling can represent different senses, while diacritics and punctuation can distinguish separate entries. Review the source context before merging or removing records.

## Intended uses

- Khasi–English lexical lookup and retrieval
- Vocabulary research and historical lexicography
- Research into spelling and lexical variation
- Preliminary retrieval support for Khasi language technology and KhasiGPT
- Dataset development and evaluation, with appropriate human review

This dataset is **not** a sentence-level parallel corpus, a validated grammar, or a complete modern dictionary.

## Limitations and responsible use

1. All 3,218 records require contemporary Khasi speaker review.
2. Historical orthography, OCR artefacts, abbreviations, cross-references, and uncertain readings may be present.
3. Modern spelling, frequency, meanings, grammatical labels, and dialect information have not been comprehensively validated.
4. Example fields are null because no source-backed or speaker-validated examples have been added.
5. No records are currently marked `speaker_verified`.
6. Do not use this dataset as the sole authority for language instruction, public-facing translation, or high-stakes communication.

Community review and corrections are encouraged. Please document the source or speaker-review basis for each change and obtain permission before sharing contributed material.

## License and source rights

**No reuse licence is currently asserted (`license: unknown`).** The dataset contains transcriptions or paraphrases based primarily on a historical dictionary. The age of a source does not by itself settle every question about digitised editions, transcription, database rights, or contributed material. Review the applicable source and platform terms before redistribution or substantial reuse. Do not assume that this dataset is public domain or that it carries an unrestricted commercial-use licence.

## Maintainer

**daxlerboi (Iakitbok Nongrum)**

GitHub: https://github.com/daxlerboi/khasi-vocabulary-dictionary
