# GEX & Options Integration

**Domain:** Options Market Data · Real-Time API Integration
**Stack:** Python · aiohttp · GEXBot REST API · asyncio · TimescaleDB
**Status:** ✅ Live

---

## Problem

Order flow signals in futures tell you what participants are doing right now. Options market maker positioning tells you what they are hedged for — a complementary signal. Without GEX data, the system was blind to the options layer that acts as invisible support/resistance and drives intraday regime behavior.

---

## Scope & Complexity

- GEXBot Classic REST API client polling 5 tickers every 60 seconds
- Wall Migration Tracker: 8 signal types tracking put/call wall movement from session open
- Zero DTE Gamma Analyzer: per-strike delta/gamma/charm/vanna, Peak Money Line identification
- GEX Update Button: on-demand Claude + GEX analysis from dashboard
- gex_snapshots TimescaleDB hypertable
- Critical bug resolved: naive Pacific timestamps treated as UTC, blocking all signals during RTH

---

## My Role

Designed the GEX integration architecture, built the REST client, implemented wall migration tracker, defined 8 migration signal types, built Zero DTE analyzer with PML identification, and debugged the timezone handling issue.

---

## Technical Approach

Wall Migration Tracker — 8 signal types:

| Signal | Threshold | Trading Use |
|--------|-----------|-------------|
| PUT_WALL_RISING | ≥5 pts from open | Floor rising — bearish repositioning |
| PUT_WALL_FALLING | ≥5 pts from open | Floor dropping — wider downside room |
| CALL_WALL_RISING | ≥5 pts from open | Ceiling lifting — upside continuation |
| CALL_WALL_FALLING | ≥5 pts from open | Resistance compressing |
| WALLS_CONVERGING | Range narrowing ≥10 pts | Squeeze — breakout imminent |
| WALLS_DIVERGING | Range expanding ≥10 pts | Volatility expanding |
| RAPID_REPOSITIONING | ≥10 pts in 15 min | Institutional flow active NOW |
| ZERO_GAMMA_CROSSED | Price crossed zero gamma | Regime flip |

Zero DTE / PML: Peak Money Line = strike with most negative net GEX. Price above PML = SHORT bias. Price below PML = LONG bias. Charm decay tracked intraday.

---

## Outcome

GEX positioning, wall migration signals, and Zero DTE gamma analysis feeding Claude context on every 5-minute update. PML directional bias available for Claude synthesis with order flow state.
