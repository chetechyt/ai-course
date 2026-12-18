# 🎓 Ep 12 · Precision, recall & F1

<p>
<a href="https://youtu.be/3A3TuNNYFq4"><img src="https://img.shields.io/badge/▶️_watch-Ep_12_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 12 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/3A3TuNNYFq4"><img src="https://i.ytimg.com/vi/3A3TuNNYFq4/maxresdefault.jpg" alt="Ep 12 thumbnail: Precision, recall & F1" width="560"/></a>

> **In one line:** accuracy can lie. **Precision** asks *"when it raised the alarm, was it right?"* and **recall** asks *"of all the real cases, how many did it catch?"*

## 🏦 One bank, 1,000 payments, 20 frauds

The model raises **25 alarms**: **15** are real fraud, **10** are false alarms. It **misses 5** frauds, and correctly ignores **970** normal payments.

## 🟦 The confusion matrix

| | **Really fraud** | **Really normal** |
|:--|:--:|:--:|
| **Alarm** | ✅ 15 caught | ⚠️ 10 false alarms |
| **No alarm** | ❌ 5 missed | ✅ 970 ignored |

- **Precision** = 15 ÷ 25 = **60%** of alarms were real.
- **Recall** = 15 ÷ 20 = **75%** of frauds were caught.
- **Accuracy** = (15 + 970) ÷ 1,000 = **98.5%**, which hides the 5 misses.

## 🎣 The fishing net

- **Recall:** how many of the fish in the lake did your net catch?
- **Precision:** of what's in your net, how much is fish (not boots)?

## 🎚️ You usually can't push both up at once

Lower the alarm threshold → catch more fraud (recall ↑) but more false alarms (precision ↓). Raise it → the opposite.

```mermaid
flowchart LR
    T["🎚️ Threshold"] -->|lower| A["Recall ↑<br/>Precision ↓<br/>more false alarms"]
    T -->|higher| B["Precision ↑<br/>Recall ↓<br/>more misses"]
    style T fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## ⚖️ Which matters more?

| Job | Favour | Why |
|:--|:--|:--|
| Cancer screening | **Recall** | A miss is far worse than an extra check. |
| Spam filter | **Precision** | Losing a real email is worse than seeing some spam. |

## 🔢 F1: one number for both

**F1** combines precision and recall, and it **punishes a big gap** between them more than a plain average would. Here: F1 ≈ **67%**.

## 📜 History

Precision and recall grew out of the **Cranfield tests** of search systems led by **Cyril Cleverdon** from the late 1950s. The F measure comes from **Keith van Rijsbergen**'s book *Information Retrieval* (2nd ed., 1979).

## 💬 Question for the comments

Your kitchen smoke alarm: would you rather it gave false alarms, or missed a real fire? Why?

## 📚 Sources (facts as of November 2026)

- C. Cleverdon, Cranfield tests (College of Aeronautics, Cranfield, late 1950s onwards).
- C. J. van Rijsbergen, *Information Retrieval*, 2nd ed. (1979).

<sub>The bank example and fishing numbers are illustrations, not real data.</sub>

---

⬅️ [Ep 11 · Overfitting & underfitting](../ep11-overfitting-underfitting/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 13 · Data quality & bias](../ep13-data-quality-bias/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
