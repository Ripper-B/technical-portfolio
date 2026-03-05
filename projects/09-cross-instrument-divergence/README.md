# Cross-Instrument Divergence Engine

**Domain:** Multi-Asset Analysis · Signal Confidence Modulation
**Stack:** Python · ES/NQ state management · 8 signal types · asyncio
**Status:** ✅ Live

---

## Problem

ES and NQ futures are highly correlated but diverge meaningfully at inflection points. The naive interpretation — NQ leads ES — oversimplifies a complex relationship and produces incorrect directional predictions when used as a trade signal. The real value is in convergence and divergence as confidence modifiers.

---

## Scope & Complexity

- Separate state managers for ES and NQ instruments
- 8 cross-instrument signal types
- Reframed from directional prediction to confidence modulation
- NQ data ingested via same OrderFlowBridge TCP pipeline as ES
- Dashboard card showing live ES/NQ relationship state

---

## My Role

Designed the divergence engine architecture, redefined the analytical framework from directional prediction to confidence modulation, implemented all 8 signal types, and integrated with Claude context builder.

---

## Technical Approach

Framework reframe (key design decision):

Original framing: NQ leads ES → trade ES in NQ direction
Rejected: correlation not consistent enough for directional reliability

Adopted framing: Convergence = conviction. Divergence = uncertainty.

- ES and NQ agree on direction → composite score confidence increases
- ES and NQ diverge → uncertainty flag, reduce conviction
- Neither instrument leads — both contribute evidence to a confidence assessment

8 Signal Types:

| Signal | Meaning |
|--------|---------|
| CONVERGENCE_BULLISH | Both ES + NQ showing buy flow — high conviction long |
| CONVERGENCE_BEARISH | Both ES + NQ showing sell flow — high conviction short |
| ES_LEADS_BULLISH | ES buying ahead of NQ — watch for NQ confirmation |
| NQ_LEADS_BULLISH | NQ buying ahead of ES — potential ES catch-up |
| ES_LEADS_BEARISH | ES selling ahead of NQ |
| NQ_LEADS_BEARISH | NQ selling ahead of ES |
| DIVERGENCE_WARNING | Instruments moving opposite — reduce conviction |
| NEUTRAL | No meaningful relationship signal |

---

## Key Decisions & Tradeoffs

Reframing from directional to confidence modulation was the critical intellectual decision. Back-testing the NQ leads hypothesis against historical signal data showed it was unreliable as a trade entry signal. Reframing preserved the correlation insight without false precision.

---

## Outcome

Cross-instrument state surfaced in Claude context on every update. Convergence signals add conviction to composite scores. Divergence warnings flag setups where instrument agreement is absent. Dashboard card shows live ES/NQ relationship state.
