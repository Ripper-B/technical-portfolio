# Claude AI Integration Layer

**Domain:** AI/ML · LLM Integration · Governance Architecture
**Stack:** Claude Opus API · Python · 28 context-building methods · structured prompting
**Status:** ✅ Live

---

## Problem

Raw composite scores tell you when to trade — they don't tell you why the setup is compelling or what invalidates it. The challenge: integrate AI reasoning into a live trading system without creating a reliability dependency or a governance risk.

---

## Scope & Complexity

- 4 report types: pre-session brief, 5-min structural update, post-signal analysis, EOD review
- 28 context-building methods assembling structured market state per API call
- 9 DOM interpretation rules governing Claude's order book analysis
- Hard governance boundary: Claude is advisory only — never modifies composite score
- Graceful degradation: Claude API failure does not affect trading
- Model: Claude Opus (auto-adjusts to latest Opus release)

---

## My Role

Designed the governance boundary, defined all 4 report types and trigger conditions, built the 28-method context builder, and implemented graceful degradation.

---

## Technical Approach

Governance boundary (hard constraint):

- Composite score ≥65 = sole trade gate
- Claude API = advisory only
- Claude must never modify composite score
- Claude must never suppress trade execution
- If Claude API fails → trading continues unaffected

Report schedule:

| Report | Trigger | Purpose |
|--------|---------|---------|
| Pre-Session | 6:25 AM PST | Structural bias, key levels, GEX regime |
| 5-Min Structural | Every 5 min RTH | Running market narrative |
| Post-Signal | On composite ≥65 | Confirms or questions the setup |
| EOD Review | 1:05 PM PST | Session recap, pattern analysis |

---

## Key Decisions & Tradeoffs

Advisory-only boundary: The most important architectural decision in the system. A Claude API outage cannot block a trade. Reliability of the gate takes priority over richness of AI input.

Model selection: Qwen 14B (local Ollama) evaluated and rejected — production data showed ~99% NEUTRAL responses. Claude Opus produces contextually specific, actionable analysis.

---

## Outcome

AI-powered market narrative running continuously during RTH sessions. Claude identifies structural context, level interactions, and setup quality that composite score alone cannot express — without creating a reliability dependency on the AI layer.
