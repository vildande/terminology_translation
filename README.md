# Terminology Translation

Experiments on **terminology-constrained machine translation**, inspired by the [WMT25 Terminology Translation shared task](https://www2.statmt.org/wmt25/terminology.html) (sentence-level track).

Given English source sentences and per-sentence terminology dictionaries, the goal is to produce translations that are fluent and use the specified terms correctly. This repository holds WMT-style development data, tooling to generate LLM translations, and expanded datasets for evaluation.

## Background

The WMT25 terminology task evaluates whether MT systems can use optional glossary hints. Each example includes:

- an English source sentence
- **proper terms** — domain terminology that should be translated consistently
- **random terms** — non-specialized words from the same sentence (a control condition)

Systems are typically compared under three modes: no terminology, proper terminology, and random terminology. WMT evaluates overall translation quality (e.g. BLEU, COMET) together with terminology success rate and consistency. See the [official task page](https://www2.statmt.org/wmt25/terminology.html) and the [WMT25 findings paper](https://www2.statmt.org/wmt25/pdf/2025.wmt-1.30.pdf) for full details.

This project follows the same JSONL format and language pairs from **Track 1 (sentence-level)**:

| Direction | Code | Target field |
|-----------|------|--------------|
| English -> German | en-de | `de` |
| English -> Spanish | en-es | `es` |
| English -> Russian | en-ru | `ru` |

**Domain:** information technology (enterprise / SAP-style documentation).

## Data format

One JSON object per line:

```json
{
  "en": "In such cases you may use the Move Items or Merge feature.\n",
  "es": "En estos casos, puede utilizar la función Mover elementos o Fusionar .\n",
  "proper_terms": {
    "item": "elemento"
  },
  "random_terms": {
    "Move": "Mover"
  }
}
```

| Field | Description |
|-------|-------------|
| `en` | English source sentence |
| `de` / `es` / `ru` | Target-language translation |
| `proper_terms` | `{english_term: target_translation}` for domain terms in the sentence |
| `random_terms` | `{english_word: target_translation}` for control vocabulary |

## Dataset overview

### Original development set (`orig data/`)

Reference data aligned with the WMT25 dev release:

| File | Records |
|------|---------|
| `ende_dev.jsonl` | 500 |
| `enes_dev.jsonl` | 500 |
| `enru_dev.jsonl` | 500 |
| **Total** | **1,500** |

**Terminology density (original set, per record):**

| Pair | Avg. proper terms | Avg. random terms |
|------|-------------------|-------------------|
| en–de | 1.1 | 1.2 |
| en–es | 1.0 | 1.1 |
| en–ru | 1.0 | 1.1 |

Across all 1,500 original records there are **480** unique proper-term keys (**471** case-insensitive). Most sentences have exactly one proper term and one random term.

English source length averages **~60 characters** per sentence (range roughly 13–324 characters).

### Stripped base set (`orig data base/`)

Same 500 sentences per pair as `orig data/`, but target sentences and term values are empty — used as input for LLM translation.

### Expanded datasets (`new data/`, `new data partials/`, `new data merged/`)

Translations were generated with **GPT-4o-mini** via [OpenRouter](https://openrouter.ai) (see `scripts/fill_translations.py`).

| Location | Contents | Size |
|----------|----------|------|
| `new data/*_orig.jsonl` | WMT reference translations (copy of `orig data/`) | 500 × 3 pairs |
| `new data partials/*_dev_1.jsonl`, `*_dev_2.jsonl` | LLM-filled batches using sentences from sibling language pairs | 500 × 6 files (3,000 total) |
| `new data/*_from_{de,es,ru}.jsonl` | Cross-pair expansion: English sentences taken from another pair’s 500-sentence set, translated into the target language | 500 × 6 files |
| `new data merged/*_dev_merged.jsonl` | Concatenation of orig + partial 1 + partial 2 per pair | **1,500 × 3 pairs (4,500 total)** |

The merged files combine reference and LLM-generated examples into a larger evaluation corpus (**1,453** unique English sentences per merged file).

### Term glossaries (`proper terms/`)

| File | Lines |
|------|-------|
| `all_eng_proper_terms.txt` | 472 |
| `revised_eng_proper_terms.txt` | 437 |

Extracted from the original JSONL files with `scripts/extract_proper_terms.py` (case variants merged to a single canonical form).

## Project structure

```
terminology-translation/
├── orig data/              # WMT25 dev reference (1,500 records)
├── orig data base/         # Same sentences, translations stripped
├── new data/               # Reference copies, cross-pair, and LLM outputs
├── new data partials/      # LLM translation batches
├── new data merged/        # 1,500-record merged sets per language pair
├── proper terms/           # Extracted English proper-term lists
└── scripts/
    ├── fill_translations.py    # Generate translations via OpenRouter
    ├── strip_translations.py   # Clear target fields in JSONL files
    ├── extract_proper_terms.py # Build term glossary from JSONL
    └── .env.example            # OpenRouter API key template
```

## Scripts

Requires **Python 3.9+**. Scripts use the standard library only.

### Generate translations

```bash
cp scripts/.env.example scripts/.env
# Edit scripts/.env and set OPENROUTER_API_KEY

python scripts/fill_translations.py ende_dev_1.jsonl
python scripts/fill_translations.py enes_dev_1.jsonl enes_dev_2.jsonl
```

Looks up files in `new data/` by default. Supports checkpointing (`--save-every`), dry runs (`--dry-run`), and limits (`--limit`) for testing. Default model: `openai/gpt-4o-mini`.

### Strip translations

```bash
python scripts/strip_translations.py --input "orig data/enes_dev.jsonl"
```

Clears target sentences and term values while keeping English keys and term structure.

### Extract proper terms

```bash
python scripts/extract_proper_terms.py \
  --input "orig data/ende_dev.jsonl" "orig data/enes_dev.jsonl" "orig data/enru_dev.jsonl"
```

Writes a deduplicated, sorted glossary to `proper terms/all_eng_proper_terms.txt`.

## Workflow

1. Start from WMT25-style JSONL with English source and terminology keys (`orig data/` or stripped `orig data base/`).
2. Run `fill_translations.py` to produce target sentences and term translations with an LLM, using the provided `proper_terms` and `random_terms` keys as constraints.
3. Compare LLM output against WMT reference translations in `orig data/` or evaluate terminology adherence using the reference term mappings.

Evaluation metrics and official validation code are defined by the WMT shared task ([GitHub](https://github.com/wmt-conference/wmt25-terminology)); this repository provides the data and translation pipeline, not a bundled metric runner.

## References

- [WMT25 Terminology Translation Task](https://www2.statmt.org/wmt25/terminology.html)
- [WMT25 Terminology shared task repository](https://github.com/wmt-conference/wmt25-terminology)
- Semenov et al., *Findings of the WMT25 Terminology Translation Task: Terminology is Useful Especially for Good MTs* ([PDF](https://www2.statmt.org/wmt25/pdf/2025.wmt-1.30.pdf))
