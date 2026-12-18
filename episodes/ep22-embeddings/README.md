# 🎓 Ep 22 · Embeddings

<p>
<a href="https://youtu.be/4cn6PxIGbeA"><img src="https://img.shields.io/badge/▶️_watch-Ep_22_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 22 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-4_·_Language_%26_Transformers-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/4cn6PxIGbeA"><img src="https://i.ytimg.com/vi/4cn6PxIGbeA/maxresdefault.jpg" alt="Ep 22 thumbnail: Embeddings" width="560"/></a>

> **In one line:** an embedding gives each token **coordinates on a map of meaning**: similar meanings sit close together.

## 🗺️ A tiny map of food

| Food | Sweet | Hot | Drink |
|:--|:--:|:--:|:--:|
| Chai | 0.6 | 0.9 | 1.0 |
| Coffee | 0.4 | 0.9 | 1.0 |
| Ice cream | 1.0 | 0.0 | 0.0 |
| Lassi | ? | ? | ? |

Chai and coffee land close together; ice cream lands far away. (Guess lassi's scores!)

## 🧭 Thousands of directions

Real models use far more directions: GPT-3 used **12,288** numbers per token. The directions are **learned**, nobody writes them by hand, and they usually have no simple names.

## 🎓 How they're learned

*"You shall know a word by the company it keeps"* (J. R. Firth, 1957). During training (Ep 26), the numbers get nudged so words used in similar places end up close. Key steps: Bengio et al. (**2003**), **word2vec** (**2013**).

```mermaid
flowchart LR
    T["🔢 Token number<br/>(a locker number)"] --> E["🗺️ Embedding<br/>a list of coordinates"] --> M["📍 Close = similar meaning"]
    style E fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## 📐 Measuring "close"

**Cosine similarity:** do two arrows point the **same way**?

## 👑 king − man + woman ≈ queen

A famous trick (Mikolov et al., 2013), but **less perfect than it looks**: the method often has to exclude the input words, and many analogies fail (Linzen 2016; Nissim et al. 2020).

## ⚖️ Embeddings pick up our biases

Trained on human text, they can learn stereotypes, e.g. *man : computer programmer :: woman : homemaker* (Bolukbasi et al., 2016).

## 🔍 Where you meet them

Search, recommendations and shopping (*"show me things like this"*).

## 🔜 The "bank" problem

*River* bank or *money* bank? One fixed position can't hold both meanings. Fixing that is **attention** (Ep 23).

## 💬 Question for the comments

Pick your favourite dish. Which three foods would sit closest to it on a map of meaning?

## 📚 Sources (facts as of December 2026)

- J. R. Firth (1957). Bengio, Ducharme, Vincent & Jauvin (2003).
- Mikolov et al., word2vec (2013); Mikolov, Yih & Zweig (2013).
- Brown et al., GPT-3 (2020): 12,288. Linzen (2016); Nissim, van Noord & van der Goot (2020).
- Bolukbasi et al. (2016).

<sub>The food map and its scores are made up for illustration.</sub>

---

⬅️ [Ep 21 · Tokens](../ep21-tokens/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 23 · Attention](../ep23-attention/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
