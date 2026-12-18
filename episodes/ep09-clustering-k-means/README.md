# 🎓 Ep 09 · Clustering & k-means

<p>
<a href="https://youtu.be/9DJwfct2tcY"><img src="https://img.shields.io/badge/▶️_watch-Ep_09_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 09 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/9DJwfct2tcY"><img src="https://i.ytimg.com/vi/9DJwfct2tcY/maxresdefault.jpg" alt="Ep 09 thumbnail: Clustering & k-means" width="560"/></a>

> **In one line:** with **no labels at all**, clustering finds groups by itself. **People** then decide what the groups mean.

## 🗺️ 1854: a map that found a cluster

In London's Soho, **John Snow** mapped cholera deaths. They clustered around one water pump on **Broad Street**. He had the pump's handle removed. Finding the group revealed the cause.

## 🛍️ Customers on a chart

Put a shop's customers on a chart: **visits** vs **spending**. No colours, no names, just dots. Clustering finds the natural groups.

## 🔁 k-means, step by step

```mermaid
flowchart LR
    K["1️⃣ Pick k<br/>e.g. 3 groups"] --> M["2️⃣ Drop k markers"] --> J["3️⃣ Each dot joins<br/>its closest marker"] --> MV["4️⃣ Move each marker<br/>to the middle (mean)"] --> Q{"Did anything<br/>move?"}
    Q -->|yes| J
    Q -->|no| D["✅ Done: k groups"]
    style MV fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

Stuart Lloyd devised the method at **Bell Labs in 1957** (for signal work; published 1982). James MacQueen named it **"k-means" in 1967**.

## 🏷️ The machine finds groups, people name them

E.g. *loyal regulars*, *occasional big spenders*, *bargain hunters*, then send each a thank-you, a reminder or a discount.

## 📐 How many groups? The elbow

More groups always look tighter (one per customer = perfect but useless). Plot tightness against k and pick the **elbow**, where adding groups stops helping much, and what's useful for the business.

## ⚠️ Two warnings

1. **The start matters:** run it several times and keep the best.
2. **It always finds groups**, even in data that has none.

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Clustering** | Finding groups without labels (unsupervised, Ep 05). |
| **k** | How many groups you ask for. |
| **Mean / centre** | The middle of a group. |
| **Elbow** | The k after which more groups barely help. |

## 💬 Question for the comments

If you could group anything in your life (photos, expenses, music), what would it be, and how many groups would you pick?

## 📚 Sources (facts as of November 2026)

- John Snow, cholera map, Broad Street pump, Soho, London (1854).
- S. Lloyd, Bell Labs (1957; published 1982). J. MacQueen, "k-means" (1967).

<sub>Customers, charts and groups in the video are made-up examples.</sub>

---

⬅️ [Ep 08 · Classification](../ep08-classification/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 10 · Decision trees, random forests & boosting](../ep10-decision-trees-random-forests-boosting/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
