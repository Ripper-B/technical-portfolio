# ES OrderFlow AI v2 — Full Platform

**Domain:** AI Trading Intelligence Platform
**Stack:** Python · FastAPI · Claude Opus API · PostgreSQL · TimescaleDB · WebSocket · C# · NinjaTrader 8
**Status:** 🔄 Active Development

---

## Problem

Institutional order flow in ES futures is visible in real-time through level 2 data — but the signal-to-noise ratio is extreme. Raw DOM data, delta, imbalances, and options positioning each tell part of the story. No single signal is reliable alone. Manual synthesis across 4+ simultaneous data streams during live trading is cognitively impossible at the speed required.

The gap: a system that ingests all data streams, scores confluence in real time, applies AI reasoning, and surfaces only the highest-conviction setups — without replacing the human decision.

---

## Scope & Complexity

- Data ingestion: NinjaTrader 8 C# indicator → TCP socket → Python backend at sub-second latency
- Instruments: ES futures primary, NQ secondary (cross-instrument divergence engine)
- Data vendors: Rithmic (20-level LOB), GEXBot REST API (5 tickers, 60s polling), Unusual Whales, MenthorQ
- Backend: FastAPI + Uvicorn, asyncio, PostgreSQL/TimescaleDB
- AI layer: Claude Opus API with 28 context-building methods, 9 DOM interpretation rules
- Dashboard: Live web dashboard, WebSocket broadcast, 22 information cards
- Test suite: 1,800+ tests, zero tolerance for regressions
- Governance: Hard trade authority boundary — composite score ≥65 is sole trade gate; Claude is advisory only and never modifies scoring

---

## My Role

Sole architect and program manager. Defined all requirements, designed full-stack architecture, managed phased build roadmap across 8+ phases, made all technical tradeoffs, and implemented every component.

---

## Technical Approach

Architecture pattern: Event-driven pipeline with strict component boundaries

NinjaTrader 8 (C# indicators)
└── OrderFlowBridge.cs → TCP socket (port 5555)
↓
Python FastAPI Backend
├── TCP ingestion → message_handler.py
├── state_manager.py (per-instrument state)
├── composite_score_engine.py (9 components + 4 adjustments)
├── claude_context_builder.py (28 format methods)
├── claude_integration.py (Opus API, advisory only)
├── dom_intelligence/ (10 fusion read states)
├── gex_analyzer/ (GEXBot REST client, wall migration tracker)
├── level_manager/ (30+ key levels, 7 CSV sources)
└── WebSocket broadcast server
↓
PostgreSQL / TimescaleDB
├── bar_analytics (hypertable, 28 columns per bar)
├── gex_snapshots (hypertable, 5 tickers)
└── trade_journal
↓
Web Dashboard (HTML/CSS/JS)
└── 22 cards across 3 panels — live WebSocket feed

Key architectural decisions:

- Claude advisory-only boundary: Claude API never modifies composite score or suppresses execution. If Claude API fails, trading continues unaffected.
- 15-range bars as primary signal unit: Range bars normalize volume-per-bar, making imbalance detection consistent across volatility regimes.
- Beta-first for risky analytics: New analytical engines run parallel and observational before any production integration.
- Direction-aware scoring: SHORT signals use different component multipliers than LONG signals — derived from live session win rate data, not theory.

---

## Key Decisions & Tradeoffs

| Decision | Chosen | Rejected | Reason |
|----------|--------|----------|--------|
| AI model | Claude Opus API | Qwen 14B / Ollama | Production data showed Qwen ~99% NEUTRAL responses |
| Dashboard | HTML/JS + WebSocket | DearPyGui | Web-based, any device, no install required |
| AI role | Advisory only | Trade gate | AI failure must not stop trading |
| Bar type | 15-range bars | Time-based bars | Normalizes volume per signal unit |

---

## Outcome

- Real-time composite scoring across 9 components firing on every bar close
- Claude Opus AI advisory reports: pre-session, 5-min structural, post-signal, EOD review
- Live dashboard with 22 information cards
- Beta analytics module running parallel: Yang-Zhang volatility, VPIN, enhanced OFI, diagonal imbalance
- 1,800+ test suite with zero regression tolerance

---

## Architecture Diagram

```mermaid
graph TD
    A[NinjaTrader 8<br/>OrderFlowBridge.cs] -->|TCP port 5555| B[Python Backend<br/>FastAPI + asyncio]
    B --> C[Message Handler]
    C --> D[State Manager<br/>ES / NQ]
    D --> E[Composite Score Engine<br/>9 components · ≥65 gate]
    D --> F[Claude Context Builder<br/>28 format methods]
    F --> G[Claude Opus API<br/>advisory only]
    E --> H[WebSocket Broadcast]
    G --> H
    D --> I[(PostgreSQL / TimescaleDB)]
    H --> J[Web Dashboard<br/>22 cards · live]
    K[GEXBot REST API<br/>60s polling] --> D
    L[Level Manager<br/>30+ key levels] --> E
```
