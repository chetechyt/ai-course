# 🎓 Ep 21 · Tokens

<p>
<a href="https://youtu.be/D5ASgzWPxwk"><img src="https://img.shields.io/badge/▶️_watch-Ep_21_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 21 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/D5ASgzWPxwk"><img src="https://i.ytimg.com/vi/D5ASgzWPxwk/maxresdefault.jpg" alt="Ep 21 thumbnail: Tokens" width="560"/></a>

> **In one line:** a chatbot never sees letters or words. It sees **tokens**: word pieces, each with a **number**.

## 🍵 What the AI sees

*"I love chai."* → **4 tokens** → **40, 3047, 73225, 13** (GPT-4o's tokenizer).

## 🧱 Why not letters, or whole words?

| Option | Problem |
|:--|:--|
| **Letters** | Sequences get very long; each letter means little |
| **Whole words** | Too many words; new or rare words break it |
| **Tokens (word pieces)** ✅ | Like LEGO bricks: common pieces, any word can be built |

*unbelievable* → un + believ + able · *tokenization* → token + ization · *Chetech* → Che + tech. The **space** travels with the word.

## 🧩 Byte pair encoding (BPE), by hand

Start from characters, then **glue the most common neighbouring pair**, again and again (*low, lower, lowest, slow* → "lo" → "low" …). The list ends up with about **200,000** tokens (GPT-4o).

```mermaid
flowchart LR
    C["l · o · w · e · r"] -->|"glue the commonest pair"| A["lo · w · e · r"] -->|again| B["low · e · r"] -->|again| D["low · er"]
    style D fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

Rule of thumb: **1 token ≈ ¾ of an English word**, so 128,000 tokens ≈ 96,000 words.

## 🍓 The strawberry puzzle

Asked how many R's are in *strawberry*, chatbots famously got it wrong: they see word pieces, not letters. Numbers split oddly too: **2026** → 202 + 6.

## 🌏 Not every language costs the same

The same sentence: **English 8** tokens, **Hindi 9**, **Kannada 12**. An Oxford study (2023) found gaps of **up to 15×** between languages. More tokens = higher **price**, more **memory** used, slower **speed**.

## ⚠️ Common mix-up

A token is **not** just a word: it can be part of a word, a space plus a word, or punctuation.

## 📜 History

BPE began as a **compression** trick (Gage, **1994**), was used for translation (Sennrich et al., **2016**), and GPT-2 (**2019**) applied it to raw **bytes**.

## 🔜 Next

A token number is like a **locker number**: it says nothing about meaning. Meaning comes with **embeddings** (Ep 22).

## 💬 Question for the comments

Into how many tokens do you think your name gets split?

## 📚 Sources (facts as of December 2026)

- Token splits and IDs: GPT-4o tokenizer (o200k_base). OpenAI Help Center, *What are tokens and how to count them*.
- P. Gage (1994). Sennrich, Haddow & Birch (2016). Radford et al., GPT-2 (2019).
- Petrov, La Malfa, Torr & Bibi, *Language Model Tokenizers Introduce Unfairness Between Languages* (Oxford, 2023).

<sub>The BPE example is simplified for illustration.</sub>

---

⬅️ [Ep 20 · RNNs & LSTMs](../ep20-rnns-lstms/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 22 · Embeddings](../ep22-embeddings/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
