# 🎓 Ep 24 · The transformer

<p>
<a href="https://youtu.be/UKJlGR7HbP4"><img src="https://img.shields.io/badge/▶️_watch-Ep_24_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 24 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/UKJlGR7HbP4"><img src="https://i.ytimg.com/vi/UKJlGR7HbP4/maxresdefault.jpg" alt="Ep 24 thumbnail: The transformer" width="560"/></a>

> **In one line:** ChatGPT, Gemini and Claude share one design: the **transformer** (2017), a tall stack of blocks where words **talk** (attention), then **think** (a small network).

## 🏷️ The "T" in GPT

**G**enerative **P**re-trained **T**ransformer. The design comes from Google's paper *Attention Is All You Need* (**2017**).

## 🔢 Word order: position stamps

Attention looks at all words at once (Ep 23), so it can't see order by itself. *"Dog bites man"* and *"Man bites dog"* would look the same. Each token gets a **position stamp** added to its embedding (the original paper made them from waves).

## 🧱 One block: talk, then think

```mermaid
flowchart TB
    IN["📥 Token lists<br/>(embedding + position)"] --> A["💬 Attention<br/>words talk to each other"]
    A --> F["🧠 Small network<br/>each word thinks on its own"]
    F --> OUT["📤 Updated lists → next block"]
    IN -. "shortcut" .-> A
    A -. "shortcut" .-> F
    style A fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

- **Talk:** attention mixes in information from other words.
- **Think:** a small feed-forward network works on each word. Research suggests these layers act partly like a **memory for facts** (Geva et al. 2021; Meng et al. 2022).

## 🛟 Two small helpers

| Helper | Why |
|:--|:--|
| **Shortcuts** (residual connections, ResNet 2015) | Each block adds a change on top of what came in, so deep stacks keep learning |
| **Normalisation** | Keeps the numbers in a steady range |

## 🏗️ Stack them up

The original model had **6 blocks** in each half and the big version trained in **3.5 days on 8 GPUs**. GPT-3 had **96 layers**, each list **12,288** numbers long.

## 🎯 Picking the next word

After the last block, the final word's list is turned into a **score for every token** in the vocabulary, and the next word is picked from those (Ep 28).

## 🖼️ Not just text

The same design reads images cut into patches (*An Image is Worth 16×16 Words*, 2020).

## 💬 Question for the comments

Write two sentences with exactly the same words, in a different order, that mean different things.

## 📚 Sources (facts as of December 2026)

- Vaswani et al., *Attention Is All You Need* (2017).
- He et al., ResNet (2015). Brown et al., GPT-3 (2020).
- Geva et al. (2021); Meng et al. (2022). Dosovitskiy et al. (2020).

<sub>Example sentences and number lists are made up for illustration.</sub>

---

⬅️ [Ep 23 · Attention](../ep23-attention/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 25 · Encoders vs decoders](../ep25-bert-vs-gpt/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
