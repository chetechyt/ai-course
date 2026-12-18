# 🎓 Ep 23 · Attention

<p>
<a href="https://youtu.be/BTkXrmVPrUw"><img src="https://img.shields.io/badge/▶️_watch-Ep_23_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 23 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/BTkXrmVPrUw"><img src="https://i.ytimg.com/vi/BTkXrmVPrUw/maxresdefault.jpg" alt="Ep 23 thumbnail: Attention" width="560"/></a>

> **In one line:** with **attention**, every word looks at the other words and decides **which ones matter to it**, all at once.

## 🐾 What does "it" mean?

- *"The animal didn't cross the street because **it** was too **tired**."* → **it = the animal**.
- Change one word: *"…because **it** was too **wide**."* → **it = the street**.

## 🔑 Question, label, content

Every word makes three things, like books in a library:

| Part | Library picture | Name |
|:--|:--|:--|
| **What am I looking for?** | Your search | **Query** |
| **What do I offer?** | The label on the spine | **Key** |
| **What do I carry?** | The book's content | **Value** |

## 🏞️ Worked example: "I sat on the river bank"

```mermaid
flowchart LR
    B["🏦? bank"] -->|"70%"| R["river"]
    B -->|"20%"| S["sat"]
    B -->|"10%"| O["other words"]
    R --> N["🏞️ bank = riverside"]
    style N fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

*bank* matches its query against every key, mostly picks **river**, and blends in their values: a **new list of numbers** that now means *riverside*.

## ⚡ All at once

Unlike an RNN (Ep 20), attention handles **every word at the same time**, which suits parallel chips.

## 🧠 Many heads

Each **head** looks for a different kind of link. GPT-3 had **96 heads** in each of **96 layers**. In BERT, some heads were found to track grammar links (Clark et al., 2019).

## 💸 Why long chats cost more

Every word looks at every other word, so the cost grows with the **square** of the length: double the text, about 4× the work.

## ⚠️ Common mix-up

Attention isn't focus or awareness. And a high attention score isn't an **explanation** of why the model answered as it did (Jain & Wallace, 2019).

## 📜 History

Bahdanau, Cho & Bengio (**2014**) added attention to translation; *Attention Is All You Need* (Google, **2017**) built the whole model from it (Ep 24).

## 💬 Question for the comments

Write a sentence where "it" could mean two different things depending on one word.

## 📚 Sources (facts as of December 2026)

- Bahdanau, Cho & Bengio (2014). Vaswani et al. (2017) and Google's 2017 Transformer blog post.
- Brown et al., GPT-3 (2020): 96 heads × 96 layers.
- Clark, Khandelwal, Levy & Manning (2019). Jain & Wallace, *Attention is not Explanation* (2019).

<sub>The 70/20/10 percentages are made up for illustration.</sub>

---

⬅️ [Ep 22 · Embeddings](../ep22-embeddings/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 24 · The Transformer](https://youtu.be/UKJlGR7HbP4)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
