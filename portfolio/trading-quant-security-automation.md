# Trading, Quant/Macro Research, Security Lab & 24/7 Automation Stack

Personal engineering and trading project notes covering day/swing futures trading research on **MNQ DEC26** (`12-26`) in **NinjaTrader 8**, a lightweight macro and market-research stack, networking and virtualization labs, and continuous Telegram news-bot experiments. This page documents my current setup and learning in progress; it is not a claim of professional trading or security-testing credentials.

> **Safety and scope:** Trading is risky and this material is for education and practice, not financial advice. Simulated results are not live-market results. Security testing is limited to systems I own, intentionally vulnerable training labs such as Hack The Box, or bug bounty targets where I have explicit authorization and within the published program scope. Do not test unrelated systems.

---

## Part 1: MNQ Day & Swing Trading Research + Macro Stack

A personal workflow for researching and practicing day and swing trading in **MNQ DEC26** (`12-26`) using a lightweight macro/fundamental and candlestick-target stack alongside NinjaTrader chart execution. The goal is to avoid unnecessary subscriptions and continuous heavy historical tick-replay processing; this setup does not guarantee accurate predictions or profitable trades.

### 1.1 Lightweight Research Alternatives

| Layer | Institutional / Heavy Option | Lightweight Tools to Explore | Purpose in Workflow |
| :--- | :--- | :--- | :--- |
| **Macro & Fed Data** | Bloomberg Terminal | **FRED**, **Forex Factory**, **Investing.com**, **TradingView Calendar** | Review rates, inflation, labor data, and scheduled economic releases. Check each service's current access and data terms. |
| **Quant / Terminal View** | Bloomberg analytics & functions | **OpenBB**, **Fincept Terminal**, **Koyfin** | Explore terminal-style macro/market data and screening; availability and free-tier features can change. |
| **Target & Candle Check** | Heavy NinjaTrader `Tick Replay` and stacked profiles | **TradingView** / **Vela** | Mark levels and alerts on candlestick charts as a supplementary check. |
| **Execution & Trade Log** | Institutional OMS / prop log | **NinjaTrader 8** (`Sim101` / eligible trial or live connection) + **Trade Performance** | Practice order workflows and review recorded executions and P&L. |

These tools may use different data sources, timestamps, contract conventions, and entitlements. Verify data quality, session settings, and permissions before relying on them.

### 1.2 NinjaTrader 8 Workspace Notes

- **Workspace:** `Ambrik`
- **Instrument and practice account:** `MNQ DEC26` (`12-26`) configured across Chart, **SuperDOM**, **Chart Trader**, and **Market Analyzer** on `Sim101`.
- **Data-feed distinction:** NinjaTrader's **Simulated Data Feed** is synthetic and useful for layout and order-routing practice; it is not live CME market data. A real-time feed requires an appropriate connection, exchange/data entitlements, and account credentials. Confirm current trial availability and terms directly with the provider.
- **Chart and indicator cleanup:** Removed duplicate `mzVolumeProfile` / `mzFootprint` instances after they contributed to tick-replay stalls.
- **Current split chart setup:** `ETFTPO` on a `30 Minute` chart for session structure and `ETFFootprint` on a `3 Minute` chart with 20-tick rows for focused order-flow observation around key levels.

### 1.3 Day & Swing Research Routine

1. **Macro and calendar review:** Check scheduled events such as FOMC, CPI, NFP, and GDP releases and review relevant FRED context. Treat this as context, not a directional signal by itself.
2. **Plan structure:** Mark higher-timeframe levels, session extremes, invalidation points, and planned exits before a practice trade.
3. **Use chart alerts carefully:** Set alerts on TradingView or Vela as a secondary way to notice price reaching a level. Alerts on another platform may differ from the execution feed and do not verify a NinjaTrader fill.
4. **Practice and audit:** Use `Sim101` for simulated execution. Review actual order and fill records in NinjaTrader **Control Center -> New -> Trade Performance**; distinguish simulated results from live results and include fees/slippage when evaluating performance.

---

## Part 2: Networking, AI/MCP Workflows & Virtualization Lab

### 2.1 Cisco Packet Tracer + Claude MCP

- Built and tested network topologies in **Cisco Packet Tracer**.
- Exploring **Claude via MCP (Model Context Protocol)** and custom workflows to assist with network tasks, scripting, and technical research.

### 2.2 VirtualBox Multi-OS Lab

- **Kali Linux:** Virtual machine for authorized security-learning exercises and lab practice.
- **Whonix:** Virtual machines used to learn about isolated, privacy-focused routing and sandboxed environments.
- **Ubuntu Linux:** Linux administration, bot-hosting, and background-service practice.

Keep virtual machines updated, use snapshots where appropriate, and isolate lab networks from systems that are not part of the exercise.

---

## Part 3: Web & Application Security Learning (In Progress)

I am currently practicing web and application security through **authorized bug bounty programs** and **Hack The Box**. This is ongoing learning, not a claim of professional penetration-testing experience.

- Use Hack The Box's intentionally vulnerable machines and labs for hands-on practice.
- Test real bug bounty targets only after reviewing the program's current scope, rules, and disclosure requirements.
- Keep testing non-destructive, avoid accessing or retaining other people's data, and stop if a test risks service disruption or goes out of scope.
- Document learning outcomes, remediation ideas, and lab findings without publishing sensitive data, credentials, or details that could put real users or systems at risk.

---

## Part 4: 24/7 Laptop Home Server & Telegram News Bots

- **Always-on home server:** Repurposed a dedicated laptop into an almost 24/7 server by configuring power, lid, and sleep behavior and running persistent background processes. Reliability depends on hardware, power, network availability, and maintenance.
- **Automated news publishing:** Built and deployed Telegram bots to fetch, format, and publish news updates continuously.

For production use, protect bot tokens and other secrets in environment variables or a secret manager, respect source-site/API terms and rate limits, and monitor failures and uptime.

---

## Notes & Disclaimers

- This repository records personal projects, research, and practice; tools and service features may change.
- Trading involves substantial risk, including loss of capital. Nothing here is financial advice or a recommendation to trade.
- Simulated trading is not equivalent to live trading, and past or simulated performance does not predict future results.
- Security testing must remain within systems you own or explicit written authorization and the applicable program scope.
