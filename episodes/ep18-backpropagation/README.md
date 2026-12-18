# 🎓 Ep 18 · Backpropagation

<p>
<a href="https://youtu.be/IIdPIVMlR80"><img src="https://img.shields.io/badge/▶️_watch-Ep_18_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 18 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/IIdPIVMlR80"><img src="https://i.ytimg.com/vi/IIdPIVMlR80/maxresdefault.jpg" alt="Ep 18 thumbnail: Backpropagation" width="560"/></a>

> **In one line:** backpropagation passes **blame backwards** through the network, so every weight learns how much it caused the mistake, all in one backward pass.

## 🐢 The slow way

Gradient descent needs a slope for **every** weight. Nudging each of GPT-3's **175 billion** weights one at a time to see what happens would take forever.

## 🍛 The too-salty biryani

The diner complains it's too salty. Blame flows **back** through the kitchen: the gravy → the masala → **who added the salt**.

## ⚙️ Three gears: the chain rule

If gear A turns gear B **3×** as fast, and B turns C **2×** as fast, then A turns C **3 × 2 = 6×** as fast. Multiply the effects along the chain: that's the **chain rule**.

## 🔢 A tiny network by hand

Input **3** × weight **2** = output **6**, but the target was **4**. It's **2 too high**. The slope for the weight = 2 × 3 = **6** (with half the squared error as the loss), so nudge the weight **down**. If the input were **0**, that weight would get **no blame**.

## 🔁 Forward and backward

```mermaid
flowchart LR
    I["📥 Input"] -->|forward pass| H["🧠 Hidden layer"] -->|forward pass| O["📤 Output"] --> L["📏 Loss"]
    L -. "backward pass: blame" .-> O
    O -. "blame, shared by<br/>connection strength" .-> H
    H -. blame .-> I
    style L fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

Hidden neurons get blame in proportion to **how strongly they're connected**. The backward pass costs only about as much as **two forward passes**.

## ⚠️ Common mix-up

**Backpropagation is the calculator** (it works out the slopes). **Gradient descent is the walker** (it takes the steps, Ep 17).

## 📜 History

| Year | Who |
|:--|:--|
| 1970 | Seppo Linnainmaa's MSc thesis: reverse-mode automatic differentiation (not about networks) |
| 1974 | Paul Werbos's PhD thesis |
| 1986 | Rumelhart, Hinton & Williams in *Nature* make it famous |
| 2024 | Geoffrey Hinton shares the Nobel Prize in Physics with John Hopfield |

## 💬 Question for the comments

Think of a time something went wrong in a team. How did you work out who should change what?

## 📚 Sources (facts as of November 2026)

- S. Linnainmaa, MSc thesis, University of Helsinki (1970). P. Werbos, PhD thesis, Harvard (1974).
- Rumelhart, Hinton & Williams, Nature (1986). Nobel Prize in Physics 2024.
- Brown et al. (2020), GPT-3's 175 billion parameters.

<sub>The kitchen, gears and tiny-network numbers are made-up examples.</sub>

---

⬅️ [Ep 17 · Gradient descent](../ep17-gradient-descent/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 19 · CNNs: how AI sees](../ep19-cnns-how-ai-sees/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
