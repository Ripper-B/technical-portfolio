# DOM Intelligence Beta — Parallel Analytics Module

**Domain:** Quantitative Analytics · Beta Validation Architecture
**Stack:** Python · Yang-Zhang volatility · VPIN · enhanced OFI · diagonal imbalance detection
**Status:** ✅ Live (observational — parallel to production)

---

## Problem

The production composite scoring engine uses heuristic components derived from domain knowledge. Academic research suggests more rigorous quantitative approaches — but they cannot be validated without live data, and cannot run on live data without risking production signal integrity.

The challenge: run experimental analytics against real market data without contaminating production scoring.

---

## Scope & Complexity

- 6 analytical engines running parallel to production — never touching composite score
- Yang-Zhang volatility estimator (14× more efficient than close-to-close)
- VPIN (Volume-synchronized Probability of Informed Trading) with CDF history persistence
- Enhanced OFI (Order Flow Imbalance) from consecutive DOM snapshots
- Diagonal imbalance detection engine
- Automatic agreement/disagreement tracking vs production scoring
- ~1,600 lines across 6 source files, 116 new tests, DB migrations

---

## My Role

Designed the beta-first architecture pattern, sourced and implemented academic formulations from primary papers, built the agreement/disagreement tracking framework, and defined promotion criteria.

---

## Technical Approach

Beta-first architecture:

Production composite score → trade gate (unchanged)
↓
Beta analytics module (parallel, observational)
├── yang_zhang_volatility.py
├── vpin_engine.py (with CDF persistence)
├── enhanced_ofi.py (DOM snapshot deltas)
├── diagonal_imbalance.py
└── beta_composite_overlay.py
↓
agreement_tracker.py
├── Records beta agrees/disagrees with production per bar
└── Generates agreement/disagreement pattern data

Academic sources implemented:

- Yang-Zhang (2000): σ²_YZ = σ²_overnight + k·σ²_RS + (1−k)·σ²_open-to-close
- Easley/López de Prado/O'Hara: VPIN = (1/n) × Σ|V_buy − V_sell| / VBS
- Cont/Kukanov/Stoikov (2014): OFI from consecutive DOM snapshots

---

## Outcome

6 analytical engines running live against production data every session. Agreement/disagreement data accumulating for statistical validation. Promotion decision deferred until pattern data establishes whether enhanced analytics improve signal quality.
