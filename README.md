<div align="center">
  <img src="SLOVO.jpg" alt="SLOVO Banner" width="100%" style="border-radius: 12px; margin-bottom: 20px;">

  # 📖 Slovo-4B («Слово»)
  ### Open Multilingual LLM & Authentic Folklore Corpus for 46 Indigenous and Regional Languages

  [![Flagship FP16](https://img.shields.io/badge/🤗%20Model-slovo--4b%20(FP16)-blue.svg)](https://huggingface.co/MarkusMarrei/slovo-4b)
  [![GGUF Quantizations](https://img.shields.io/badge/🤗%20GGUF-Q4__K__M%20%7C%20Q8__0-purple.svg)](https://huggingface.co/MarkusMarrei/slovo-4b-GGUF)
  [![LoRA Final](https://img.shields.io/badge/🤗%20LoRA-slovo--4b--lora-green.svg)](https://huggingface.co/MarkusMarrei/slovo-4b-lora)
  [![Dataset v3](https://img.shields.io/badge/🤗%20Dataset-39.9K%20Pairs-orange.svg)](https://huggingface.co/datasets/MarkusMarrei/slovo-dataset)
  [![Languages](https://img.shields.io/badge/Languages-46%20Indigenous%20%2B%20Anchors-teal.svg)](#-supported-languages)
  [![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25148374.svg)](https://doi.org/10.5281/zenodo.25148374)
  [![ORCID](https://img.shields.io/badge/ORCID-0009--0008--8098--2652-brightgreen.svg)](https://orcid.org/0009-0008-8098-2652)
  [![License](https://img.shields.io/badge/License-Apache%202.0%20%2F%20CC%20BY--NC--SA-yellow.svg)](#-license--citation)

</div>

---

## 📌 Overview

**Slovo («Слово»)** is an open-source multilingual AI initiative dedicated to the digital preservation, translation, and cultural revitalization of **46 indigenous, minority, and regional languages of Russia** (covering the Caucasus, Volga-Ural region, Siberia, the Far East, and regional Slavic heritage), anchored by Russian and English reasoning bridges.

Unlike conventional multilingual models trained on noisy Wikipedia scrapes or brittle machine translations (**Zero-Wikipedia Ethos**), Slovo is grounded in authentic academic folklore collections, heroic epics (*Olonkho*, *Nart Sagas*, *Geser*, *Jangar*, *Ural-Batyr*, *Mastorava*), and verified ethnographic dialogues.

> **Repository Role:** Because model weights exceed GitHub's standard file limits (up to 7.50 GB), this repository serves as the **official home for both milestone datasets (`v0.1-alpha` and `v3.0-grand`), project documentation, and benchmarks**, while linking directly to all weights and LoRA adapters hosted on Hugging Face.

---

## 🌐 Complete Model & Dataset Ecosystem

### 🚀 Current Production Release (`v3.0-grand` — Qwen 3 4B Backbone)

| Component | Repository / Path | Format & Size | Description |
| :--- | :--- | :--- | :--- |
| **Flagship Model** | **[MarkusMarrei/slovo-4b](https://huggingface.co/MarkusMarrei/slovo-4b)** | FP16 `safetensors` (`7.50 GB`) | Full unquantized weights for GPU servers, `vLLM`, research, and further fine-tuning. |
| **Local / Edge GGUF** | **[MarkusMarrei/slovo-4b-GGUF](https://huggingface.co/MarkusMarrei/slovo-4b-GGUF)** | GGUF `Q4_K_M` (`2.33 GB`) & `Q8_0` (`3.99 GB`) | Ready for **LM Studio**, **Ollama**, **Jan**, and **llama.cpp**. `Q4_K_M` runs at **18–19 tok/s** in ~2.8 GB RAM on laptops. |
| **Final LoRA Adapter** | **[MarkusMarrei/slovo-4b-lora](https://huggingface.co/MarkusMarrei/slovo-4b-lora)** | PEFT LoRA (`126 MB`) | Final adapter trained on `Qwen/Qwen3-4B` (`r=16`, `alpha=32`, all 7 linear projections, 2,125 steps, final loss **0.0446**). |
| **Final Dataset (`v3.0-grand`)** | **[`datasets/v3.0-grand/`](./datasets/v3.0-grand/)** · **[HF Hub](https://huggingface.co/datasets/MarkusMarrei/slovo-dataset)** | JSONL (`39,900` pairs / `40.81 MB`) | 35,910 train + 3,990 validation conversations across 46 indigenous languages + RU/EN anchors. |

### 🏛️ Archive Milestone (`v0.1-alpha` — Gemma 3 4B Prototype)

| Component | Repository / Path | Format & Size | Description |
| :--- | :--- | :--- | :--- |
| **Alpha Model & LoRA** | **[MarkusMarrei/slovo-4b-folklore-alpha](https://huggingface.co/MarkusMarrei/slovo-4b-folklore-alpha)** | LoRA (`125 MB`) + `Q8_0` GGUF (`3.85 GB`) | First open research prototype trained on `google/gemma-3-4b-it` (`r=32`, `alpha=64`). |
| **Alpha Dataset (`v0.1-alpha`)** | **[`datasets/v0.1-alpha/`](./datasets/v0.1-alpha/)** · **[HF Hub](https://huggingface.co/datasets/MarkusMarrei/slovo-folklore-corpus-alpha)** | JSONL (`11,500` pairs / `7.86 MB`) | 9,752 train + 1,748 validation samples focused purely on epics and oral folklore. |

---

## 📈 How the Project Evolved (Alpha ➔ v3.0 Grand)

1. **The "Zero Wikipedia" Thesis**  
   Standard multilingual LLMs suffer from synthetic "Wikipedia syndrome" on low-resource languages: robotic calques, broken vowel harmony, and hallucinated village tables. We eliminated Wikipedia completely and built our corpora from RAS academic folklore monuments, regional linguistic institutes, and classic oral epics.
2. **Stage 1 — `v0.1-alpha` (Gemma 3 4B, 11.5K samples)**  
   Our first open milestone proved that a 4B model could generate coherent folklore in dozens of endangered languages. However, it revealed a **stylistic register bias** (answering everyday greetings in archaic epic verse) and a tendency toward overly short responses.
3. **Stage 2 — `v2.0 / v2.5` Diagnostics**  
   Expanding to 45+ languages exposed a critical "short-answer collapse" when short lexical pairs dominated training batches, as well as tokenizer and multi-GPU checkpointing bottlenecks.
4. **Stage 3 — `v3.0-grand` (Qwen 3 4B, 39.9K samples)**  
   We rebuilt the corpus from scratch (`v3.0-grand`) with uniform coverage across **46 indigenous languages** (~600–650 samples each) plus **Russian (5,000)** and **English (5,000)** intellectual anchors to protect reasoning quality. Switching the backbone to **Qwen 3 (4B)** and adapting all 7 projection layers yielded smooth convergence from loss **5.50 down to 0.0446**, culminating in our public **FP16**, **GGUF**, **LoRA**, and **Dataset** releases.

---

## 📁 Repository Structure

```text
.
├── README.md                          # Project overview, links, and usage guide
├── SLOVO.jpg                          # Official project banner
├── LICENSE                            # Apache 2.0 License
├── .gitignore
├── assets/
│   └── benchmarks/                    # Evaluation figures (PNG, 300 DPI)
├── benchmarks/                        # Metric summaries & per-language CSV tables
│   ├── benchmark_results_summary.json
│   ├── benchmark_results_summary.txt
│   ├── flores_per_direction.csv
│   └── holdout_per_language.csv
├── datasets/
│   ├── README.md                      # Dataset schema & version comparison
│   ├── v0.1-alpha/                    # Alpha Folklore Corpus (11,500 pairs)
│   │   ├── train.jsonl                # 9,752 training dialogues (6.66 MB)
│   │   └── validation.jsonl           # 1,748 validation dialogues (1.20 MB)
│   └── v3.0-grand/                    # Final Balanced Corpus (39,900 pairs)
│       ├── train.jsonl                # 35,910 training dialogues (36.74 MB)
│       └── validation.jsonl           # 3,990 validation dialogues (4.07 MB)
└── docs/
    ├── SLOVO_RESEARCH_ARTICLE.md      # Full engineering & linguistic story (RU)
    └── slovo_benchmark_report.html    # Interactive 48-direction evaluation report
```

---

## 🗺️ Supported Languages

- **Turkic:** Tatar, Bashkir, Chuvash, Sakha (Yakut), Tuvan, Khakas, Altai, Karachay-Balkar, Kumyk, Nogai, Crimean Tatar, Dolgan
- **Caucasian (Northeast & Northwest):** Chechen, Ingush, Avar, Lezgian, Dargwa, Lak, Tabasaran, Rutul, Aghul, Tsakhur, Kabardian (Circassian), Adyghe, Abaza, Abkhaz
- **Uralic (Finno-Ugric & Samoyedic):** Udmurt, Komi-Zyrian, Komi-Permyak, Erzya, Moksha, Meadow Mari, Hill Mari, Karelian, Veps, Nenets, Selkup, Khanty, Mansi, Kildin Sámi
- **Mongolic, Tungusic & Paleosiberian:** Buryat, Kalmyk, Evenki, Even, Nanai, Udege, Chukchi, Koryak, Itelmen, Nivkh, Aleut, Ket, Yukaghir
- **Slavic & Anchors:** Russian, Rusyn, Belarusian, Ukrainian, English (Global Bridge)

---

## 📊 Benchmarks & Empirical Evaluation

We evaluated **Slovo-4B** against the unadapted **Base `Qwen/Qwen3-4B` (`Q4_K_M`)** baseline under identical inference parameters (`llama-cpp-python`, CPU/APU edge runtime, `temperature=0.1`, `repeat_penalty=1.1`), using standard `sacrebleu` metrics (**`chrF++`**, **`spBLEU`** via FLORES-200 SentencePiece, and **`BLEU`**) alongside **Extended Cyrillic Orthography Fidelity**.

### 1. Ablation on Strictly Unseen Indigenous Hold-out (`n=54`, 0% Train Overlap)

To ensure zero data contamination, we isolated strictly unseen parallel translation pairs across 33 indigenous languages that have zero prompt or reference overlap with the training split:

| Model (`Q4_K_M`, 2.33 GB) | `chrF++` | `spBLEU` | `BLEU (intl)` | Extended Cyrillic Fidelity | Unseen Win Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Base `Qwen/Qwen3-4B`** *(No LoRA)* | `11.86` | `1.24` | `0.51` | `40.0%` | — |
| **`Slovo-4B`** *(Qwen3-4B + LoRA)* | **`34.66`** *(+22.8)* | **`23.57`** *(+22.3)* | **`23.39`** *(+22.9)* | **`80.0%`** *(2×)* | **`29 / 33` (`87.9%`)** |

<div align="center">
  <img src="assets/benchmarks/fig1_ablation_unseen_holdout.png" alt="Ablation on Unseen Indigenous Hold-out" width="88%">
</div>

<div align="center">
  <img src="assets/benchmarks/fig2_per_language_unseen_chrf.png" alt="Per-Language chrF++ Gains Across 33 Languages" width="92%">
</div>

*(Across the broader 184-pair validation split covering all 46 languages, `Slovo-4B` achieves `chrF++ = 72.69` vs. `13.15` for Base `Qwen3-4B`, and `86.2%` vs. `36.9%` Extended Cyrillic fidelity. Full per-language metrics are available in [`benchmarks/holdout_per_language.csv`](./benchmarks/holdout_per_language.csv).)*

### 2. Edge Quantization Trade-off (`Q4_K_M` 2.33 GB vs. `Q8_0` 3.99 GB)

We compared both official GGUF quantizations across matched evaluation subsets (`flores_80` and `holdout_92`) on consumer CPU hardware:

| Quantization | Size | External `chrF++` (`flores_80`) | Validation `chrF++` (`holdout_92`) | CPU Speed (`tok/s`) |
| :--- | :---: | :---: | :---: | :---: |
| **`Slovo-4B Q4_K_M`** | **2.33 GB** | **`13.69`** | `63.89` | **`12.12 – 14.29 tok/s`** *(up to `18.4 tok/s` long-form)* |
| **`Slovo-4B Q8_0`** | 3.99 GB | `13.53` | **`71.44`** | `8.52 – 8.79 tok/s` |

<div align="center">
  <img src="assets/benchmarks/fig3_quantization_q4_vs_q8.png" alt="Edge Quantization Q4_K_M vs Q8_0" width="94%">
</div>

### 3. Cross-Domain & Language Retention Profile (`FLORES-200`)

| Benchmark Split | Base `Qwen3-4B` (`chrF++`) | `Slovo-4B` (`chrF++`) | Notes |
| :--- | :---: | :---: | :--- |
| **Unseen Indigenous Hold-out (`n=54`)** | `11.86` | **`34.66`** | Target indigenous & cultural translation gain (`+22.8`) |
| **FLORES-200 `RU -> EN` (`n=30`)** | `60.69` | `52.87` | `100%` language compliance on general EN/RU tasks |
| **FLORES-200 `EN -> RU` (`n=30`)** | `48.88` | `30.78` | Retains fluent Russian generation (`100%` compliance) |
| **FLORES-200 News `tat/bak` (`n=200`)** | `21.90` | `13.38` | Out-of-domain modern scientific/medical news vs. folklore corpus |

<div align="center">
  <img src="assets/benchmarks/fig4_domain_shift_profile.png" alt="Cross-Domain Performance Profile" width="88%">
</div>

---

## 🚀 Quickstart

### 1. Load Datasets Directly

```python
from datasets import load_dataset

# Load the final v3.0-grand dataset directly from this repo
v3 = load_dataset(
    "json",
    data_files={
        "train": "datasets/v3.0-grand/train.jsonl",
        "validation": "datasets/v3.0-grand/validation.jsonl",
    },
)
print(v3)
```

### 2. Run Inference Locally (`llama-cpp-python` + GGUF)

```python
from huggingface_hub import hf_hub_download
from llama_cpp import Llama

model_path = hf_hub_download(
    repo_id="MarkusMarrei/slovo-4b-GGUF",
    filename="slovo-qwen3-4b-v3-q4_k_m.gguf",
)

llm = Llama(model_path=model_path, n_ctx=4096, n_gpu_layers=-1)
prompt = (
    "<|im_start|>user\n"
    "Напиши приветствие и пословицу на татарском языке с переводом."
    "<|im_end|>\n<|im_start|>assistant\n"
)

out = llm(prompt, max_tokens=256, temperature=0.3, repeat_penalty=1.1, stop=["<|im_end|>"])
print(out["choices"][0]["text"])
```

### 3. Attach Final LoRA Adapter (`peft`)

```python
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base_model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen3-4B", torch_dtype=torch.float16, device_map="auto")
model = PeftModel.from_pretrained(base_model, "MarkusMarrei/slovo-4b-lora")
tokenizer = AutoTokenizer.from_pretrained("MarkusMarrei/slovo-4b-lora")
```

---

<details>
<summary><b>🇷🇺 Нажмите здесь, чтобы открыть описание проекта и навигацию на русском языке</b></summary>
<br>

# 📖 Проект «Слово» (Slovo-4B)
### Открытая мультиязычная LLM и фольклорный корпус для 46 коренных и региональных языков России

**«Слово»** — это открытый проект по цифровому сохранению, изучению и поддержке **46 коренных, региональных и малочисленных языков народов России** (Кавказ, Поволжье, Урал, Сибирь, Крайний Север и Дальний Восток).

В основе проекта лежит принцип **Zero-Wikipedia**: мы полностью исключили машинный перевод и шаблонные статьи Википедии, построив корпуса на академических памятниках фольклора, героических эпосах (*Олонхо*, *Нарты*, *Гэсэр*, *Джангар*, *Урал-Батыр*, *Масторава*) и живых диалогах.

> **Зачем этот репозиторий на GitHub:** Из-за жёстких ограничений GitHub на размер файлов веса моделей и LoRA-адаптеров размещены на **Hugging Face**, а здесь собраны **оба ключевых датасета (`v0.1-alpha` и `v3.0-grand`)**, документация, история эволюции проекта, отчёт о тестировании и прямые ссылки на всю экосистему.

---

### 🌐 Полная карта релизов на Hugging Face

| Версия / Компонент | Ссылка на Hugging Face | Детали и размер |
| :--- | :--- | :--- |
| 🚀 **Флагманская модель (FP16)** | **[MarkusMarrei/slovo-4b](https://huggingface.co/MarkusMarrei/slovo-4b)** | Полные веса `Qwen 3 (4B)` в FP16 (`7.50 ГБ`) для серверов и исследований. |
| ⚡ **Квантования для ПК (GGUF)** | **[MarkusMarrei/slovo-4b-GGUF](https://huggingface.co/MarkusMarrei/slovo-4b-GGUF)** | Единый репозиторий с **`Q4_K_M` (`2.33 ГБ`, 18–19 т/с)** и **`Q8_0` (`3.99 ГБ`)** для LM Studio, Ollama и llama.cpp. |
| 🧩 **Финальная LoRA (`v3.0-grand`)** | **[MarkusMarrei/slovo-4b-lora](https://huggingface.co/MarkusMarrei/slovo-4b-lora)** | Адаптер под `Qwen/Qwen3-4B` (`126 МБ`, `r=16`, `alpha=32`, все 7 линейных проекций). |
| 📚 **Финальный датасет (`v3.0-grand`)** | **[MarkusMarrei/slovo-dataset](https://huggingface.co/datasets/MarkusMarrei/slovo-dataset)** | `39 900` диалогов (`35 910 train` + `3 990 val`). Также лежит в [`datasets/v3.0-grand/`](./datasets/v3.0-grand/). |
| 🏛️ **Альфа-модель и Альфа-LoRA** | **[MarkusMarrei/slovo-4b-folklore-alpha](https://huggingface.co/MarkusMarrei/slovo-4b-folklore-alpha)** | Первая исследовательская версия на `google/gemma-3-4b-it` (`r=32`, `alpha=64`, LoRA `125 МБ` + GGUF `Q8_0`). |
| 📜 **Альфа-датасет (`v0.1-alpha`)** | **[MarkusMarrei/slovo-folklore-corpus-alpha](https://huggingface.co/datasets/MarkusMarrei/slovo-folklore-corpus-alpha)** | Первый фольклорный корпус на `11 500` пар (`9 752 train` + `1 748 val`). Также лежит в [`datasets/v0.1-alpha/`](./datasets/v0.1-alpha/). |

---

### 📈 Краткая история развития проекта

1. **Этап 1 — `v0.1-alpha` (Gemma 3 4B, 11 500 пар):**  
   Первый пилот подтвердил гипотезу: небольшая 4B-модель способна усваивать редкие языки без Википедии. Но выявился «регистровый перекос» — на обычные бытовые вопросы модель отвечала высоким эпическим стилем, а также обрывала длинные тексты.
2. **Этап 2 — Работа над ошибками (`v2.0 / v2.5`):**  
   Диагностика показала, что короткие словарные пары ломают длину генерации (модель слишком рано ставит стоп-токен).
3. **Этап 3 — `v3.0-grand` (Qwen 3 4B, 39 900 пар):**  
   Мы пересобрали сбалансированный корпус по 46 языкам (~600–650 пар на язык) и добавили мощные **русский (5 000)** и **английский (5 000)** интеллектуальные якоря. Обучение на базе **Qwen 3 (4B)** с адаптацией всех 7 матриц проекций прошло с идеальной сходимостью (лосс снизился с **5.50 до 0.0446**), а GGUF-версия `Q4_K_M` стабильно работает даже на обычном ноутбуке без дискретной видеокарты.

---

### 📊 Краткие результаты бенчмарков

- **Строгий Hold-out без пересечения с обучением (`n=54`, 33 языка):** прирост относительно базовой `Qwen/Qwen3-4B` составил **`11.86 → 34.66 chrF++`** (`+22.8`), **`1.24 → 23.57 spBLEU`**, сохранность редкой кириллицы удвоилась с **`40.0%` до `80.0%`** (улучшение на **29 из 33 языков — 87.9%**). На полном валидационном срезе (`n=184`, 46 языков) — `chrF++ = 72.69` против `13.15` у базы.
- **Квантование `Q4_K_M` (2.33 ГБ) vs `Q8_0` (3.99 ГБ):** 4-битная версия сохраняет качество на внешнем тесте (`13.69` vs `13.53 chrF++`) и работает на CPU в **1.4–1.7 раза быстрее** (`12.1–14.3 т/с` на переводах, до `18.4 т/с` на связном тексте).

---

### 📂 Подробнее внутри репозитория

- [`datasets/`](./datasets/) — исходные файлы обоих поколений датасетов (`v0.1-alpha` и `v3.0-grand`) в формате `.jsonl`.
- [`benchmarks/`](./benchmarks/) — сырые и сводные таблицы метрик (`chrF++`, `spBLEU`, `BLEU`) и графики [`assets/benchmarks/`](./assets/benchmarks/).
- [`docs/SLOVO_RESEARCH_ARTICLE.md`](./docs/SLOVO_RESEARCH_ARTICLE.md) — подробная статья-хроника о создании проекта.
- [`docs/slovo_benchmark_report.html`](./docs/slovo_benchmark_report.html) — интерактивный HTML-отчёт проверки модели по 48 направлениям.

---

### 📄 Технический отчёт (Zenodo) и цитирование

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25148374.svg)](https://doi.org/10.5281/zenodo.25148374)

- **Статья-отчёт (EN + RU PDF, 19 стр.):** [Slovo-4B: Fine-Tuning a 4-Billion-Parameter Multilingual Language Model for 46 Indigenous and Regional Languages via Authentic Folklore Corpora](https://zenodo.org/records/25148374)
- **Автор:** Markus Marrei · **ORCID:** [0009-0008-8098-2652](https://orcid.org/0009-0008-8098-2652)
- **Version DOI (`1.0.0`):** [`10.5281/zenodo.25148374`](https://doi.org/10.5281/zenodo.25148374) · **Concept DOI (все версии):** [`10.5281/zenodo.25148373`](https://doi.org/10.5281/zenodo.25148373)

```bibtex
@techreport{marrei2026slovo,
  author       = {Marrei, Markus},
  title        = {{Slovo-4B: Fine-Tuning a 4-Billion-Parameter Multilingual Language Model for 46 Indigenous and Regional Languages via Authentic Folklore Corpora}},
  year         = {2026},
  month        = dec,
  institution  = {Zenodo},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25148374},
  url          = {https://doi.org/10.5281/zenodo.25148374}
}
```

</details>

---

## 📄 Technical Report & Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25148374.svg)](https://doi.org/10.5281/zenodo.25148374)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--8098--2652-brightgreen.svg)](https://orcid.org/0009-0008-8098-2652)

The complete bilingual (**English + Russian**, 19 pages) engineering and benchmark report is published with open access on **Zenodo**:

- **Report URL:** [https://zenodo.org/records/25148374](https://zenodo.org/records/25148374)
- **Version DOI (`1.0.0`):** [`10.5281/zenodo.25148374`](https://doi.org/10.5281/zenodo.25148374) · **Concept DOI (All Versions):** [`10.5281/zenodo.25148373`](https://doi.org/10.5281/zenodo.25148373)
- **Author:** Markus Marrei · **ORCID:** [0009-0008-8098-2652](https://orcid.org/0009-0008-8098-2652)
- **Highlights:** Zero-Wikipedia corpus engineering (`v0.1-alpha` → `v3.0-grand`), multi-GPU `gemma-4` PCIe bottleneck vs. single-GPU `Qwen3-4B` LoRA training, two-stage GGUF quantization, `sacrebleu` benchmarks (`11.86 → 34.66 chrF++`, `40% → 80%` Extended Cyrillic), and transparent failure-mode analysis.

```bibtex
@techreport{marrei2026slovo,
  author       = {Marrei, Markus},
  title        = {{Slovo-4B: Fine-Tuning a 4-Billion-Parameter Multilingual Language Model for 46 Indigenous and Regional Languages via Authentic Folklore Corpora}},
  year         = {2026},
  month        = dec,
  institution  = {Zenodo},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.25148374},
  url          = {https://doi.org/10.5281/zenodo.25148374}
}
```

---

## 📜 License & Citation

- **Code, Documentation & Production Qwen3 Weights:** [Apache 2.0 License](./LICENSE)
- **Datasets (`datasets/v0.1-alpha` & `datasets/v3.0-grand`):** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) *(non-commercial research & preservation)*
- **Technical Report (`Zenodo`):** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Alpha Prototype (`slovo-4b-folklore-alpha`):** Subject to [Gemma Terms of Use](https://ai.google.dev/gemma/terms)
