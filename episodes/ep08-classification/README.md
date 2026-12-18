# 🎓 Ep 08 · Classification

<p>
<a href="https://youtu.be/Jo17-NhFvj4"><img src="https://img.shields.io/badge/▶️_watch-Ep_08_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 08 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/Jo17-NhFvj4"><img src="https://i.ytimg.com/vi/Jo17-NhFvj4/maxresdefault.jpg" alt="Ep 08 thumbnail: Classification" width="560"/></a>

> **In one line:** classification predicts a **choice** (spam or not spam) instead of a number, and says **how sure** it is.

## 🏷️ Classes

- **Binary:** two choices (spam / not spam).
- **Multi-class:** more than two (cat / dog / bird).

## 📧 Emails on a chart

Give each old email two clues: **how many money words** and **how many links**. Spam sits in one corner, real email in another. The line that splits them is the **decision boundary**.

## 📈 How sure? The S-curve

The model turns its clues into a **score**, then squashes the score through an **S-shaped (logistic) curve** into a chance between 0% and 100%: *98% spam* is very sure, *55%* is a coin toss.

```mermaid
flowchart LR
    C["📧 Clues<br/>money words, links"] --> S["➕ Score"] --> SC["〰️ S-curve"] --> P["📊 Chance of spam<br/>e.g. 98%"] --> T{"Above the<br/>threshold?"}
    T -->|yes| SP["🚫 Spam"]
    T -->|no| OK["✅ Inbox"]
    style SC fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 🤔 Why "logistic regression"?

It's a classifier with a confusing name: it uses the **logistic** curve on a regression-style score. Joseph Berkson coined "logit" in **1944**; David Cox's **1958** paper helped popularise it. Training punishes **confident mistakes** the most.

## 🎚️ The threshold trades one mistake for another

| Threshold | Effect |
|:--|:--|
| **90%** (strict) | Fewer real emails blocked, more spam slips through |
| **20%** (eager) | Catches more spam, but blocks more real emails |

## ⚠️ Accuracy can lie

Gmail blocks spam with over **99.9%** accuracy (Google, 2017), which is great. But in card fraud, only about **0.17%** of payments are fraud (ULB dataset: 492 of 284,807). A lazy model that says *"never fraud"* is about **99.8% accurate and catches nothing.** That's why we need better scores (Ep 12).

## 🧠 Key terms

| Term | In plain words |
|:--|:--|
| **Decision boundary** | The line that splits the classes. |
| **Logistic curve** | Squashes a score into a 0–100% chance. |
| **Threshold** | The chance above which we say "yes". |
| **False alarm / miss** | Saying yes wrongly / saying no wrongly. |

## 💬 Question for the comments

Think of one yes-or-no decision you'd love a machine to make. Which clues would it need, and which mistake would be worse: a false alarm or a miss?

## 📚 Sources (facts as of November 2026)

- Google (2017): Gmail's machine learning blocks spam and phishing with over 99.9% accuracy.
- ULB credit card fraud dataset: 492 frauds in 284,807 payments (≈0.17%).
- J. Berkson, "logit" (1944); D. Cox (1958).

<sub>Emails, charts, scores and percentages in the video are made-up examples.</sub>

---

⬅️ [Ep 07 · Linear regression](../ep07-linear-regression/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 09 · Clustering](../ep09-clustering-k-means/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
