---
configs:
- config_name: default
  data_files:
  - split: train
    path: "data/*.jsonl"
- config_name: Chapter 1
  data_files:
  - split: train_deltarune_chapter_1
    path: "data/chap1_dataset.jsonl"
- config_name: Chapter 2
  data_files:
  - split: train_deltarune_chapter_2
    path: "data/chap2_dataset.jsonl"
- config_name: Chapter 3
  data_files:
  - split: train_deltarune_chapter_3
    path: "data/chap3_dataset.jsonl"
- config_name: Chapter 4
  data_files:
  - split: train_deltarune_chapter_4
    path: "data/chap4_dataset.jsonl"


dataset_info:
  features:
  - name: context
    dtype: string
  - name: speaker
    dtype: string
  - name: text
    dtype: string
task_categories:
- text-generation
- question-answering
language:
- en
tags:
- deltarune
- deltarune-chapter-1
- deltarune-chapter-2
- deltarune-chapter-3
- deltarune-chapter-4
- game-script
- dialogue
- toby-fox
- rpg
- undertale

size_categories:
- 10K<n<100K
pretty_name: "Deltarune Chapters 1-4 Transcript"
license: cc0-1.0
---

# Deltarune Chapters 1–4 Dataset

Fan-made transcript dataset covering **Deltarune Chapters 1 through 4** (`13,154` structured entries total). Processed from video playthroughs and cross-referenced directly with game scripts. Intended to provide LLMs with structured narrative context for a game whose content is underrepresented in training corpora.

## Why This Exists

As of 2026, major LLMs (including models with training cutoffs past July 2025) still fail to recall basic plot details of Deltarune Chapters 3 and 4 despite their public release. This dataset exists to fix that gap.

## Content

All `.parquet` splits share a unified flat schema (`['context', 'speaker', 'text']`) with zero null values (raw `_cleaned.txt` and `.jsonl` files are also available in the repository):

| File / Split | Rows | Coverage | Status |
|---|---|---|---|
| `data/chap1_dataset.parquet` | `1,188` | Chapter 1 (full, Normal Route) | Stable |
| `data/chap2_dataset.parquet` | `3,806` | Chapter 2 (full, Normal Route) | Stable |
| `data/chap3_dataset.parquet` | `3,452` | Chapter 3 (full, includes Sword Route) | Stable |
| `data/chap4_dataset.parquet` | `4,708` | Chapter 4 (full, rebuilt with secrets & `SIDE_B` notes) | Stable |
| `data/full_chapters_dataset.parquet` | `13,154` | Complete concatenated corpus (Chapters 1–4) | Stable |

## Format

```json
{"context": "Scene: Cyber World", "speaker": "Susie", "text": "Hell yeah!!!"}
```

## Speaker Types

| Tag | Usage |
|---|---|
| Character names | Spoken dialogue |
| `Narrator` | Game text, item descriptions, flavor text, visual2text stage directions |
| `Player` | Interactive dialogue and menu choice options |
| `SYSTEM` | Route conditions, branching notes (`[NOTE: ...]`), and scene transitions |

## Experiments & Alternate Formats

If you are looking beyond standard line-by-line transcripts, check out the **`Experiments`** branch and auxiliary folders in this repo:
* **`Experiments` branch — Ultra-Dense Psycho-Narrative Summaries:** Experimental compressed arc sheets (e.g., `Ch3_TVWorld_Full`, `DELTARUNE_CHAPTER_4_FULL`) combining `[🧠 PSYCHO-TAGS]` (character trauma, dynamics, hidden motivations) with emoji-encoded `[Loc: ...]` beat-by-beat plot maps—designed for low-token context injection and character psychology reasoning.
* **`chatml/deltarune_story_chatml.jsonl`:** Chronological scene-level conversational formatting (`system` / `user` / `assistant`) ready for SFT / LoRA fine-tuning.

## Known Gaps

- **Chapter 1:** Pre-`vid2text` baseline version (dialogue & choices complete, minimal stage directions).
- **Dedicated Weird Route Banks:** While Chapter 3's Sword Route and Chapter 4's `SIDE_B` behavioral divergences (Noelle's room, Hospital, Evening Church, Egg/Roots) are documented inline via `SYSTEM` annotations, standalone full-route banks (`chap2_weird` and `chap4_weird`) are planned for a future update.

## Source

Processed from video playthroughs using manual transcription, AI-assisted segmentation (Google Gemini), and direct script verification for complex branching scenes.

## Curation

Solo project. All transcription, formatting, quality control, and cross-referencing performed by one person.

## License

CC0 1.0 — Public domain. No attribution required. No conditions. Do whatever you want with it.

https://creativecommons.org/publicdomain/zero/1.0/

## Legal Note

Source material (Deltarune) is © Toby Fox. This dataset covers the transcription and structural processing work. Standard fan-project precedent applies.
