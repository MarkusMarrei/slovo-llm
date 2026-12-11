# 📚 Slovo Datasets (`v0.1-alpha` & `v3.0-grand`)

This directory stores both milestone releases of the **Slovo ("Слово")** instruction-tuning corpus for **46+ indigenous, regional, and minority languages of Russia**, built strictly on the **"Zero Wikipedia"** principle.

---

## 📦 Directory Structure & Comparison

| Version | Directory | Train Rows | Validation Rows | Total Pairs | Uncompressed Size | HF Mirror |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`v0.1-alpha`** | [`v0.1-alpha/`](./v0.1-alpha/) | 9,752 | 1,748 | **11,500** | ~7.86 MB | [`MarkusMarrei/slovo-folklore-corpus-alpha`](https://huggingface.co/datasets/MarkusMarrei/slovo-folklore-corpus-alpha) |
| **`v3.0-grand`** | [`v3.0-grand/`](./v3.0-grand/) | 35,910 | 3,990 | **39,900** | ~40.81 MB | [`MarkusMarrei/slovo-dataset`](https://huggingface.co/datasets/MarkusMarrei/slovo-dataset) |

### Key Differences Between Releases
1. **`v0.1-alpha`**: Early folklore & mythological corpus featuring monumental epics (*Olonkho*, *Geser*, *Ural-Batyr*, *Nart Sagas*, *Mastorava*) and regional oral heritage. Used to fine-tune the first prototype (`google/gemma-3-4b-it`).
2. **`v3.0-grand`**: Production corpus rebuilt to resolve short-output collapse and balance all 46 indigenous languages (~600–650 pairs each), augmented with:
   - **Russian Intellectual Anchor (5,000 total pairs)** for preserving deep reasoning and ethnographic context;
   - **English Global Bridge (5,000 total pairs)** for comparative linguistics and international accessibility.

---

## 📋 JSONL Record Format

Each line in `train.jsonl` and `validation.jsonl` is a self-contained JSON object formatted for ChatML instruction tuning:

```json
{
  "language": "Селькупский",
  "family": "Уральская (Самодийская)",
  "source": "Селькупско-русский словарь и фольклор (ТГПУ / СО РАН)",
  "domain": "long_form_tale",
  "task": "narrative_generation",
  "messages": [
    {
      "role": "user",
      "content": "Расскажи народную сказку на языке Селькупский..."
    },
    {
      "role": "assistant",
      "content": "Кӯн чумыль ӭзор Таз ӄо̄л мир ӣлапсыт тарпы?..."
    }
  ]
}
```

---

## 💻 Quick Loading in Python

```python
from datasets import load_dataset

# Option A: Load directly from local JSONL files in this repo
dataset = load_dataset(
    "json",
    data_files={
        "train": "datasets/v3.0-grand/train.jsonl",
        "validation": "datasets/v3.0-grand/validation.jsonl",
    },
)

# Option B: Load directly from Hugging Face Hub
dataset_hf = load_dataset("MarkusMarrei/slovo-dataset")
```

---

## 📜 License

All dataset files inside `datasets/` are licensed under **[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/)**.
