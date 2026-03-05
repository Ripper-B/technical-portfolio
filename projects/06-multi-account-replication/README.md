# Multi-Account Replication System

**Domain:** Operations Infrastructure · Latency-Constrained Systems
**Stack:** NinjaTrader 8 · automated order routing · synchronization
**Status:** ✅ Live

---

## Problem

Trading a validated signal across multiple funded performance accounts requires identical execution across all accounts within milliseconds. Manual execution introduces timing asymmetry — the first account fills at a different price than the last. Replication lag creates P&L divergence and risks partial fills in fast-moving markets.

---

## Scope & Complexity

- Multi-account order routing from a single signal source
- Latency-constrained synchronization across all accounts
- Position sizing consistency with structured scale-out
- Failure isolation: one account execution failure must not cascade to others

---

## My Role

Designed the replication architecture, defined latency requirements, implemented execution routing, and established failure isolation patterns.

---

## Technical Approach

Single signal source generates one execution decision. Replication layer fans out simultaneously to all accounts. Each account's execution is independent — a fill failure or rejection at one account does not block execution at others.

Scale-out structure:

- T1: 40% of position
- T2: 30%
- T3: 20%
- Runner: 10%

---

## Outcome

Consistent execution across all accounts from a single trade signal. Timing asymmetry reduced to sub-tick on normal market conditions. Failure isolation prevents single-account issues from affecting the full book.
