# 📰 News Article Summarization with T5

A PyTorch fine-tuning pipeline that teaches Google's **T5** transformer to turn long news articles into short highlight-style summaries.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Training%20loop-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)
![Status](https://img.shields.io/badge/Status-Training%20pipeline-A1600F)

---

## Overview

| | |
|---|---|
| **Data** | ~287K news articles with human-written highlights (CNN / Daily Mail format): `article` → `highlights` |
| **Split** | 229,690 training / 57,423 validation articles (80/20) |
| **Model** | `t5-small` (`T5ForConditionalGeneration`) with `T5Tokenizer` |
| **Training** | Hand-written PyTorch loop, AdamW (lr 3e-5), linear learning-rate schedule, GPU |
| **Lengths** | Articles truncated to 512 tokens, summaries to 40 tokens |

## Architecture

```mermaid
flowchart LR
    A[News articles<br/>+ highlights] --> B[Clean text<br/>lower-case, collapse whitespace]
    B --> C[Train / validation<br/>split 80/20]
    C --> D[T5 tokenizer<br/>article ≤ 512 tokens<br/>summary ≤ 40 tokens]
    D --> E[ArticleSummaryDataset<br/>+ DataLoader]
    E --> F[T5-small<br/>encoder–decoder]
    F --> G[Cross-entropy loss<br/>AdamW + linear schedule]
    G --> H[Train & validation<br/>loss tracker]
    F -.next step.-> I[Generate summaries<br/>+ ROUGE evaluation]
```

## How it works

1. **Prepare the data.** Lower-case the articles and highlights, collapse extra whitespace, then split into training and validation sets.
2. **Tokenise.** A custom `ArticleSummaryDataset` encodes each article and its target summary with fixed-length padding and truncation, and returns input IDs and attention masks.
3. **Train.** Custom `train_batch` and `validate_batch` functions run the model on GPU, with a small `TrainingProgressTracker` that logs train and validation loss as it goes. The first logged training loss is about 2.43.

## Status and next steps

The training pipeline is complete. Next:
- Train for several epochs and save the fine-tuned model.
- **Generate summaries** for unseen articles and score them with **ROUGE-1/2/L**.
- Compare `t5-small` with `t5-base` / `flan-t5`.
- Serve the model behind a small API.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/t5-news-summarization.git
cd t5-news-summarization
pip install -r requirements.txt
jupyter lab notebooks/t5_news_article_summarization.ipynb
```

Place the training file as `TRAIN.csv`, with columns `id`, `article` and `highlights`, next to the notebook. The public [CNN/DailyMail dataset](https://huggingface.co/datasets/cnn_dailymail) has this format. A GPU is recommended.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
