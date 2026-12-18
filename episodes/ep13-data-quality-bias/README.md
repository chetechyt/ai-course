# 🎓 Ep 13 · Data quality & bias

<p>
<a href="https://youtu.be/6SU45s8ga3Q"><img src="https://img.shields.io/badge/▶️_watch-Ep_13_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 13 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/6SU45s8ga3Q"><img src="https://i.ytimg.com/vi/6SU45s8ga3Q/maxresdefault.jpg" alt="Ep 13 thumbnail: Data quality & bias" width="560"/></a>

> **In one line:** a model is only as good as its data. **Garbage in, garbage out**, and **unfair data in, unfair AI out**.

## 🗑️ Garbage in, garbage out

**Charles Babbage** (1864) was asked whether his machine would give the right answer if fed wrong figures. The phrase *garbage in, garbage out* was in print by **1957**.

## 🧽 Messy data

| Problem | Example | Fix |
|:--|:--|:--|
| Same thing written differently | Bengaluru / Bangalore / BLR | Standardise |
| Mixed units | km and miles | Convert |
| Duplicates | The same trip twice | Remove |
| Typos | A 500-minute taxi ride | Check and correct |

## 🕳️ Missing values: three choices

**Drop** the row · **fill** it (e.g. with a typical value) · **flag** it (add a "was missing" column).

## 🧩 Good features

Turn raw data into useful clues, e.g. a timestamp → **rush hour?** and **weekday?**

## ⚖️ Clean and complete, but still unfair: three kinds of bias

```mermaid
flowchart LR
    B["⚖️ Bias in data"] --> M["👥 People missing<br/>from the data"]
    B --> P["📜 Past human decisions<br/>copied from the labels"]
    B --> W["🎯 The wrong target<br/>being predicted"]
    style B fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

| Case | What happened | Kind of bias |
|:--|:--|:--|
| **Gender Shades** (Buolamwini & Gebru, 2018) | Face-analysis systems made far more errors on darker-skinned women (up to 34.7%) than on lighter-skinned men (0.8%); popular face datasets were 79.6% and 86.2% lighter-skinned | People missing |
| **Amazon's hiring tool** (Reuters, Oct 2018) | Trained on past hiring, it learned to mark down CVs from women | Past decisions copied |
| **Health-care algorithm** (Obermeyer et al., Science, 2019) | It used past **cost** as a stand-in for **need**; fixing it would raise the share of Black patients flagged for extra care from 17.7% to 46.5% | Wrong target |

## 🔧 What you can do

Check who is in the data, question where the labels came from, make sure you predict what you really care about, and measure **precision and recall for each group** (Ep 12), not just overall.

## 💬 Question for the comments

Think of an app you use every day. Who might be missing from its data, and what might it get wrong for them?

## 📚 Sources (facts as of November 2026)

- C. Babbage, *Passages from the Life of a Philosopher* (1864).
- J. Buolamwini & T. Gebru, *Gender Shades*, FAT* (2018).
- Reuters, Amazon's experimental hiring tool (October 2018).
- Obermeyer, Powers, Vogeli & Mullainathan, Science (2019).

<sub>The taxi table, rider data and loan form in the video are illustrations, not real data.</sub>

---

⬅️ [Ep 12 · Precision, recall & F1](../ep12-precision-recall-f1/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 14 · The artificial neuron](../ep14-artificial-neuron/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
