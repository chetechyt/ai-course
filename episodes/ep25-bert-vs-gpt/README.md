# 🎓 Ep 25 · BERT vs GPT

<p>
<a href="https://youtu.be/Azy-HZUPmm8"><img src="https://img.shields.io/badge/▶️_watch-Ep_25_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 25 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/Azy-HZUPmm8"><img src="https://i.ytimg.com/vi/Azy-HZUPmm8/maxresdefault.jpg" alt="Ep 25 thumbnail: BERT vs GPT" width="560"/></a>

> **In one line:** the original transformer had two halves. **BERT** kept the **encoder** (reads both ways, fills blanks); **GPT** kept the **decoder** (looks back only, guesses the next word), and the decoder won the chatbot race.

## 🔀 Two halves

```mermaid
flowchart LR
    T["🏗️ Transformer (2017)<br/>encoder + decoder"] --> E["📖 Encoder only<br/>BERT"]
    T --> D["✍️ Decoder only<br/>GPT, ChatGPT, Gemini, Claude"]
    T --> B["🔁 Both<br/>T5"]
    style D fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 📖 BERT: fill in the blank

*"I drank a hot cup of ____ this morning."* BERT hides about **15%** of the tokens and learns to fill them in, looking **both left and right**. Trained on BooksCorpus and English Wikipedia (about **3.3 billion words**, Google, 2018).

## ✍️ GPT: guess the next word

GPT (OpenAI, June **2018**) only looks **back**, and learns by guessing the next word. Guessing next words, one after another, **writes text**, which is exactly what a chatbot does.

## 🏁 Why the decoder won

| | Encoder (BERT) | Decoder (GPT) |
|:--|:--|:--|
| Looks | Both directions | Back only |
| Great at | Understanding, labelling, search | Writing, chatting |
| Can write long answers? | Not naturally | Yes |

GPT-3 (2020) showed a big decoder could do many tasks just from a prompt. A 2022 study (Wang et al.) found decoder-only models did best at zero-shot tasks after next-word training.

## 🔍 Encoders still work quietly

In **October 2019**, Google added BERT to Search, helping with about **1 in 10** US English searches, e.g. *"2019 brazil traveler to usa need a visa"*, where the word **to** matters.

## 💬 Question for the comments

Fill in the blank like BERT: *"I drank a hot cup of ____ this morning."* What's your word?

## 📚 Sources (facts as of December 2026)

- Devlin et al., BERT (Google, 2018). Google Search blog (October 2019).
- Radford et al., GPT (OpenAI, 2018). Brown et al., GPT-3 (2020).
- Wang et al. (2022). Raffel et al., T5 (Google, 2019).

<sub>Example sentences are made up for illustration.</sub>

---

⬅️ [Ep 24 · The Transformer](../ep24-transformer/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 26 · Pre-training](../ep26-pre-training/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
