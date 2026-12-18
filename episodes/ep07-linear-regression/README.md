# 🎓 Ep 07 · Linear regression

<p>
<a href="https://youtu.be/X3cJ1kGKUeI"><img src="https://img.shields.io/badge/▶️_watch-Ep_07_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 07 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-2_·_Core_Machine_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/X3cJ1kGKUeI"><img src="https://i.ytimg.com/vi/X3cJ1kGKUeI/maxresdefault.jpg" alt="Ep 07 thumbnail: Linear regression" width="560"/></a>

> **In one line:** to predict a number, draw the **one straight line** that misses the dots the least. That line *is* the model.

## 📍 Every past trip becomes a dot

Plot past taxi trips: distance on one axis, fare on the other. The dots form a rough upward stripe.

## 📏 One line, two knobs

| Knob | Meaning | Example |
|:--|:--|:--|
| **Where it starts** (intercept) | Base charge | ₹40 |
| **How steep it is** (slope) | Price per km | ₹20 per km |

So a **10 km** trip → ₹40 + 10 × ₹20 = **₹240**.

## 🎯 What "best" means: least squares

1. **Error** = the gap between each dot and the line.
2. Gaps above and below would cancel out, so **square them** (and big misses count extra).
3. The best line has the **smallest total of squared errors**: **least squares**.

The method was published by **Adrien-Marie Legendre in 1805**, in his work on the orbits of comets. The machine finds the line the usual way: **guess, check, nudge, repeat**.

```mermaid
flowchart LR
    D["📍 Dots<br/>(past trips)"] --> L["📏 Try a line"] --> E["📐 Measure squared errors"] --> N["🔧 Nudge start & slope"] --> L
    N -.->|"smallest total error"| B["✅ Best line = the model"]
    style B fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 🏷️ Why is it called "regression"?

From **Francis Galton's 1886** paper *Regression towards Mediocrity in Hereditary Stature*: children of very tall parents tended to be less extreme. The name stuck to the method.

## ➕ More features, more knobs

Add time of day, traffic, rain… each feature gets its own knob (**weight**). Still linear regression.

## 〰️ Curves and overfitting

A line that bends to hit every dot fits the past perfectly and new trips badly: **overfitting** (Ep 11).

## ✅ Is the model any good?

Judge it by its **average miss on the hidden test set** (Ep 06), e.g. "off by ₹18 on average".

## 💬 Question for the comments

Pick one number you'd love to predict (a cricket score, your electricity bill). Which features would you use?

## 📚 Sources (facts as of November 2026)

- A.-M. Legendre, method of least squares (1805, work on cometary orbits).
- F. Galton, *Regression towards Mediocrity in Hereditary Stature* (1886).

<sub>Taxi trips, fares, car prices and test results in the video are made-up examples.</sub>

---

⬅️ [Ep 06 · Features, labels & train/validation/test splits](../ep06-features-labels-data-splits/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 08 · Classification](https://youtu.be/Jo17-NhFvj4)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
