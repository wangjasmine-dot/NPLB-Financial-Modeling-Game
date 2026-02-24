# NPLB Financial Modeling Game

An interactive, browser-based pharmaceutical portfolio investment simulation. Players act as biotech fund managers, allocating capital across drug development programs and navigating the clinical trial pipeline through Phase 1, Phase 2, Phase 3, and FDA approval.

---

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [How to Play](#how-to-play)
4. [Game Mechanics](#game-mechanics)
5. [Drug Dataset](#drug-dataset)
6. [End-of-Game Summary](#end-of-game-summary)
7. [No-Fairness Mode](#no-fairness-mode)

---

## Overview

The **NPLB Terminal** (`nplb_terminal_V7_no_fairness.html`) is a single-file HTML application that simulates drug portfolio management. Each session, 10 drug assets are randomly drawn from a pool of 100 assets spanning a range of diseases and therapeutic modalities. You invest your fund's capital through clinical trial phases and attempt to achieve FDA approvals.

Key performance metrics tracked at the end of the game:
- **Capital Remaining** – unspent fund capital (USD Millions)
- **Approved Programs** – number of drugs that received FDA approval
- **Total Approved NPV** – combined net present value of all approved drugs (USD Millions)
- **ROI Multiple** – total approved NPV divided by starting capital
- **Estimated Lives Impacted (US, GCEA)** – cumulative US patient lives impacted by approved drugs

---

## Getting Started

No installation or build step is required. The game is a fully self-contained HTML file.

1. Download or clone this repository.
2. Open `nplb_terminal_V7_no_fairness.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. No server, internet connection, or dependencies are needed.

---

## How to Play

### Step 1 – Configure Your Fund
- Enter a **Fund Name** (e.g., `Verdant Rx`). The first three letters are used as your fund prefix when labeling assets.
- Set your **Starting Capital** in USD Millions (default: $500M).

### Step 2 – Display Available Drugs
- Click **"Display Drugs Available to Investor"** to randomly deal 10 drug assets from the dataset.
- The **Portfolio** table displays each asset's indication, modality, phase costs, success probabilities, FDA approval probability, and NPV range.

### Step 3 – Allocate Investments
- Check the boxes next to the assets you want to fund in the current round.
- Click **"Allocate Investments"** to spend capital and resolve the phase outcomes.
  - Each checked asset advances through its current phase (Phase 1 → 2 → 3 → FDA Pending).
  - Success or failure is determined probabilistically based on each phase's success rate.
  - Failed assets are removed from active consideration.
- Repeat this step across multiple investment rounds until all remaining active assets are ready for FDA submission, or you run out of fundable assets.

### Step 4 – Finalize FDA Submissions
- Once assets have cleared Phase 3 and are marked **"Pending FDA"**, click **"Finalize: FDA Submissions"**.
- Each pending asset is evaluated against its FDA approval probability.
- Approved drugs display their final NPV; rejected drugs are marked accordingly.

### Step 5 – Review Your Results
- When the game ends (no more active assets, or all FDA outcomes are resolved), the **End of Game Summary** and a **Summary Chart** are displayed automatically.
- Use the **Reset** button or the modal that appears if you run out of capital to start a new session.

---

## Game Mechanics

### Phases and Costs
Each drug asset progresses through up to four stages:

| Stage | Cost Field | Success Probability |
|-------|-----------|---------------------|
| Phase 1 | P1 Cost / p | Phase 1 success % |
| Phase 2 | P2 Cost / p | Phase 2 success % |
| Phase 3 | P3 Cost / p | Phase 3 success % |
| FDA Review | (no additional cost) | FDA approval % |

- Costs are in USD Millions and are deducted from your capital when you allocate investments for that phase.
- Probabilities are monotone: Phase 2 success ≤ Phase 1 success, Phase 3 ≤ Phase 2, FDA ≤ Phase 3.

### NPV Tightening
After each successful phase, the NPV range (Low–High) narrows slightly, reflecting reduced uncertainty as clinical data accumulates. Upon FDA approval, a single final NPV value is drawn from the remaining range.

### Out of Capital
If the cost of funding the selected assets exceeds your remaining capital, the game ends immediately with an **Out of Capital** modal. Click **Reset** to start over.

### Asset Statuses
| Status | Meaning |
|--------|---------|
| Active | Eligible for investment in the current phase |
| Pending FDA | Phase 3 complete; awaiting FDA submission |
| Approved | FDA approved; contributes NPV and lives to final score |
| Rejected | Failed FDA review |
| Drug Failed Phase N | Failed clinical trial; removed from portfolio |

---

## Drug Dataset

The embedded dataset contains **100 drug assets** covering a broad range of indications and therapeutic modalities.

### Indications (Disease Areas)
Alzheimer's Disease, ALS, Asthma, Breast Cancer, Crohn's Disease, Cystic Fibrosis, Duchenne Muscular Dystrophy, Hemophilia A, Hemophilia B, HIV, Huntington's Disease, Lung Cancer, Multiple Sclerosis, Obesity, Parkinson's Disease, Rheumatoid Arthritis, Sickle Cell Disease, Spinal Muscular Atrophy, Type 2 Diabetes, Ulcerative Colitis

### Therapeutic Modalities
| Modality | Typical Phase 1 Success | Typical FDA Approval |
|----------|------------------------|----------------------|
| Small Molecule | 65% | 85% |
| Monoclonal Antibody | 70% | 90% |
| RNA Therapy | 60% | 80% |
| Gene Therapy | 55% | 75% |
| Cell Therapy | 50% | 75% |

### Dataset Columns
| Column | Description |
|--------|------------|
| Drug ID | Unique asset identifier |
| Indication | Target disease |
| Target Pop (US / World) | Estimated patient population |
| Modality | Drug type / mechanism |
| Phase 1–3 Cost | Trial cost per phase (USD Millions) |
| Phase 1–3 Success | Probability of passing each phase |
| FDA Approval | Probability of FDA approval after Phase 3 |
| NPV Low / High | Net present value range upon approval (USD Millions) |
| GCEA Lives (US) | Estimated US patient lives impacted if approved |

---

## End-of-Game Summary

The summary screen displays:
- **Final Capital Remaining** – leftover fund cash after all investments
- **Approved Programs** – count of FDA-approved drugs
- **Total Approved NPV** – sum of final NPV values for all approved drugs
- **ROI Multiple** – Total Approved NPV ÷ Starting Capital
- **Estimated Lives Impacted (US, GCEA)** – total patient lives impacted by approved drugs

A **bar chart** visualizes Capital Spent, Capital Remaining, and Approved NPV side-by-side.

---

## No-Fairness Mode

This version (`V7_no_fairness`) **disables the fairness / fast-track override**. In earlier versions, if all drugs failed, the game would automatically promote the highest-probability asset to "Approved" to guarantee at least one successful outcome. In this version, that override is turned off — it is genuinely possible to end the game with zero approved drugs and a negative ROI.