# 🎓 Ep 05 · The 4 ways machines learn

<p>
<a href="https://youtu.be/-yCqeZ-3m1w"><img src="https://img.shields.io/badge/▶️_watch-Ep_05_on_YouTube-FF7A1A?style=for-the-badge&labelColor=0B3440" alt="Watch Ep 05 on YouTube"/></a>
<img src="https://img.shields.io/badge/phase-1_·_AI_Foundations-00C2D6?style=for-the-badge&labelColor=0B3440" alt="Phase"/>
<img src="https://img.shields.io/badge/maths-none-2BC4D6?style=for-the-badge&labelColor=0B3440" alt="No maths"/>
</p>

<a href="https://youtu.be/-yCqeZ-3m1w"><img src="https://i.ytimg.com/vi/-yCqeZ-3m1w/maxresdefault.jpg" alt="Ep 05 thumbnail: The 4 ways machines learn" width="560"/></a>

> **In one line:** it all depends on **where the answer comes from**: a person, nobody, the data itself, or a reward.

## 🗺️ The four ways

| Way | Where the answer comes from | Example |
|:--|:--|:--|
| 🏷️ **Supervised** | People give the right answers (labels) | Taxi fares, a spam filter trained on marked emails |
| 🧺 **Unsupervised** | No answers: find the groups | A shopping app grouping similar customers |
| 🙈 **Self-supervised** | The data makes its own answers | Hide the next word, guess it: how ChatGPT pre-trains |
| 🐕 **Reinforcement** | Trial and error, with rewards | Training a dog; AlphaGo Zero learning Go by playing itself |

```mermaid
flowchart TD
    Q{"Where does the<br/>answer come from?"} -->|"A person labels it"| S["🏷️ Supervised"]
    Q -->|"Nobody: find groups"| U["🧺 Unsupervised"]
    Q -->|"Hidden in the data itself"| SS["🙈 Self-supervised"]
    Q -->|"A reward after trying"| RL["🐕 Reinforcement"]
    style Q fill:#0B3440,stroke:#00E5FF,color:#fff
    style SS fill:#FF7A1A,stroke:#FF7A1A,color:#1E0C00
```

## ♟️ Reinforcement learning in action

**AlphaGo Zero** (DeepMind, 2017) started with only the rules of Go and learned by playing against itself, with a reward for winning. It beat the earlier AlphaGo version **100–0**.

## 🧪 Mixing them: how ChatGPT is trained

1. **Self-supervised:** read huge amounts of text, guessing the next word (Ep 26).
2. **Supervised:** learn from example conversations (Ep 29).
3. **Reinforcement:** learn from people's preferences, **RLHF** (Ep 29).

## 🔁 Recap

Supervised = with answers · unsupervised = find groups · self-supervised = the data makes the answers · reinforcement = trial and error with rewards.

## 💬 Question for the comments

Your phone groups your photos by face without you ever telling it who anyone is. Which kind of learning is that?

## 📚 Sources (facts as of November 2026)

- DeepMind, *AlphaGo Zero: Starting from scratch* (2017).
- IBM, *What is self-supervised learning?*
- OpenAI, *Aligning language models to follow instructions* (2022).

<sub>Taxi fares and payments in the video are made-up examples.</sub>

---

⬅️ [Ep 04 · How machines learn from data](../ep04-how-machines-learn/) &nbsp;·&nbsp; 🗺️ [Course roadmap](../../README.md) &nbsp;·&nbsp; ➡️ [Ep 06 · Features, labels & train/validation/test splits](../ep06-features-labels-data-splits/)

<sub>© 2026 Chetech · CC BY-NC 4.0</sub>
