# Investment Swarm 🐝

**Multi-agent autonomous trading system for Interactive Brokers.
LLM agents propose. Code-enforced rules dispose.**

Nine specialized AI agents run hourly market cycles — scanning, sizing,
approving and executing trades — but every order must survive three
independent code-level validations derived from the **Trading Bible**:
a rulebook built from 5 years of empirical market data and the system's
own documented failure patterns.

> ⚠️ **Disclaimer:** Runs on an IBKR paper account. This is not financial
> advice and not an asset-management service. Trading involves risk.

---

## Why this exists

Most LLM trading experiments fail the same way: the model is smart, the
system is fragile. Unbounded shorts, no stop-losses, position sizes
detached from real NAV, selling into panics. This project inverts the
architecture — the LLM never has the last word.

**Design invariant: agents propose, code disposes.** Every order passes
`bible.check_order()` at three layers (Strategy → Risk → Execution). The
final check runs against live IBKR positions, not cached state. The LLM
cannot approve what the code rejects.

## The agents

| Agent | Role |
|---|---|
| **Market** | Scans watchlist (index ETFs + equities), generates signals |
| **Sentiment** | Validates signals against market sentiment |
| **Strategy** | Converts signals into sized orders under Bible constraints |
| **Risk** | Independent approval layer with code-level veto |
| **Execution** | Places IBKR bracket orders; final validation vs live positions |
| **Portfolio** | Health monitoring and P&L tracking |
| **Learning** | Extracts reusable patterns from every error and rejection |
| **IT** | Infrastructure diagnostics, IB Gateway auto-reconnect |
| **Supervisor** | Real NAV tracking, persisted reports, bidirectional Telegram bot |

## The Trading Bible

Every rule is backed by evidence — from 5 years of SPY/PLTR history
(2021–2026) and 365 failure patterns mined from the swarm's own
learning database:

| Rule | Constraint | Evidence |
|---|---|---|
| R1 | Regime filter: SPY vs MA200 → BULL / DEFENSE mode | The 2022 bear (−25%) was the only slow crash in 5y; MA200 flagged it early |
| R2 | Shorts prohibited; SELL clips to held quantity | PLTR rose 13× in 22 months while unconstrained agents accumulated 1,623 short shares |
| R3 | Index panics (>7% in 5d) = partial buy, never sell | Apr-2025: SPY fell −18%, gained +10.5% the day after the bottom, full V-recovery in 1 month |
| R4 | Max 5% NAV per order, 20% per symbol, 60% invested | Position sizing detached from real NAV was a documented failure mode |
| R5 | Mandatory bracket orders: SL −8% / TP +15% (stocks), SL −5% / TP +10% (index ETFs) | 100% of early trades lacked stop-losses |
| R6 | No new entries within ±3 days of earnings (high-beta names) | PLTR single-day earnings moves: +31%, +23%, +24%, −12% |
| R7 | No averaging down more than once; 5-day cooldown after any stop-loss | Loss-chaining pattern found in the error database |
| R8 | Max 3 simultaneous high-beta positions | Correlation concentration risk (PLTR/NVDA/TSLA/AMD/RIOT) |

## Architecture
Market signals → Sentiment check → Strategy sizing → Risk approval → Execution
│                │              │
bible.py         bible.py       bible.py
(constraints)      (veto)     (live positions
+ bracket orders)

+ Supporting agents: Portfolio (P&L health), Learning (pattern extraction from
every error), IT (Gateway auto-reconnect), Supervisor (real NAV, reports,
Telegram bidirectional control).

## Stack

- **Python 3** with `ib_async` → IB Gateway (paper mode, port 7497)
- **Anthropic Claude (Haiku)** for agent reasoning
- **Supabase** for signals, strategies, reports and learned patterns
- **Telegram Bot API** for reports and bidirectional chat control
- **yfinance** for market data and regime calculation

## Quick start

1. Clone the repository
2. Install dependencies: `pip install ib_async anthropic supabase yfinance requests schedule python-dotenv`
3. Create a `.env` file (never commit it) with your keys:
   `ANTHROPIC_API_KEY`, `SUPABASE_URL`, `SUPABASE_KEY`, `TELEGRAM_BOT_TOKEN`,
   `TELEGRAM_CHAT_ID`, `IBKR_USERNAME`, `IBKR_PASSWORD`, `IBKR_MODE=gateway`
4. Install IB Gateway (paper mode) and enable API on port 7497
5. Run: `python3 main.py`

## Validation status

The system is in its mandatory **6-month paper-trading gate**: minimum
100 closed trades and 30 days of clean broker reconciliation before any
real capital is considered. Weekly equity curve vs SPY benchmark is the
success metric.

## License

MIT
