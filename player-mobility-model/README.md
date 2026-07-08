# 🎮 Player Cross-Game Mobility Model — Visual Detection Platform

> **Game Player Migration Flow Modeling: From Theory to Interactive Visualization**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Single File](https://img.shields.io/badge/deploy-single--file-brightgreen)](index.html)

A comprehensive, interactive dashboard that transforms academic research on player cross-game mobility into a real-time visual detection platform. Built with pure HTML/CSS/JavaScript + ECharts — zero dependencies, one file to deploy.

![](assets/screenshot.png)

---

## 📖 Table of Contents

- [Why This Matters](#-why-this-matters)
- [Theoretical Foundation](#-theoretical-foundation)
- [Dashboard Features](#-dashboard-features)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Key Findings](#-key-findings)
- [References](#-references)

---

## 💡 Why This Matters

In the $200B+ global gaming industry, **understanding how and why players move between games** is critical for:

| Stakeholder | Use Case |
|-------------|----------|
| **Game Publishers** | Cross-game user acquisition, portfolio synergy, churn intervention timing |
| **Data Scientists** | Feature engineering for churn models, survival analysis validation |
| **Product Managers** | Lifecycle stage detection, social feature ROI measurement |
| **Researchers** | Reproducible model comparison, behavioral spillover validation |

This platform bridges the gap between **academic theory** and **operational dashboard** — making abstract mathematical models tangible and interactive.

---

## 🧠 Theoretical Foundation

The dashboard integrates **5 research streams** from leading academic work:

### 1. PPM (Push-Pull-Mooring) Migration Model
*Hou, Chern & Chen (2011) — Computers in Human Behavior*

```
Push (dissatisfaction) → Pull (alternatives) → Mooring (social/asset lock-in)
```

- **Key insight**: Mooring force > Pull force > Push force
- **Practice**: Fixing bugs alone won't stop churn — social stickiness is the real retention lever

### 2. Behavioral Spillover Effects
*Li, Deng & Zhang (2025) — Decision Support Systems / Fudan University*

- **Engagement → Positive spillover**: High-engagement players easily migrate to similar games (operant conditioning)
- **Social connections → Negative spillover**: Strong social ties create "lock-in" that hinders migration
- Validated on **25,164 players** across two card RPGs with Heckman selection models

### 3. LSTM Bifurcating Model + Survival Ensemble
*Bonometti et al. (2019, Square Enix) & Bertens, Guitart & Periáñez*

- **Joint prediction**: One model simultaneously outputs churn probability (classification head) + survival time (regression head)
- **Survival Ensemble**: Weighted conditional inference trees outperform Cox regression (IBS: 0.025 vs 0.054)
- Validated across **6 commercial games** (Hitman, Just Cause, Life is Strange series)

### 4. Social Contagion & Graph Neural Networks
*Kumo.ai / Loria (University of Trento)*

- **Churn is contagious**: When a guild leader quits, members follow within days
- **GNN AUROC: 75.83** vs LightGBM: 62.44 (+13.39 points)
- **Semantic influencers** (close-knit co-players) > **Structural influencers** (popular players)

### 5. Temporal Mobility Networks
*Frontiers in Big Data (2019) — 1.85M players across CS:GO & TF2*

- **Strongest predictor**: Actual co-playing frequency, NOT friend-list relationships
- Random Forest for "hot player" detection: F1 = 0.79–0.80

---

## 🖥 Dashboard Features

### Panel 1: PPM Force Field
- **3 interactive sliders** controlling Push / Pull / Mooring forces
- **Radar chart** showing 6-dimensional player state
- **Real-time migration probability** with risk verdict
- Formula-driven: probability increases as mooring weakens

### Panel 2: Migration Probability Simulator
- Configure **game type** × **engagement level** × **social binding**
- View **spillover strength** and **social lock-in coefficient**
- 30-day cumulative migration probability trend curve
- One-click reset

### Panel 3: Cross-Game Sankey Flow Diagram
- 3 scenarios: same-company portfolio / cross-company competition / lifecycle stages
- Visualize player volume flowing between game titles
- Color-coded by game lifecycle phase

### Panel 4: LSTM + Survival Ensemble Engine ⭐
- **5 player profiles**: Hardcore / Weekend Warrior / Fading / Newbie / Whale
- **14-day behavioral sequence** visualization
- **LSTM Bifurcating Model**: Joint churn probability + survival time prediction
- **Survival Ensemble**: 5-tree weighted ensemble with confidence band
- **Cox regression baseline** for comparison
- **Feature contribution** bar chart (recent drop, social, activity, interval, diversity)
- Model comparison tabs with SMAPE / IBS / C-index metrics

### Panel 5: Social Contagion Network
- **30-node force-directed graph** (guild leader → core → regular members)
- **Trigger contagion**: Watch churn cascade from leader → core → peripheral nodes
- Real-time infection statistics

### Panel 6: Markov State Transition Heatmap
- **4 states**: Active → Fatigued → Marginal → Churned
- **Transition probability matrix** with color intensity
- Absorbing state modeling (churn as sink)

### Panel 7: Game Lifecycle Dashboard
- **12-month timeline** with inflow/outflow bars, net flow curve, active population
- Stage detection: Introduction → Growth → Maturity → Decline

---

## 🚀 Quick Start

### Option A: Direct Open (Zero Setup)
```bash
git clone https://github.com/<your-username>/player-mobility-model.git
cd player-mobility-model
open index.html   # or double-click the file
```

### Option B: Local Server
```bash
python -m http.server 8080
# Visit http://localhost:8080
```

### Option C: GitHub Pages
1. Push to `main` (or `gh-pages`) branch
2. Enable Pages in repo Settings → Pages
3. Done — single-file deployment, no build step

> **No `npm install`, no build tool, no framework.** Just one HTML file + ECharts CDN.

---

## 📁 Project Structure

```
player-mobility-model/
├── index.html                 # Main dashboard (single-file app)
├── report/
│   └── 研究报告.md             # Full research report (Chinese, ~8000 words)
├── assets/
│   └── screenshot.png         # Dashboard screenshot (add your own)
├── README.md                  # This file (English)
└── README_CN.md               # Chinese README
```

---

## 🔬 Key Findings at a Glance

| Dimension | Core Insight |
|-----------|-------------|
| **What drives migration?** | Social mooring is the strongest factor — stronger than pull (new game appeal) and much stronger than push (dissatisfaction) |
| **Who migrates easily?** | High-engagement, low-social players — they carry positive spillover to new games |
| **Who stays locked?** | Guild officers, frequent co-op players — social coordination costs prevent migration |
| **Best churn predictor?** | Actual co-playing frequency (not friend count) — graph models beat flat ML by 13+ AUROC points |
| **When to intervene?** | When inter-session delta trends upward and activity diversity drops — the "fading" state before terminal churn |
| **Production model?** | Survival Ensemble (IBS 0.025) > Cox Regression (IBS 0.054) — and it's parallelizable for millions of DAU |

---

## 📚 References

1. **Hou, A. C., Chern, C. C., & Chen, H. G. (2011).** "Migrating to a new virtual world: Exploring MMORPG switching through human migration theory." *Computers in Human Behavior*, 27(5), 1892-1903.
2. **Li, Deng & Zhang (2025).** "Alice in Land of Games: Investigating the Carryover Effect of Users' Engagement and Social Connections Across Games." *Decision Support Systems*.
3. **Bonometti et al. (2019).** "Bifurcating Model — Joint Survival Time & Churn Probability with LSTM." *IEEE COG*.
4. **Bertens, Guitart & Periáñez.** "Survival Ensembles for Player Churn Prediction." *Silicon Studio*.
5. **Tamassia et al.** "Predicting player churn in Destiny: A Hidden Markov models approach." *IEEE COG 2019*.
6. **Frontiers in Big Data (2019).** "Temporal Mobility Networks in Online Gaming."
7. **Vétel (2024).** "On the Move: Played Characters Circulations through Online Landscapes and Infrastructures."
8. **刘静 (2021).** 《中国移动游戏玩家为什么会转换？——基于PPM模型与投资模型的实证研究》

> See `report/研究报告.md` for the full 13-reference literature review with detailed methodology breakdowns.

---

## 🎯 Use as a Template

This dashboard is designed to be **adapted**, not just viewed:

- **Swap data**: Replace simulated player sequences with your real game telemetry
- **Add games**: Extend the Sankey diagram with your portfolio titles
- **Calibrate survival**: Fit the Weibull/Exponential parameters to your actual player data
- **Embed API**: Connect the LSTM simulator to a real model serving endpoint
- **Add filters**: Slice by region, platform, acquisition channel

---

## 📄 License

MIT — use freely for academic, commercial, and personal projects. Attribution appreciated.

---

*Built with research from 13 academic papers. Models are simulated for demonstration; replace with real trained models for production use.*
