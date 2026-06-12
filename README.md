# M07 D01 Transfer Learning (Colab lectures)

Google Colab versions of the three M07 D01 lecture notebooks. Each file has the full inline code (the Julie versions call helper scripts in `src/` instead).

## Contents

| File | Topic |
|------|-------|
| `00-Transfer_Learning_and_the_Adaptation_Spectrum-colab.ipynb` | Transfer learning and the adaptation spectrum |
| `01_Supervised_Fine_Tuning_with_TRL-colab.ipynb` | Supervised fine-tuning with TRL |
| `02_Adapters_LoRA_and_QLoRA-colab.ipynb` | Adapters, LoRA and QLoRA |

## Bundled data

| Path | Used by |
|------|---------|
| `src/hymenoptera_data/` | Lecture 00 (ants vs bees image classification demo) |

## Setup

1. Open a notebook in [Google Colab](https://colab.research.google.com/).
2. Choose **Runtime > Change runtime type > T4 GPU** for the language-model lectures (01 and 02).
3. Run the first setup cell. It installs the pinned packages listed in `requirements.txt`.

## External resources

Lectures 01 and 02 load models and datasets from the Hugging Face Hub at runtime. Diagrams are served from Jedha's S3 bucket.

## Suggested order

1. Transfer Learning and the Adaptation Spectrum
2. Supervised Fine-Tuning with TRL
3. Adapters, LoRA and QLoRA
