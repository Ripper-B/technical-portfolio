# Real-Time Data Pipeline

**Domain:** Data Infrastructure / Event-Driven Architecture
**Stack:** C# · NinjaScript · TCP sockets · Python asyncio · FastAPI · TimescaleDB
**Status:** ✅ Live

---

## Problem

NinjaTrader 8 runs in a .NET environment with no native Python interoperability. Tick-level order flow data — delta, DOM snapshots, imbalances, bar analytics — needed to reach a Python AI backend in real time with sub-second latency, without disrupting the trading platform's performance.

---

## Scope & Complexity

- C# indicator serializing and transmitting data over TCP from inside NinjaTrader 8
- Python asyncio TCP server receiving, parsing, and routing messages
- 20-level LOB snapshots per bar close (Rithmic data feed)
- Multi-instrument routing: ES primary, NQ secondary — separate state per instrument
- Message schema versioning with backward compatibility requirement
- Clock-driven session phase detection (60-second heartbeat)

---

## My Role

Designed the full TCP message contract, implemented the C# serialization layer inside NinjaTrader, built the Python async ingestion server, and defined the message routing and state management architecture.

---

## Technical Approach

OrderFlowBridge.cs (C# · ~3,150 lines)
├── Processes every tick via OnMarketData
├── Builds bar analytics on close
├── Serializes to JSON with schema_version field
└── Transmits over TCP to port 5555

Python TCP Server (asyncio)
├── message_handler.py — routes by instrument + message_type
├── state_manager.py — per-instrument state
├── Schema validation on receipt
└── Feeds: scoring engine, Claude context builder, WebSocket

TCP protocol governance:

- All messages include schema_version field
- Backward compatible for at least one prior version
- Unknown versions rejected with structured log event

Session phase detection:

- 8-phase enum: GLOBEX, PRE_MARKET, OPENING_RANGE, INITIAL_BALANCE, RTH, FUTURES_CLOSE, CLOSED
- Clock-based 60-second heartbeat fires phase transitions during no-bar periods
- Signal blocking only for OPENING_RANGE and CLOSED phases

---

## Outcome

Sub-second end-to-end latency from bar close in NinjaTrader to composite score in Python. Stable multi-hour operation across full RTH sessions. Correct phase transitions during low-activity periods where bar-driven detection would freeze.
