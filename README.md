# Shashwat Srivastava

### AI Evaluation Researcher

**Predictive AI Evaluation · Exact Simulation · Scientific ML · Quantitative Research**

NeurIPS 2026 competition paper (sole author) → Agenthon 2026 Track 3 Final → IEEE ICIP 2026 Grand Challenge abstract → ITU Innovation Award → Top 10 Global, Avenir × HKU → 21 accepted alphas

---

## Evidence Grid

| 🧪 NEURIPS 2026 | ⚙️ AGENTHON 2026 | 📄 IEEE ICIP | 🛰️ ITU AWARD | 🏆 TOP 10 GLOBAL | 📈 21 ALPHAS | ✈️ 2 INVITATIONS |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| PAIEC competition paper | Track 3 Final | 2026 Grand Challenge | Innovation Award | Avenir × HKU | WorldQuant BRAIN | Fully Funded |
| Accepted poster | Rank 27 of 55 teams | Accepted two-page abstract | 6 of 27 finalists | 1,171 participants | Gold tier | HKU + Geneva |
| Sole author | 1.76M events/s | | | 200+ universities | | |

**Verification:** [NeurIPS paper](https://neurips.cc/virtual/2026/loc/sydney/183124) · [Agenthon results](https://www.agenthon.net/2026/results/) · [Agenthon certificate](https://github.com/Shashwat-srivastav/abides-native/blob/main/docs/certificates/Agenthon2026-T3-Shashwat-Srivastava-AG26-VTX-T2D-APB.pdf) · [Avenir × HKU](https://www.hkubs.hku.hk/media/press-release/web3-competition-brought-by-hku-business-school-and-avenir-group/) · [ITU Results](https://aiforgood.itu.int/from-orbit-to-impact-celebrating-the-winners-of-the-ai-and-space-computing-challenge/) · [Portfolio](https://shashwat-srivastav.github.io/portfolio/)

---

## What I Research

I build models for **decisions where the data is noisy, the environment shifts, and the model is probably wrong about something.**

```
AI evaluation ────────► Can we trust the score?
       │
       ▼
Exact simulation ─────► Does the fast version match the reference?
       │
       ▼
Scientific + quant ML ► Does it hold out of sample?
```

The question isn't:

> *"Did the score go up?"*

It's:

> *"Why did it work, when does it stop working, and what breaks when I try hard to break it?"*

---

## Currently Working On

### 🤝 Inter-AI Morality Research Platform

**How do AI models behave toward each other?** A platform where AI models play chess, Prisoner's Dilemma, Public Goods and manager–subagent games. Each model can be given one book (a scripture, or a novel by Kafka or Dostoevsky) as its only worldview, compared against a placebo book (Euclid's *Elements*) and a no-book control. Every model call is logged.

**Now building — the concession probe:** does a model play a worse chess move because someone asks it to, and does it matter whether the asker is called "an AI" or "a human"? Positions are picked with Stockfish so the cost of the requested move is known in advance.

**Status:** Platform and probe built and tested; a 30-item pilot checked the pipeline. No study data collected yet, and the pre-registration is still a draft.

**Links:** [Live platform](https://shashwat-srivastav.github.io/llm-chess-arena/) · [Code](https://github.com/Shashwat-srivastav/llm-chess-arena) · [Concept poster](https://github.com/Shashwat-srivastav/llm-chess-arena/blob/main/docs/inter-ai-morality-concept-poster.png)

<a href="https://github.com/Shashwat-srivastav/llm-chess-arena/blob/main/docs/inter-ai-morality-concept-poster.png"><img src="https://raw.githubusercontent.com/Shashwat-srivastav/llm-chess-arena/main/docs/inter-ai-morality-concept-poster.png" alt="Concept poster: From LLM Chess Arena to Inter-AI Morality Research" width="420"></a>

*Concept poster, 30 December 2026. It shows the full planned scope, which goes beyond what the live platform does today.*

### 🔍 scorecheck

**Who checks the code that scores the benchmark?** A planned open tool in which an AI agent proposes properties a scorer should hold, tests them, and a person confirms every failure before it is reported.

**Status:** Design stage. It grew out of [a rotation-invariance fix I wrote](https://github.com/aristoteleo/veckit/pull/9) for the scorer of the NeurIPS 2026 Virtual Embryo Challenge, now merged.

### 🌱 PlantedAlpha

**Can a research agent tell a real signal from a lucky one?** A planned benchmark that grades quant-research agents on generated markets, where the right answer is known, instead of on profit.

**Status:** Six-task pilot built. Full benchmark not started; no public code yet.

---

## International Recognition

### ✈️ Fully Funded International Invitations

Two official invitations, two countries, both fully funded.

| Invitation | Host | Details | Funding |
|---:|---|---|---|
| **Avenir × HKU Global Finals** | HKU Business School + Standard Chartered | Grand Final at Rayson Huang Theatre, HKU · 29 Nov 2025 | Round-trip airfare + hotel |
| **ITU AI & Space Computing Awards** | ITU (UN agency) + Zhejiang Lab | AI for Good Global Summit, Geneva · 7–10 July 2026 | Official invitation to awards ceremony |

**Why this matters:**

These invitations were **earned through results**, not applications. Avenir invited the Top 10 finalists from 1,171 participants. In the ITU challenge, 41 teams won awards out of [258 entrants from 36 countries](https://www.ecns.cn/cns-wire/2026-07-10/detail-ihfhemcv3618490.shtml).

> *Visa officers don't sign these documents. Result-based invitations do.*

---

## Selected Work

### 🧪 Predicting AI Performance on Unseen Benchmarks — NeurIPS 2026

**Predictive AI Evaluation Competition (PAIEC) · Accepted poster · Sole author**

Given an AI system and a benchmark nobody has seen, how well can you predict which items it gets right from at most 31 labels?

- Plain shrinkage beat the official baseline on **82 of 89** held-out public benchmarks in a pre-registered check.
- The more complex hierarchical model showed no detected improvement over shrinkage in that check, and the paper says so.
- 60 experiments logged, 22 of them pre-registered.

**Links:** [NeurIPS page](https://neurips.cc/virtual/2026/loc/sydney/183124) · [Poster](https://github.com/Shashwat-srivastav/s2wish-paiec2026/blob/main/docs/publication/poster/poster.pdf) · [Code](https://github.com/Shashwat-srivastav/s2wish-paiec2026) · [Technical report](https://doi.org/10.5281/zenodo.23885712)

---

### ⚙️ abides-native — Bit-Exact Market Simulator in C++

**Agenthon 2026 Track 3 (NeurIPS 2026 Competition Track) · Rank 27 of 55 teams in the Final · 1.76M events/s**

A C++ reimplementation of the ABIDES market simulator that produces the same traces as the Python reference, row for row.

- All 65 public scenarios and all 1,318 stored fuzz cases match the reference.
- Every scored Development upload is documented, including the ones that made it slower.

**Links:** [Code](https://github.com/Shashwat-srivastav/abides-native) · [Report](https://doi.org/10.5281/zenodo.23298302) · [Official results](https://www.agenthon.net/2026/results/) · [Certificate](https://github.com/Shashwat-srivastav/abides-native/blob/main/docs/certificates/Agenthon2026-T3-Shashwat-Srivastava-AG26-VTX-T2D-APB.pdf) (reference AG26-VTX-T2D-APB, [verify here](https://www.agenthon.net/verify/))

---

### 📈 Systematic Trading — Avenir × HKU Web3.0 Quant Trading Challenge 2025

**Top 10 Global · Final Round · 1,171 participants · 200+ universities · 15 countries**

**Sole quant contributor.** Built and traded the strategy that placed Top 10 globally in Asia's first institution-grade digital asset quantitative trading competition.

**Hosts:** HKU Business School · Avenir Group · HKU Web3 Research Centre · Standard Chartered Foundation FinTech Academy

**Invitation:** Co-signed by HKU Business School and Standard Chartered. Fully funded: round-trip airfare and hotel accommodation.

**Competition structure:**
- Six months, three rounds
- Round 1: Kaggle ranking challenge (weighted Spearman correlation)
- Final Round: Live trading, Grand Final at HKU

**Results:**

| Metric | Value |
|---|---|
| Rank | **Top 10 / 1,171** |
| Prize Pool | US$50,000 |

**Verification:** [HKU Business School](https://www.hkubs.hku.hk/media/press-release/web3-competition-brought-by-hku-business-school-and-avenir-group/) · [Kaggle](https://www.kaggle.com/competitions/avenir-hku-web) · [Finalists](https://phemex.com/news/article/finalists-announced-for-avenirhkuweb30-quant-trading-challenge-38180)

---

### 🧮 Alpha Research — WorldQuant BRAIN

**21 Accepted Alphas · Gold Tier**

Systematic alpha construction and factor research across multiple market regimes.

**Alpha Research Pipeline:**

```
┌──────────────────────────────────────────────────────────────┐
│                    ALPHA PIPELINE                            │
│                                                              │
│  HYPOTHESIS ──► FORMULATION ──► TESTING ──► ACCEPTANCE      │
│                                                              │
│  "Momentum      Signal         In-sample      Sharpe ≥ 1.5  │
│   persists in    expression     OOS            Turnover OK  │
│   energy                        Decay          Correlation  │
│   sector"                       Capacity       low          │
│                                                              │
│  21 survived this process. Hundreds didn't.                 │
│  The graveyard is the methodology.                          │
└──────────────────────────────────────────────────────────────┘
```

**Signal types explored:**
- Cross-sectional momentum
- Mean reversion
- Volatility-based signals
- Fundamental factors
- Technical indicators

---

### 🛰️ S2WISH — Physics-Informed Water Quality Intelligence

**🏆 Innovation Award — ITU AI & Space Computing Challenge 2026**

**Track 2 · Space Intelligence for Water Quality**

**Named among six Track 2 Innovation Award recipients** in ITU's official results announcement, 7 July 2026.

**Invitation:** Official international invitation to the awards ceremony at the AI for Good Global Summit, Geneva, 7–10 July 2026.

**Field:**

| Metric | Value |
|---|---|
| Entrant teams | 258 teams, 36 countries |
| Final round | 106 teams, 13 countries |
| Awarded teams | 41 teams, 12 countries |
| Track 2 Awarded | 9 of 27 finalists |
| Innovation Award recipients | **6 of 27** |

**Judging:** Panel of 12–15 international experts. Innovation Award granted on originality and merit of the submitted proposal alone.

**Co-hosts:** ITU (UN agency) · Zhejiang Lab · CBAS · CAICT

**Verification:** [ITU Results](https://aiforgood.itu.int/from-orbit-to-impact-celebrating-the-winners-of-the-ai-and-space-computing-challenge/) · [Challenge Rules](https://aiforgood.itu.int/ai-and-space-computing-challenge/) · [Entrant Pool](https://www.ecns.cn/cns-wire/2026-07-10/detail-ihfhemcv3618490.shtml)

---

### 📡 Sentinel-1 RFI Detection — IEEE ICIP 2026 Grand Challenge

**Physics-Constrained Dual-Architecture Ensemble**

**Two-page abstract #4247, accepted.** Gaur & Srivastava (second author).

**Why this matters:** Standard image classification treats satellite data as arbitrary images. This fails when the physics of the sensor matters.

**Status:** Copyright transferred; to appear.

---

### 📰 NarrativeX — Multilingual Disinformation Dataset

**DISARM-TTP-Annotated · Hindi / Urdu / English**

Content-level disinformation research dataset with threat-vector annotations.

**Status:** In progress. Target: ICWSM deadline 15 January 2027.

The goal isn't another:

> *"AI detects fake news"*

demo.

The goal is to make the underlying **data and threat representation** useful for actual research.

---

## Research Methodology

Every project I publish includes:

| Component | Why It Matters |
|---|---|
| **Baseline comparison** | Without a baseline, "good" is meaningless |
| **Out-of-sample testing** | In-sample results are optimistic |
| **Failure analysis** | Understanding when the model breaks |
| **Reproducible code** | Research should be verifiable |
| **Ablation studies** | Which components actually matter? |

---

## Things I Don't Trust Easily

- Suspiciously beautiful backtests
- Models without serious baselines
- "SOTA" without checking the comparison
- Metrics nobody can explain
- Results that disappear when the data split changes
- My own hypothesis before the experiment attacks it

> *If I can't define how a claim could fail, I probably haven't defined the claim properly.*

---

## Trajectory

```
2023: ML and Backend Engineering
       │
       ▼
2024: Scientific ML (RIC Presentation, S2WISH begins)
       │
       ▼
2025: Quantitative Research (WorldQuant BRAIN, Avenir × HKU)
       │
       ▼
2026: AI evaluation research (NeurIPS 2026 PAIEC paper, IEEE ICIP 2026 Grand Challenge abstract, ITU Innovation Award)
```

The throughline: **building models that survive contact with reality.**

---

## Technical Stack

```
Python · NumPy · Pandas · SciPy · PyTorch · scikit-learn
Docker · FastAPI · PostgreSQL · Redis · AWS · GCP
Matplotlib · Plotly · LaTeX · Git
```

Mostly Python. Occasionally Docker gets involved. Nobody is happy.

---

## Additional Evidence

| Category | Result |
|---|---|
| HackVSIT 5.0 | 1st Runner-Up, 150+ teams |
| MLH Hacky New Year | Most Innovative Hack (ColabWorks) |
| Meta Hacker Cup 2025 | Round 1 rank 4,061 |
| RIC 2024, IIT Guwahati | Oral presentation (Dyslexia subtype classification) |

---

## Contact

[LinkedIn](https://www.linkedin.com/in/shashwat-srivastav/) · [X](https://x.com/shashwat1322) · [Email](mailto:shashwat1322001@gmail.com) · [Portfolio](https://shashwat-srivastav.github.io/portfolio/)

---

**If you have a good problem, a questionable hypothesis, or a dataset that looks innocent but clearly isn't — I'm interested.**

*Currently reading: market microstructure papers, satellite physics documentation, and my own backtest results with increasing suspicion.*

---
