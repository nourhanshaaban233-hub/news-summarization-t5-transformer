# 📰 News Article Summarization with T5

A PyTorch fine-tuning pipeline that teaches Google's **T5** transformer to turn long news articles into short highlight-style summaries.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Training%20loop-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)
![ROUGE-1](https://img.shields.io/badge/ROUGE--1-0.339-0A7D70)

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
    F --> I[Beam search generation<br/>4 beams, ≤ 40 tokens]
    I --> J[Evaluation<br/>ROUGE · perplexity · BERTScore]
```

## Results (one epoch, t5-small, validation set)

| Metric | Score | Meaning |
|---|---|---|
| **ROUGE-1** | **0.339** | ~34% unigram overlap with the human highlights |
| **ROUGE-2** | **0.160** | ~16% bigram overlap |
| **ROUGE-L** | **0.319** | Longest-common-subsequence overlap |
| **Perplexity** | **4.24** | How confidently the model predicts the reference summary (lower is better) |
| BERTScore | computed in the notebook | Semantic similarity using BERT embeddings |

## How it works

1. **Prepare the data.** Lower-case the articles and highlights, collapse extra whitespace, then split into training and validation sets.
2. **Tokenise.** A custom `ArticleSummaryDataset` encodes each article and its target summary with fixed-length padding and truncation, and returns input IDs and attention masks.
3. **Train.** Custom `train_batch` and `validate_batch` functions run the model on GPU, with a small `TrainingProgressTracker` that logs train and validation loss as it goes.
4. **Generate.** Beam search (4 beams, early stopping, at most 40 tokens) writes a summary for every validation article.
5. **Evaluate.** ROUGE-1/2/L for word overlap, perplexity for fluency and BERTScore for meaning. Each metric is explained in the notebook.

## Next steps

- Train for more epochs. One epoch already gives ROUGE-1 ≈ 0.34.
- Compare `t5-small` with `t5-base` / `flan-t5`.
- Serve the model behind a small API.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/news-summarization-t5-transformer.git
cd news-summarization-t5-transformer
pip install -r requirements.txt
jupyter lab notebooks/t5_news_article_summarization.ipynb
```

Place the training file as `TRAIN.csv`, with columns `id`, `article` and `highlights`, next to the notebook. The public [CNN/DailyMail dataset](https://huggingface.co/datasets/cnn_dailymail) has this format. A GPU is recommended.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221)
