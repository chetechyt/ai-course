# 🎓 Ep 11 · Overfitting & underfitting (bias & variance)

<p>
<a href="https://youtu.be/gayNbe9-T-o"><img src="https://img.shields.io/badge/▶️_watch-Ep_11_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 11 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/gayNbe9-T-o"><img src="https://i.ytimg.com/vi/gayNbe9-T-o/maxresdefault.jpg" alt="Ep 11 thumbnail: Overfitting & underfitting (bias & variance)" width="560"/></a>

> **In one line:** **underfitting** learns too little; **overfitting** memorises the noise. The hidden test shows where learning stops and memorising begins.

## 🎓 Two students (and a third)

| Student | How they prepare | Exam result |
|:--|:--|:--|
| One rule for everything | Learns too little | Weak everywhere: **underfitting** |
| Memorises word for word | 100% on practice papers | Falls apart on new questions: **overfitting** |
| Understands the ideas | Practises, then checks | Does well on new questions ✅ |

## 🚕 Three models on a taxi chart

- **Flat line:** ignores distance → underfitting.
- **Wiggly line through every dot:** zero error on seen trips, but it learned the noise → overfitting.
- **Smooth curve:** follows the real pattern → just right.

## 📉 The turning point

```mermaid
xychart-beta
    title "Training error vs hidden-test error (illustration)"
    x-axis "Model complexity" [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "Error" 0 --> 10
    line [9, 6.5, 4.5, 3.2, 2.3, 1.6, 1.0, 0.5]
    line [9.2, 7, 5.2, 4.2, 4.0, 4.6, 5.8, 7.5]
```

Training error keeps falling. The **hidden-test error** falls, then **rises**: that's where memorising begins.

## 🐘 "Fit an elephant"

In **1953**, Enrico Fermi told Freeman Dyson a line he credited to John von Neumann: *with four parameters I can fit an elephant, and with five I can make him wiggle his trunk.* Too many knobs can fit anything, including nonsense.

## 🤧 Google Flu Trends

It predicted flu from search terms. In **February 2013** its estimate was **more than double** the CDC's figure: it had fitted patterns in the past, not the cause.

## ⚖️ Bias and variance, in plain words

- **Bias** = stubborn (too simple, same mistake everywhere).
- **Variance** = jumpy (changes a lot with small changes in data).
- For classic models, reducing one tends to raise the other: the **trade-off**.

## 🔧 Common fixes

Underfitting → a richer model, better features. Overfitting → **more examples**, a **simpler model**, **stop training early**, or many models voting (a **random forest**, Ep 10).

## 💬 Question for the comments

Have you ever memorised something for an exam and got stuck when the question was asked differently?

## 📚 Sources (facts as of November 2026)

- F. Dyson, *A meeting with Enrico Fermi*, Nature (2004).
- Lazer, Kennedy, King & Vespignani, *The Parable of Google Flu*, Science (2014); Nature report, February 2013.

<sub>The error curves above, and student scores and charts in the video, are illustrations, not real data.</sub>

---

⬅️ [Ep 10 · Decision trees, random forests & boosting](../ep10-decision-trees-random-forests-boosting/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 12 · Precision, recall & F1](../ep12-precision-recall-f1/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
