# 📰 News Summarization with T5

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.svg">
  <img src="assets/overview-light.svg" width="480" alt="A small language model learns to write the highlights. A long article goes into the small T5 model and a short summary comes out. 229,690 articles to learn from. 0.34 ROUGE-1, one training round.">
</picture>
</p>

A small language model learns to turn a long news article into a few highlight sentences.

- **Problem:** Reading full articles takes time, and the ready-made T5 model was not trained for this highlight style.
- **Approach:** Trained T5-small on 229,690 news articles with human-written highlights, using a training loop written by hand in PyTorch.
- **Result:** After one training round, the summaries score 0.34 on ROUGE-1, which measures shared words with the human highlights (0 = none, 1 = the same words). It is a working first version, with clear room to improve.

**[Open the notebook](notebooks/t5_news_article_summarization.ipynb)** · [Run it yourself](#how-to-run)

*Python, PyTorch, Hugging Face Transformers · CNN / Daily Mail style articles*

---

## Results in detail

| Metric | Score | Meaning |
|---|---|---|
| **ROUGE-1** | **0.339** | ~34% unigram overlap with the human highlights |
| **ROUGE-2** | **0.160** | ~16% bigram overlap |
| **ROUGE-L** | **0.319** | Longest-common-subsequence overlap |
| **Perplexity** | **4.24** | How confidently the model predicts the reference summary (lower is better) |
| BERTScore | computed in the notebook | Semantic similarity using BERT embeddings |

## The data and the model

- **Data:** ~287K news articles with human-written highlights (CNN / Daily Mail format): `article` → `highlights`
- **Split:** 229,690 training / 57,423 validation articles (80/20)
- **Model:** `t5-small` (`T5ForConditionalGeneration`) with `T5Tokenizer`
- **Training:** Hand-written PyTorch loop, AdamW (lr 3e-5), linear learning-rate schedule, GPU
- **Lengths:** Articles truncated to 512 tokens, summaries to 40 tokens

## How it works

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontFamily':'Segoe UI, Inter, Helvetica, Arial, sans-serif','fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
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
    classDef c0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class A,H c0
    classDef c1 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class B,I c1
    classDef c2 fill:#FCE3DA,stroke:#E07A5F,stroke-width:1.5px,color:#6B2A17
    class C,J c2
    classDef c3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class D c3
    classDef c4 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class E c4
    classDef c5 fill:#FBE0EC,stroke:#C2477D,stroke-width:1.5px,color:#5E1638
    class F c5
    classDef c6 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class G c6
```

## Step by step

1. **Prepare the data.** Lower-case the articles and highlights, collapse extra whitespace, then split into training and validation sets.
2. **Tokenise.** A custom `ArticleSummaryDataset` encodes each article and its target summary with fixed-length padding and truncation, and returns input IDs and attention masks.
3. **Train.** Custom `train_batch` and `validate_batch` functions run the model on GPU, with a small `TrainingProgressTracker` that logs train and validation loss as it goes.
4. **Generate.** Beam search (4 beams, early stopping, at most 40 tokens) writes a summary for every validation article.
5. **Evaluate.** ROUGE-1/2/L for word overlap, perplexity for fluency and BERTScore for meaning. Each metric is explained in the notebook.

## Next steps

- Train for more rounds, and compare with a simple baseline: the first three sentences of the article.
- Compare `t5-small` with `t5-base` / `flan-t5`.
- Serve the model behind a small API.

## How to run

```bash
git clone https://github.com/nourhanshaaban233-hub/news-summarization-t5-transformer.git
cd news-summarization-t5-transformer
pip install -r requirements.txt
jupyter lab notebooks/t5_news_article_summarization.ipynb
```

Place the training file as `TRAIN.csv`, with columns `id`, `article` and `highlights`, next to the notebook. The public [CNN/DailyMail dataset](https://huggingface.co/datasets/abisee/cnn_dailymail) has this format. A GPU is recommended.

---

**Nourhan Aly El-Deweek** · [LinkedIn](https://www.linkedin.com/in/nourhan-aly-el-deweek-09853a221) · [More projects](https://github.com/nourhanshaaban233-hub)
