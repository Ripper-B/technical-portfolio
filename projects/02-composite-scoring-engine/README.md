# Composite Scoring Engine

**Domain:** Signal Intelligence / Quantitative Scoring
**Stack:** Python · 9-component scoring · direction-aware multipliers · kill gates
**Status:** ✅ Live

---

## Problem

Early signal generation produced 1,460+ signals per session at 43% win rate — effectively noise. The system needed a principled, testable way to distinguish institutional conviction from random order flow activity, and to gate trade signals to only the highest-quality setups.

---

## Scope & Complexity

- 9 scoring components with individual max point allocations
- 4 post-hoc bonus adjustments applied after base score
- Direction-aware multipliers (LONG vs SHORT treated differently)
- 2 kill gates that hard-block low-quality signals regardless of composite score
- direction_adjusted_score field alongside preserved raw composite_score
- 1,800+ deterministic validation tests
- Threshold: ≥65 = trade signal

---

## My Role

Designed all scoring logic, defined kill gate thresholds, discovered direction-dependence from live session data, implemented direction-aware multipliers, and built the full test suite.

---

## Technical Approach

9 Core Components:

| Component | Max Points | Source |
|-----------|-----------|--------|
| Stacked imbalances | 25 | Active stacked imbalance count + ratio |
| Structural levels | 20 | Key-level proximity + confluence |
| Flow streak | 15 | Directional flow streak length |
| Delta | 15 | Acceleration (+7) and/or divergence (+8) |
| Absorption | 15 | Counter-flow absorption strength |
| POC migration | 10 | POC migration direction + streak |
| Quality filter | ±variable | Bar quality assessment |
| OFI momentum | ±variable | Order flow imbalance streak |
| Bar shape | ±variable | P-shape/B-shape classification |

Kill Gates (hard block before scoring):

- Gate 1: stacks < 25 AND levels < 20 → blocked
- Gate 2: stacks < 25 AND ofi_momentum < 10 → blocked

Direction-aware multipliers (derived from live data):

- Bar shape: LONG ×-0.5 / SHORT ×1.0
- Quality filter: LONG ×1.5 / SHORT ×1.0

---

## Key Decisions & Tradeoffs

Direction-dependence discovery: Live session data showed SHORT + bar_shape ≥10 = 75% win rate vs LONG + bar_shape ≥10 = 10% win rate. Components cannot be evaluated direction-agnostically.

Preserved raw score: direction_adjusted_score is the operative signal gate but raw composite_score is preserved in the database for replay validation and historical analysis.

---

## Outcome

Signal count reduced from 1,460+/session to target of 10-20 high-quality setups. Kill gates remove the entire low-quality signal population before scoring. Direction-aware multipliers align score with observed win rate asymmetry.

---

## Architecture Diagram

```mermaid
graph TD
    A[Bar Close Event] --> B{Kill Gate 1<br/>stacks less than 25 AND levels less than 20}
    B -->|blocked| C[Signal Rejected]
    B -->|pass| D{Kill Gate 2<br/>stacks less than 25 AND ofi less than 10}
    D -->|blocked| C
    D -->|pass| E[9 Component Scoring]
    E --> F[Direction-Aware Multipliers<br/>LONG vs SHORT]
    F --> G{direction_adjusted_score >= 65?}
    G -->|yes| H[Trade Signal]
    G -->|no| I[No Signal]
    H --> J[Claude Advisory Layer]
    H --> K[Dashboard Feed]
    H --> L[(PostgreSQL)]
```
