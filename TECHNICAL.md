# How the news summariser works

This guide shows how an article becomes a short summary, and how the model learned to write it. There is no code here, only diagrams and tables.

[Back to the project](README.md)

---

## 1. Architecture

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S0["<b>Input</b><br/>Article and its<br/>human highlights"]
    S1["<b>Clean</b><br/>Small letters<br/>extra spaces out"]
    S2["<b>Tokens</b><br/>Text becomes<br/>numbers"]
    S3["<b>T5-small</b><br/>Reads the article<br/>writes word by word"]
    S4["<b>Output</b><br/>Summary of up to<br/>40 tokens"]
    S0 --> S1 --> S2 --> S3 --> S4
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S0 k0
    classDef k1 fill:#FDF1D2,stroke:#C98A0B,stroke-width:1.5px,color:#5C3E00
    class S1 k1
    classDef k2 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class S2 k2
    classDef k3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class S3 k3
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class S4 k4
```

## 2. Learning steps

| Step | Input | What happens | Rule | Output |
|---|---|---|---|---|
| **1. Clean** | 287,113 articles | Small letters and single spaces. A short task text is added before each article | Same steps for article and highlights | Clean pairs |
| **2. Split** | Clean pairs | Divide the articles | 80% to learn, 20% to check | 229,690 and 57,423 |
| **3. Tokens** | Text | Words become numbers the model knows | Article up to 512 tokens, summary up to 40. Short text is filled, long text is cut | Equal-size blocks |
| **4. Batches** | Blocks | Articles are given to the model in small groups | 6 articles in each group | Batches on the graphics card |
| **5. Learn** | Batches | The model guesses the summary, the error is measured, and the weights change a little | Start speed 0.00003, going down to 0. One round | Trained model |
| **6. Check** | Other 20% | Same measure, but nothing changes in the model | - | Error on new articles |

## 3. One learning step

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S0["<b>Batch</b><br/>6 articles"]
    S1["<b>Guess</b><br/>Summary tokens"]
    S2["<b>Error</b><br/>Guess against the<br/>human highlights"]
    S3["<b>Correct</b><br/>Change the weights<br/>and lower the speed"]
    S4["<b>Better model</b><br/>Next batch"]
    S0 --> S1 --> S2 --> S3 --> S4
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S0 k0
    classDef k2 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class S1,S3 k2
    classDef k3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class S2 k3
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class S4 k4
```

## 4. Writing a summary

```mermaid
%%{init: {'theme':'base','flowchart':{'curve':'basis','htmlLabels':true},'themeVariables':{'fontSize':'14px','primaryColor':'#D7F2EE','primaryBorderColor':'#0A7D70','primaryTextColor':'#053B35','secondaryColor':'#E4E1FA','secondaryBorderColor':'#5A48C2','secondaryTextColor':'#2A1F72','tertiaryColor':'#FDF1D2','tertiaryBorderColor':'#C98A0B','tertiaryTextColor':'#5C3E00','lineColor':'#7A8BA0','clusterBkg':'#F4F7FB','clusterBorder':'#B8C4D6','edgeLabelBackground':'#FFFFFF','actorBkg':'#D7F2EE','actorBorder':'#0A7D70','actorTextColor':'#053B35','signalColor':'#5A6B80','noteBkgColor':'#FDF1D2','noteBorderColor':'#C98A0B','labelBoxBkgColor':'#E4E1FA','cScale0':'#0A7D70','cScale1':'#5A48C2','cScale2':'#E07A5F','cScale3':'#2C62A0','cScale4':'#C98A0B','cScale5':'#C2477D','cScale6':'#4C8A2B','cScale7':'#0E9AA7','cScaleLabel0':'#ffffff','cScaleLabel1':'#ffffff','cScaleLabel2':'#ffffff','cScaleLabel3':'#ffffff','cScaleLabel4':'#ffffff','cScaleLabel5':'#ffffff','cScaleLabel6':'#ffffff','cScaleLabel7':'#ffffff'}}}%%
flowchart LR
    S0["<b>New article</b><br/>Clean and make tokens"]
    S1["<b>Beam search</b><br/>Keep the 4 best<br/>unfinished sentences"]
    S2["<b>Stop</b><br/>End sign or<br/>40 tokens"]
    S3["<b>Best one</b><br/>Tokens back to text"]
    S0 --> S1 --> S2 --> S3
    classDef k0 fill:#D7F2EE,stroke:#0A7D70,stroke-width:1.5px,color:#053B35
    class S0 k0
    classDef k2 fill:#E4E1FA,stroke:#5A48C2,stroke-width:1.5px,color:#2A1F72
    class S1 k2
    classDef k3 fill:#DCEBFB,stroke:#2C62A0,stroke-width:1.5px,color:#12345C
    class S2 k3
    classDef k4 fill:#E2F4D8,stroke:#4C8A2B,stroke-width:1.5px,color:#24451A
    class S3 k4
```

## 5. How quality is measured

| Measure | Input | What it compares | Result |
|---|---|---|---|
| ROUGE-1 | Summary and highlights | Same single words | 0.339 |
| ROUGE-2 | Summary and highlights | Same pairs of words | 0.160 |
| ROUGE-L | Summary and highlights | Longest shared order of words | 0.319 |
| Perplexity | Error on new articles | How surprised the model is. Lower is better | 4.24 |
| BERTScore | Summary and highlights | Same meaning, with other words | In the notebook |

## 6. Libraries and functions

| Library | Functions | Used here for |
|---|---|---|
| pandas | `read_csv` `sample` `drop` | Load and split the articles |
| Transformers | `T5Tokenizer` `T5ForConditionalGeneration` | Tokens and the model |
| Transformers | `get_linear_schedule_with_warmup` `generate` | Lower the learning speed, write the summary |
| PyTorch | `Dataset` `DataLoader` `AdamW` | Batches and learning |
| rouge, bert_score | `Rouge` `score` | Compare with the human highlights |
| math | `exp` | Turn the error into perplexity |

## 7. Limits

- One learning round only. More rounds should help.
- Articles longer than 512 tokens are cut, so facts at the end are lost.
- The model can write a sentence that is not in the article. ROUGE does not find this.

---

[Back to the project](README.md)
