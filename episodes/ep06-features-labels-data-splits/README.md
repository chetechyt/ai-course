# 🎓 Ep 06 · Features, labels & train/validation/test splits

<p>
<a href="https://youtu.be/VyuCKF_mrH8"><img src="https://img.shields.io/badge/▶️_watch-Ep_06_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 06 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-1_·_AI_Foundations-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/VyuCKF_mrH8"><img src="https://i.ytimg.com/vi/VyuCKF_mrH8/maxresdefault.jpg" alt="Ep 06 thumbnail: Features, labels & train/validation/test splits" width="560"/></a>

> **In one line:** a model learns from **examples** (rows), **features** (clues) and **labels** (answers), and is judged on a **test set it has never seen**.

## 🚕 What data looks like to a machine

| Distance (km) | Time of day | Rain? | **Fare (label)** |
|:--:|:--:|:--:|:--:|
| 5 | Morning | No | **₹140** |
| 12 | Evening | Yes | **₹310** |

- **Example:** one row (one trip).
- **Features:** the clues (distance, time, rain).
- **Label:** the answer we want to predict (the fare).

## ✅ What makes a good feature

It must be **known at prediction time**. A *"tip paid"* column is a **feature from the future**: you only know it after the trip, so a model that uses it looks brilliant in practice and fails for real.

## 🙈 The big rule: hide the test

Like a school exam: if students see the paper in advance, the marks mean nothing.

```mermaid
pie showData
    title A typical split
    "Training (learn from)" : 70
    "Validation (tune & choose)" : 15
    "Test (final, hidden)" : 15
```

| Set | Used for |
|:--|:--|
| **Training** | Learning the knobs. |
| **Validation** | Comparing models and settings along the way. |
| **Test** | One final, honest check at the very end. |

## 🛡️ Three rules to keep the test honest

1. **Shuffle** before you split.
2. **No twins:** the same item mustn't sit in both training and test.
3. **Don't peek** at the test until the end.

## 💧 Leakage: when the test sneaks in

In 2024, Scale AI wrote a fresh set of grade-school maths problems (**GSM1k**) like a popular test set. Some models scored noticeably lower on the fresh questions, a sign the original test had leaked into their training data.

## 💬 Question for the comments

You want to predict whether it will rain tomorrow. Name one feature you'd use, and say what the label is.

## 📚 Sources (facts as of November 2026)

- Scale AI, *A Careful Examination of Large Language Model Performance on Grade School Arithmetic* (GSM1k, 2024).

<sub>Taxi trips, fares and scores here and in the video are made-up examples.</sub>

---

⬅️ [Ep 05 · The 4 ways machines learn](../ep05-ways-machines-learn/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 07 · Linear regression](../ep07-linear-regression/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
