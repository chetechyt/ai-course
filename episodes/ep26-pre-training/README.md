# 🎓 Ep 26 · Pre-training

<p>
<a href="https://youtu.be/XtjmlRqAnvw"><img src="https://img.shields.io/badge/▶️_watch-Ep_26_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 26 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/XtjmlRqAnvw"><img src="https://i.ytimg.com/vi/XtjmlRqAnvw/maxresdefault.jpg" alt="Ep 26 thumbnail: Pre-training" width="560"/></a>

> **In one line:** before ChatGPT could answer anything, it played one game trillions of times: **guess the next word**. The result is a **base model**: a brilliant autocomplete, not yet an assistant.

## 🎯 The text is its own answer key

Take any sentence, hide the next word, guess, check. **Every word is a lesson**, and nobody has to label anything.

*"The capital of Karnataka is…"* → guessing **Bengaluru** needs real knowledge. So one guessing game teaches **facts, grammar and some reasoning**.

## 📚 How much text?

| Model | Training text |
|:--|:--|
| GPT-3 (2020) | about **300 billion** tokens |
| Llama 3 (Meta, 2024) | over **15 trillion** tokens |

15 trillion tokens ≈ 11 trillion words: reading at 250 words a minute, 8 hours a day, that's far more than a human lifetime.

## 🌐 Where it comes from, and cleaning

Mostly the public web (**Common Crawl** has crawled it since 2007/2008), plus books, code and more. It must be cleaned: GPT-3's team filtered **45 TB** of compressed Common Crawl text down to **570 GB**.

```mermaid
flowchart LR
    W["🌐 Raw web text"] --> C["🧹 Clean & filter<br/>remove junk, duplicates"] --> T["🔢 Tokens"] --> G["🎯 Guess the next word<br/>trillions of times"] --> B["🤖 Base model"]
    style B fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## ⚡ How much computing?

Llama 3.1 trained on over **16,000** H100 GPUs. DeepSeek-V3 used about **2.7 million** H800 GPU hours for pre-training, done in under two months.

## 🤖 A base model isn't an assistant yet

Ask a base model *"What is the capital of Australia?"* and it may continue with *more questions*, like a quiz sheet, instead of answering. Turning it into a helpful assistant is **post-training** (Ep 29).

## 💬 Question for the comments

Write a sentence where guessing the next word needs real knowledge. What's yours?

## 📚 Sources (facts as of December 2026)

- Brown et al., GPT-3 (2020): 300B tokens; 45 TB → 570 GB.
- Meta, *Introducing Meta Llama 3* (April 2024); Llama 3.1 (July 2024).
- DeepSeek-AI, *DeepSeek-V3 Technical Report* (December 2024). Common Crawl.

<sub>The Australia example is made up for illustration.</sub>

---

⬅️ [Ep 25 · Encoders vs decoders](../ep25-bert-vs-gpt/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 27 · Scaling laws](../ep27-scaling-laws/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
