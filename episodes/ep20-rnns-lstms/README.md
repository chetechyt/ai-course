# 🎓 Ep 20 · RNNs & LSTMs

<p>
<a href="https://youtu.be/sQQqpoP4Td8"><img src="https://img.shields.io/badge/▶️_watch-Ep_20_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 20 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-3_·_Deep_Learning-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/sQQqpoP4Td8"><img src="https://i.ytimg.com/vi/sQQqpoP4Td8/maxresdefault.jpg" alt="Ep 20 thumbnail: RNNs & LSTMs" width="560"/></a>

> **In one line:** an RNN reads **one word at a time** and carries a **running memory** forward. The LSTM added a **memory belt with gates** so it forgets less.

## 🇫🇷 Why memory matters

*"I grew up in France, so I speak fluent…"* To guess **French**, you need the start of the sentence. Word order matters too: *"Dog bites man"* ≠ *"Man bites dog"*.

## 🏏 The RNN: a running score

Like keeping the score in a cricket match: each ball **updates** the score you carry forward.

```mermaid
flowchart LR
    W1["The"] --> M1["🧠 memory"]
    M1 --> M2["🧠 memory"]
    W2["food"] --> M2
    M2 --> M3["🧠 memory"]
    W3["was"] --> M3
    M3 --> M4["🧠 memory"]
    W4["not"] --> M4
    M4 --> M5["🧠 memory → ☹️"]
    W5["good"] --> M5
    style M5 fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

Each step: **new word + old memory → updated memory**, using the **same network** every time. That's how it can tell *"not good"* from *"good"* (and *"not bad"* from *"bad"*).

## 🌫️ Why plain RNNs forget

Training runs backprop **through time**. The blame signal gets multiplied at every step, and if each step shrinks it by half, after 10 words it's about **1/1,000**: the **vanishing gradient**. Early words stop being learned from.

## 🧷 The LSTM: a memory belt with three gates

| Gate | Job |
|:--|:--|
| **Forget gate** | What to drop from memory |
| **Input gate** | What new information to store |
| **Output gate** | What to use right now |

So in *"The keys to the cabinet … **are**"*, it can remember that **keys** (plural) is the subject. In **2016**, Google Translate's LSTM system cut errors by about **60%**.

## ⚠️ Common mix-up

RNNs didn't lose mainly because they forgot. They lost because they read **one word at a time**, which doesn't suit chips that do thousands of things **in parallel**. Transformers read everything at once (Ep 23–24).

## 📜 History

Jordan (1986) · Elman (1990) · Hochreiter's thesis on vanishing gradients (1991) · **LSTM**, Hochreiter & Schmidhuber (1997) · forget gate (2000) · Transformer (2017).

## 💬 Question for the comments

Can you think of a sentence where the last word only makes sense if you remember the first one?

## 📚 Sources (facts as of December 2026)

- Jordan (1986). Elman, *Finding Structure in Time* (1990). Hochreiter, diploma thesis, TU Munich (1991).
- Hochreiter & Schmidhuber, *Long Short-Term Memory* (1997). Gers, Schmidhuber & Cummins, *Learning to Forget* (2000).
- Wu et al., *Google's Neural Machine Translation System* (2016). Vaswani et al. (2017).

<sub>The "half × half" numbers and the cricket score are simplified examples.</sub>

---

⬅️ [Ep 19 · CNNs: how AI sees](../ep19-cnns-how-ai-sees/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 21 · Tokens](../ep21-tokens/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
