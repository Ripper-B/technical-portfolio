# Market Structure Tools Suite

**Domain:** Futures Market Structure · Custom Indicator Development
**Stack:** C# · NinjaScript · NinjaTrader 8 · Rithmic · TCP sockets
**Status:** ✅ Live

---

## Problem

ES futures trading requires continuous reference to 30+ structural levels — prior day POC/VAH/VAL, session opens, Asia/London ranges, settlement prices, opening range, initial balance — across multiple sessions and timeframes. Native NinjaTrader tools do not surface these levels in the format or precision required for systematic trading.

---

## Scope & Complexity

- 30+ custom indicators across 6 categories
- CME pairs-of-2 value area expansion algorithm implemented across all POC/VA indicators
- D1-D5 reference levels (5 prior days of POC/VAH/VAL)
- Tick count off-by-one errors corrected in value area calculation
- XML + CSV dual-output for settlements data consumed by Python level manager
- OrderFlowBridge.cs (~3,150 lines) — sole active TCP bridge to Python backend

---

## My Role

Designed and implemented all indicators, identified and corrected the CME value area expansion algorithm, built the TCP bridge architecture, and defined the CSV export format consumed by the Python level manager.

---

## Indicator Categories

| Category | Indicators | Purpose |
|----------|-----------|---------|
| Bridge | OrderFlowBridge.cs | TCP socket bridge → Python backend (port 5555) |
| Session Levels | 8 indicators | Asia, London, IB levels, pre-market ranges |
| POC / Value Area | 6 indicators | Daily and multi-session POC, VAH, VAL, VWAP |
| Settlements | 2 indicators | Daily settlement levels, 5-min updates |
| Tape Analysis | 7 indicators | DOM flow, imbalance detection, tape histogram |
| Opening Range | 3 indicators | OR and IB level tracking |

---

## Key Decisions & Tradeoffs

C# changes are expensive — each change requires recompile and chart reload. Governance rule: batch all NT8 changes into single releases. Prefer Python-side solutions where possible.

OrderFlowBridge as sole bridge: Consolidating all data transmission through one indicator reduces complexity, eliminates synchronization issues, and gives a single point of schema versioning.

---

## Outcome

30+ structural levels available to the Python backend on every bar close. POC/VAH/VAL calculated with correct CME algorithm. All session levels feeding the level manager for proximity scoring in the composite engine.
