# 🎓 Ep 10 · Decision trees, random forests & boosting

<p>
<a href="https://youtu.be/KYG7DYjVW0c"><img src="https://img.shields.io/badge/▶️_watch-Ep_10_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 10 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/KYG7DYjVW0c"><img src="https://i.ytimg.com/vi/KYG7DYjVW0c/maxresdefault.jpg" alt="Ep 10 thumbnail: Decision trees, random forests & boosting" width="560"/></a>

> **In one line:** a decision tree plays **twenty questions** with your data. Many trees together (forests, boosting) fix one tree's mistakes.

## 🌳 A bank deciding on loans

```mermaid
flowchart TD
    A{"Income above<br/>₹50,000?"} -->|yes| B{"Another loan<br/>already?"}
    A -->|no| C{"2+ years<br/>in the job?"}
    B -->|no| Y1["✅ Approve"]
    B -->|yes| N1["❌ Reject"]
    C -->|yes| Y2["✅ Approve"]
    C -->|no| N2["❌ Reject"]
    style A fill:#0B3440,stroke:#00E5FF,color:#fff
    style Y1 fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
    style Y2 fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

The **root** is at the top (the tree is upside down); answers end at a **leaf**. A new application walks from root to leaf, and you can **read the exact path**.

## 🧹 How the machine picks each question

It tries the possible questions and keeps the one that splits past loans into the **cleanest piles** (mostly paid back vs mostly not), then repeats on each pile. Classic methods: **CART** (Breiman, Friedman, Olshen & Stone, 1984) and **ID3** (Quinlan, 1986).

## ⚠️ The catch: one tree memorises

Left alone, a tree keeps asking odd questions (*"applied on a Tuesday?"*) until it memorises the training data: **overfitting** (Ep 11). It's also touchy: small data changes, a different tree.

## 🐂 The wisdom of the crowd

At a **1906** fair in Plymouth, **787** people guessed an ox's weight. The middle guess was **1,207 lb**; the real dressed weight was **1,198 lb** (Galton, *Vox Populi*, 1907).

| Method | Idea |
|:--|:--|
| 🌲🌲 **Random forest** (Breiman, 2001) | Many **different** trees **vote**. |
| ➡️ **Boosting** (AdaBoost, Freund & Schapire, 1995) | Trees **in a line**, each fixing the last one's mistakes. |

Boosting is still a champion on tables: **XGBoost** was used in **17 of 29** winning Kaggle solutions published in 2015, and a NeurIPS 2022 study on **45 datasets** found tree methods still beat deep learning on typical table data.

## 💬 Question for the comments

Think of a small daily decision (what to wear, whether to carry an umbrella). If you drew it as a tree, what would your first question be?

## 📚 Sources (facts as of November 2026)

- Breiman, Friedman, Olshen & Stone, CART (1984). R. Quinlan, ID3, *Machine Learning* (1986).
- F. Galton, *Vox Populi*, Nature (1907).
- L. Breiman, random forests (2001). Freund & Schapire, AdaBoost (1995; Gödel Prize 2003).
- Chen & Guestrin, XGBoost (2016). Grinsztajn et al., NeurIPS 2022.

<sub>Loan details, scores and percentages in the video are made-up examples.</sub>

---

⬅️ [Ep 09 · Clustering](../ep09-clustering-k-means/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 11 · Overfitting & underfitting](../ep11-overfitting-underfitting/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
