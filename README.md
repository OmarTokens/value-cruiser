# Value Cruiser

A calm Claude agent for long-term money: a fixed five-fund core does the steady work, a small value sleeve hunts for bargains. A **model portfolio** follows the rules in public, **% only**. About 4–10 trades a year, and **you place every one yourself**.

> **Dec 1, 2026: this repo is changing jobs.** The Value Cruiser model portfolio is closed (final entry in [LIVE.md](LIVE.md)). From here the repo is the written record of one real long-term account: the plan, the reason for each holding, and a short weekly note, in **% only**. Start at [system/](system/README.md). The Friday release is paused.

**Get the Friday update:** Watch → Custom → **Releases** · [Full weekly log](LIVE.md) · [Fast sibling: Twin Turbo →](https://github.com/OmarTokens/twin-turbo-trader)

![Value Cruiser live scoreboard](live/scoreboard.svg)

![Season 1, week by week vs the S&P 500](live/season.svg)

## This week

<!-- CAPTAINS-LOG:START -->
### Weekly log: week 4 (ending Oct 30, 2026)
**-1.1%** since start vs S&P 500 -1.8% · QQQ -7.9% · Bitcoin -9.2%  
This week -0.8% vs S&P -0.6% · worst drop -1.5% vs S&P -2.9% (calmer) · Within range  
Mix: VTI 35.8 · VXUS 26.3 · GLDM 8.5 · SGOV 9.1 · JAAA 9.1 · Value sleeve 11.2  
Trades: none. The bands held. [Full log →](LIVE.md)
<!-- CAPTAINS-LOG:END -->

![The weekly call](live/call.svg)

![Calm meter](live/calm.svg)

> **Long-term money, not a trading sandbox.** **Not financial advice:** you can lose money (the backtest fell −13% at its worst, and real markets can do much worse). Read the [fine print](#the-fine-print).

## The value sleeve

![Value sleeve report card](live/picks.svg)

Up to 5 quality companies trading **at least 25% below their own 5-year forward P/E**, for a reason that looks temporary. Screened on the first Friday of each month; every pick and every skip is explained in the [log](LIVE.md#value-sleeve-picks).

## Watching the market

![Deep-drop watch](live/deepdrop.svg)

The live model keeps its original rules for the 26-week test. The market check, deep-drop levels and bear watch are tools for your own accounts, shown here so you can see where they stand each week.

## The race

![Twin Turbo vs Value Cruiser](live/race.svg)

Same start, opposite philosophies. [Twin Turbo](https://github.com/OmarTokens/twin-turbo-trader) is the fast sibling: momentum trading in a small, separate account.

## How it works

We tested the fancy stuff (trend filters, dip rules, tilting toward last year's winner) and **none of it beat a plain, rebalanced mix** on a fair test. So the core stays boring, and the fun goes in a small, capped sleeve:

| Part | Share | What it does | Pace |
|---|---|---|---|
| **CORE** | **90%** | Five funds at fixed weights: US stocks, international stocks, gold, T-bills, AAA loans. Rebalanced when something drifts. | ~1–2 trades/quarter |
| **VALUE SLEEVE** | **10%** | Up to 5 quality companies trading **cheap vs their own history**, reviewed monthly | ~1 trade/month |

**Together: a calmer ride than the S&P 500**, all from rules, no vibes.

<details>
<summary><b>The rules: core, value sleeve, brakes</b></summary>

#### Core

| Rule | Setting |
|---|---|
| **US stocks** | **36%** `VTI` (the whole US market) |
| **International stocks** | **27%** `VXUS` (everything outside the US) |
| **Gold** | **9%** `GLDM` |
| **T-bills** | **9%** `SGOV` (0–3 month US Treasury bills; almost never moves) |
| **AAA loans** | **9%** `JAAA` (only the safest, AAA-rated slices of bundled business loans; floating rate) |
| **Drift bands** | Big parts **±5 points** (US 31–41%). Small parts **±25% of target** (gold 6.75–11.25%). |
| **Course correction** | A part outside its band → the agent drafts a rebalance |
| **Quarterly tune-up** | First trading day of Jan / Apr / Jul / Oct: small fixes only if a part is more than 1% of the portfolio off |
| **New money** | Goes to the part furthest below target. No selling needed. |
| **Taxes** | Sell inside IRAs/Roths first. Any sale in a taxable account gets a flag: check gains, holding period and wash sales, or use new money instead. |

#### Value sleeve

| Rule | Setting |
|---|---|
| **Hunting ground** | The **50-name watchlist** below |
| **Cheap** | Forward P/E (price ÷ next year's expected earnings) at least **25% below the company's own 5-year median** |
| **Quality** | Profitable, and earnings estimates haven't fallen more than 10% in 3 months |
| **The why** | The reason it's cheap has to look **temporary**. If it looks permanent, it's a value trap. Skip it. |
| **Size** | Up to **5 names**, starters of ~2% each, max **2.5% per name**, **10%** total |
| **Earnings** | No new buys within 2 trading days of a report |
| **Exit** | Monthly review: the agent flags a name when it's no longer cheap (back above its median) or the "temporary" reason turned permanent. You decide. |

#### Brakes

- **Never** market timing, leverage, options, shorting, crypto, or changing the targets on its own
- **Stale or missing prices** → no plan that day, and it tells you why

#### The value watchlist: 50 names

Large, established US companies from across the economy. This is a **fixed list**, so the screen can't chase whatever is hot this week.

`AAPL` · `ABT` · `ACN` · `ADBE` · `AMGN` · `AMZN` · `AVGO` · `CAT` · `CI` · `CMCSA` · `COST` · `CRM` · `CSCO` · `DE` · `DHR` · `DIS` · `ELV` · `FDX` · `GOOGL` · `HD` · `HON` · `IBM` · `INTU` · `JNJ` · `KO` · `LLY` · `LOW` · `MA` · `MCD` · `MDT` · `META` · `MRK` · `MSFT` · `NFLX` · `NKE` · `NVDA` · `ORCL` · `PEP` · `PFE` · `PG` · `QCOM` · `SBUX` · `TMO` · `TMUS` · `TXN` · `UNH` · `UNP` · `UPS` · `V` · `VZ`

 **Make your own call:** remove anything you don't want to own. Keep it **40+ names**.

</details>

<details>
<summary><b>New Oct 30: market check, deep-drop plan, bear watch, tax and self-improving rules</b></summary>

### Market check, deep-drop plan and self-improving rules

*Added Oct 30, 2026.* These are habits that grew out of running the same agent on a real household portfolio through a choppy October. They don't change the core: the bands still do the steering, and the agent still never trades. They make the **value sleeve, new money and the hard days** smarter.

> **The live model above keeps its original rules** until week 26, so the scoreboard stays a fair test. Everything in this section is for your own accounts.

#### 1 · Market check before any value-sleeve buy

Every idea gets a one-word label for the market, worked out from data, not headlines:

| Label | When | What it means for value-sleeve buys |
|---|---|---|
| **CALM** | None of the warning signs below | Normal starter size |
| **STRESSED** | Any of: S&P 500 below its 50-day average · VIX at 20 or more · a semiconductor fund 10%+ below its 20-day high or down 5 days running · 10-year yield up 0.25 points or more in 20 sessions | Half-size starters, quality names only, nothing new in chips or AI hardware |
| **RISK-OFF** | Bear watch is on (point 3) | No new value buys outside the drop levels |

The agent writes the label and the reasons on every idea, so you can see why something was held back. Prices in an idea must be live (with the time shown), and every valuation names a dated source no older than 7 days; anything older is marked **STALE**.

#### 2 · A plan for new money on deep drops (optional)

If you keep a cash or T-bill reserve beyond the 9% core T-bill slice, decide **now, while it's calm,** how it gets used if the market falls. Measured from the S&P 500's high:

| Level | S&P 500 from its high | Share of your reserve (a guide, not a trigger) |
|---|---|---|
| 1 | −5% | about 15% |
| 2 | −10% | about 21% |
| 3 | −15% | about 23% |
| 4 | −20% | about 23% |
| 5 | −25% to −30% | about 18% |

One step per level per drop; if the market bounces, nothing is undone. Five levels instead of three is deliberate: an early-heavy plan spends most of the reserve by −10% and has little left near a real bottom.

#### 3 · Bear watch: ride it, with a plan

The question everyone asks in a sell-off: *do I get out and wait in cash, or ride it?* Getting out needs two good calls (when to leave and when to come back), and the best days often come right after the worst ones. So the core rides. What changes is the **warning and the menu**:

- **Bear watch ON** when the S&P 500 has closed below its 200-day average for **10 straight sessions** and is **at least 10% below its high**.
- While it's on, the market label is RISK-OFF, new money follows the drop levels, and the agent shows a **de-risk menu once**. You decide; nothing happens automatically:
  1. trim the most crowded or speculative positions **inside tax-advantaged accounts first** (no tax on those sales),
  2. harvest losses in taxable accounts (a tax refund that also raises cash; the wash-sale guard applies),
  3. pause new buys until the S&P 500 is back above its 200-day average.
- **All clear** after 10 straight closes back above the 200-day average.

#### 4 · Tax-loss harvest with a household-wide wash-sale guard

- In taxable accounts, the agent flags a holding that is under water by more than your threshold (set it in dollars when you set up; small losses aren't worth the trade).
- **Wash sales count across every account you and your household own, IRAs included.** If the same fund is bought anywhere within 30 days before or after the sale, the loss is disallowed, and if the buy was in an IRA it's lost for good. The agent checks every account before calling a loss "clean".
- After a harvest, the sold fund is paused in **every** account for 31 days. Two funds from different issuers that hold the same thing (two gold funds, two bitcoin funds) may count as identical: treated as a risk, not a clean swap.
- The usual play: take the clean loss and rotate the money into something you want to hold for years.

#### 5 · Review dates, not buy dates

Calendar dates (for example after an election or a Fed meeting) are **review dates**: the agent re-checks the plan and brings ideas that pass the value check and the market check. Nothing is bought just because the date arrived. A name that reports earnings within 10 trading days normally waits for the report.

#### 6 · Rules that improve themselves

Every rule the agent follows lives in one registry with an ID, the reason it exists and how it will be judged.

- **LOCKED** rules are your values and safety limits (research only, your exclusions, who gets emails). The agent never proposes removing them.
- **DEFAULT** rules (sizes, timing, checks) can be bent once if the agent names the rule and says why, and can be changed through the weekly review.
- **EXPERIMENT** rules run for 4 weeks with a pass/fail metric, then are kept or dropped.

The loop:
1. Every idea gets an ID (`I-1029-1`). Your answer (`OK` / `NO` plus a reason) is logged.
2. Every time a rule blocks something, the agent records the price at that moment, then checks it 1, 4 and 12 weeks later. That shows what each rule actually cost or saved.
3. On Fridays the agent proposes **at most 3 rule changes**, each with numbers. If a rule was overridden twice, or blocked an idea that then rose more than 5%, at least one proposal must **relax** a rule. A reason you give twice must produce a new rule.
4. You reply `APPROVE P-3`, `TEST P-3` (4-week trial) or `NO P-3`. Approved changes are applied everywhere the rule lives, with a changelog line.

#### 7 · One dashboard instead of long emails (optional)

If you'd rather open one page than read emails, ask the agent to build a private Claude artifact dashboard. The layout that worked best: **your day first** (portfolio value, today's move against the S&P 500, and every holding's move in dollars and percent, largest first), then a short brief (a headline, three drivers, one line for today, a three-sentence take, details folded away), then ideas you can answer with a tap, plans, tax and the rule proposals. The emails shrink to a two-line nudge with the link.

</details>

## Build your own

<details>
<summary><b>Launch in 15 minutes (3 questions)</b></summary>

| Step | Do this |
|---|---|
| 1 | **Connect** in Claude (Settings → Connectors): **Interactive Brokers** (required: it needs an IBKR login for prices, but your investments can be at any broker) and **Gmail** (for the email; optional) |
| 2 | **Create a Cowork project.** Name it after your agent. |
| 3 | **Paste this** into a new session: *"Set me up from this guide: https://github.com/OmarTokens/value-cruiser. Ask me the 3 questions, save the engine and my config to the project, then do a dry run with a sample email. No trades."* |
| 4 | **Say "schedule it."** It runs weekdays at **~4:30 pm ET** (after the close) and Mondays at **~10:15 am ET** (value screen). Turn on **"Automatically approve"** in the scheduled task's settings if it's offered. |
| 5 | **When an email says "course correction":** read the plan, place the orders yourself at your broker, then tell the agent what filled. |

> **Use your tax-advantaged accounts.** The agent does its selling inside IRAs and Roths first, so most rebalancing never creates a tax bill.

#### 1 · How much, and where?
Each account's value and whether it's **taxable** (a normal brokerage account) or **tax-advantaged** (IRA, Roth, 401k). Type it in or paste a screenshot of your positions (**crop out account numbers**).

#### 2 · Which mix?

| | **Value Cruiser** *(default)* | **Core Only** |
|---|---|---|
| Mix | 90% core / 10% value sleeve | 100% core, no stock picking |
| Trades/year | ~10 | ~4 |
| Backtest return (Aug 2022 → Oct 2026)* | +82% | +80% |
| Worst drop* | −12.8% | −12.4% |
| For you if… | You like hunting for bargains with a small slice | You want zero opinions, just the bands |

<sub>*The value sleeve can't be backtested, so it was modelled as extra US stocks. See [the evidence](#the-evidence-and-its-limits).</sub>

#### 3 · Email vibe?
 Ship's captain · Wall St veteran · Zen monk · Chill surfer · Plain · *invent your own*

</details>

<details>
<summary><b>The daily email and mission control</b></summary>

**Sample ("Ship's captain" voice):**
> **Subject: Value Cruiser — Tue Oct 6 — 1 course correction**
>
> Steady seas, Captain. One instrument is outside its band.
>
> **GOLD** is at 12.0% vs a 9.0% target (band ±2.25). Strong run.
> **SELL — GLDM** · IRA · `≈12 sh` · no tax inside the IRA
> **BUY — VXUS** · IRA · `17 sh` · international is furthest below target
>
> **Mix:** US 36.9 · Intl 25.0 · Gold 12.0 · T-bills 9.8 · AAA 9.9 · Value 4.7 (room for 2 starters)
> **On the radar:** ABC (P/E 31% below its median), DEF (27% below; reports in 9 days)
>
> Orders are yours to place. Tell me what filled. — **Value Cruiser**
> <sub>Automated output from your own tool, not financial advice. You make every call.</sub>

**Remix anytime:** `email vibe pirate` · `email shorter` · `email only when action`

| If… | Say |
|---|---|
| You want a quick picture | `status` |
| Where's the drift? | `drift` |
| Draft a rebalance now | `rebalance plan` |
| New money arrived | `new cash 5000` |
| Value ideas now | `screen` / `explain <TICKER>` |
| You traded | `filled: bought 10 VTI at 378 in IRA` |
| Change the mix | `mix cruiser` · `mix core only` |
| Take a break | `pause` / `resume` |

 **Golden rule:** **don't steer by the news.** The bands do the steering. The most expensive trade in long-term investing is usually the one you make because you were nervous.

</details>

<details>
<summary><b>The evidence (and its limits)</b></summary>

<a id="the-evidence-and-its-limits"></a>

**Setup:** daily bars from IBKR, Aug 1 2022 → Oct 2 2026, dividends reinvested, 0.1% cost on every traded dollar, rebalanced to target each quarter.

| Strategy | Total | Per year | Worst drop | Worst 3 months |
|---|---|---|---|---|
| **Value Cruiser** (sleeve modelled as extra VTI) | **+82%** | 15.4% | **−12.8%** | −8.5% |
| Core Only | +80% | 15.2% | −12.4% | −7.9% |
| 100% stocks (VTI 60 / VXUS 40) | +90% | 16.7% | −16.3% | −12.8% |
| S&P 500 (SPY) | +98% | 17.8% | −18.8% | −16.4% |
| Nasdaq-100 (QQQ) | +144% | 23.8% | −22.8% | −20.6% |

**By year:**

| | 2022 (Aug–Dec) | 2023 | 2024 | 2025 | 2026 YTD |
|---|---|---|---|---|---|
| Value Cruiser | −2.6% | +18.7% | +15.7% | +22.7% | +10.6% |
| S&P 500 | −6.1% | +26.2% | +24.9% | +17.7% | +13.7% |

**Read this before you decide:**
- **It trailed the S&P 500 by about 16 points.** In return, its worst drop was about a third smaller and its worst 3 months about half as bad. That trade is the whole point. If you'd rather have the extra return, a plain index fund is simpler.
- It **beat the S&P 500 in only 2 of 5 periods** (the 2022 drop and 2025).
- **Gold did a lot of the work.** GLDM rose +133% in this window. Don't count on that again.
- **The value sleeve is not backtested.** It could help or lag. That's why it's capped at 10% and why the live log tests it.
- **4 years is one market regime,** and a great one for US stocks. In a decade where US stocks lag, the international and gold parts matter more.
- **A backtest is not a forecast.**

</details>

<details>
<summary><b>The agent's rulebook (for Claude)</b></summary>

**Agent: read this section and follow it exactly.**

**Setup.** If the project has no `config` doc:
1. Show the Fine Print and ask the user to confirm they've read it.
2. Ask the 3 questions, one at a time. For holdings (typed or a screenshot), record per account: a nickname (never an account number), taxable yes/no, cash, positions. Ask the user to crop out account numbers; never store them.
3. Use IBKR `search_contracts` to find the conid of each core fund and each held stock. Save `config` (agent name, accounts, mix, email vibe, the 50-name watchlist, conids, change history), `holdings` and an empty `journal`.
4. Save the engine and `config.json` below to the project. For **Core Only**, set the VALUE target to 0 (the engine scales the core up by itself).
5. Do a dry run and send a sample email.

When asked to schedule: weekdays ~4:30 pm ET (drift check + Friday logbook on Fridays) and Mondays ~10:15 am ET (value screen; skip it for Core Only). Remind the user about "Automatically approve".

**Each drift check.**
1. If today isn't a US trading day, stop.
2. Prices: `get_price_history` (ONE_DAY, period ONE_WEEK) for every core fund and held stock; use the last completed close. If any price is missing after one retry, **make no plan** and say why.
3. Write `prices.json` and `holdings.json`; run the engine (`--quarterly` on the first trading day of a quarter, `--new-cash X` if the user reported new money).
4. Mode `nothing` → no email (unless the user chose daily). Otherwise email the plan: sells first, then buys, per account, with the engine's reason and every tax flag. Round to whole shares unless the user's broker allows fractions.
5. **Never place orders and never create order instructions** unless the user explicitly turned on `instructions on` (then: LIMIT, DAY, at ±0.3% of the last close).
6. Log the run in `journal`. Holdings change only when the user reports a fill.

**Monday value screen.**
1. Candidates: the 50-name watchlist minus held names minus anything the user removed.
2. For each, find the forward P/E and the 5-year median P/E from at least one dated source. Never invent a number; skip a name if you can't source it.
3. Keep names trading at least 25% below their own median, that are profitable, and whose estimates haven't fallen more than 10% in 3 months.
4. Research the best ~8: latest earnings and guidance, big news, why it's cheap, next earnings date. Rank on "cheap for a reason that looks temporary."
5. Email the top 5 with why / main risk / next earnings date, plus the room left in the sleeve. **No buy unless the sleeve has room and the user decides.**
6. Monthly, re-check each held value name: has the reason it was cheap become permanent? Flag it; never insist.

**Friday logbook.** Week and since-start % for the user's portfolio (deposit-adjusted) vs `SPY`, current mix vs targets, value-sleeve status, anything due next week.

**Market check, drop levels and bear watch** (see "Market check, deep-drop plan and self-improving rules"; skip any part the user turned off).
1. Before any value-sleeve idea, label the market CALM / STRESSED / RISK-OFF from IBKR data: S&P 500 (`SPY`) daily closes for one year (50- and 200-day averages, distance from the high), `VIX`, a semiconductor fund's 20-day high and losing streak, and the 10-year yield now vs 20 sessions ago. Size the idea by the label and show the reasons in one line.
2. Count consecutive closes below and above the 200-day average. Turn bear watch on and off exactly as the guide says. The day it turns on, show the de-risk menu once; afterwards, one line a day. Never sell or suggest selling outside that menu, tax-loss flags and post-earnings reviews.
3. If the user set a reserve, list the drop levels and the share of the reserve for each. When a level is newly crossed at a close, open the next email with it. One step per level per drop.
4. Wash-sale guard: before calling any loss clean, check buys of the same ticker in every account the user listed (IRAs and a partner's accounts too) in the last 30 days and any planned buy in the next 30 days. After a harvest, pause that ticker in every account for 31 days.
5. Self-improving rules: keep a `rules` doc (ID, class LOCKED / DEFAULT / EXPERIMENT, text, origin, metric). Give every idea an ID and log the user's verdicts. Log every rule hit with the live price of whatever it held back. On Fridays, propose at most 3 changes with numbers, following the relax/add triggers in the guide. Apply only what the user approves or tests, everywhere the rule lives, and write a changelog line.

**Guardrails (not negotiable).**
- Research and planning only; the user places every order.
- Long-only funds and stocks: no options, margin, shorting, leveraged/inverse funds, or crypto.
- Follow the engine for the core. Don't time the market or change targets on your own.
- Never call output advice, a recommendation, or a guarantee. Never invent a price, date, holding or source.

<details>
<summary><code>engine.py</code></summary>

```python
"""Value Cruiser engine: drift check + rebalance planner for a calm core + small value sleeve.

Usage:
  python3 engine.py --config config.json --holdings holdings.json --prices prices.json [--new-cash 5000] [--quarterly]

config.json   : {"sleeves": {"US": {"fund": "VTI", "target": 0.36}, "INTL": {"fund": "VXUS", "target": 0.27},
                             "GOLD": {"fund": "GLDM", "target": 0.09}, "TBILLS": {"fund": "SGOV", "target": 0.09},
                             "CLO": {"fund": "JAAA", "target": 0.09}, "VALUE": {"fund": null, "target": 0.10}},
                 "value_max_per_name": 0.025, "min_trade": 100}
holdings.json : {"accounts": [{"name": "IRA", "taxable": false, "cash": 1200.0, "positions": {"VTI": 50, "GLDM": 30}},
                              {"name": "Brokerage", "taxable": true, "cash": 300.0, "positions": {"VXUS": 120, "ADBE": 5}}]}
prices.json   : {"VTI": 377.99, "VXUS": 85.43, ...}   (last close for every ticker held + every core fund)
Any ticker that isn't a core fund counts as the VALUE sleeve.
Prints a JSON plan. Never places orders.
"""
import json, argparse

def band(target):
    # big sleeves: +/-5 points; small sleeves: +/-25% of target
    return 0.05 if target >= 0.20 else target * 0.25

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument('--config'); ap.add_argument('--holdings'); ap.add_argument('--prices')
    ap.add_argument('--new-cash', type=float, default=0.0); ap.add_argument('--quarterly', action='store_true')
    a = ap.parse_args()
    cfg = json.load(open(a.config)); H = json.load(open(a.holdings)); P = json.load(open(a.prices))
    sleeves = cfg['sleeves']; min_trade = cfg.get('min_trade', 100)
    fund2sleeve = {s['fund']: k for k, s in sleeves.items() if s['fund']}
    missing = sorted({t for acc in H['accounts'] for t in acc['positions'] if t not in P} |
                     {s['fund'] for s in sleeves.values() if s['fund'] and s['fund'] not in P})
    if missing:
        print(json.dumps({'error': f'missing prices for {missing} - no plan'})); return

    # ---------- where are we ----------
    val = {k: 0.0 for k in sleeves}; names = {}
    cash = sum(acc['cash'] for acc in H['accounts']) + a.new_cash
    for acc in H['accounts']:
        for t, q in acc['positions'].items():
            v = q * P[t]; s = fund2sleeve.get(t, 'VALUE'); val[s] += v
            if s == 'VALUE': names[t] = names.get(t, 0) + v
    invested = sum(val.values()); total = invested + cash
    # Core targets are scaled to the money NOT in the value sleeve, so unused value room simply stays in the core
    core_sum = sum(s['target'] for s in sleeves.values() if s['fund'])
    vw = val['VALUE'] / total if total else 0
    eff = {k: (s['target'] / core_sum * (1 - vw) if s['fund'] else s['target']) for k, s in sleeves.items()}
    rows = []; broken = []
    for k, s in sleeves.items():
        w = val[k] / total if total else 0; d = w - eff[k]; b = band(s['target'])
        if s['fund']:
            status = 'OK' if abs(d) <= b else ('OVER' if d > 0 else 'UNDER')
            if status != 'OK': broken.append(k)
        else:  # value sleeve is hand-picked: never triggers a rebalance
            status = 'OVER CAP' if w > s['target'] + 0.02 else ('ROOM' if w < s['target'] - b else 'OK')
        rows.append(dict(sleeve=k, fund=s['fund'] or 'stocks', value=round(val[k], 2), weight=round(w * 100, 1),
                         target=round(eff[k] * 100, 1), drift_pts=round(d * 100, 1), band_pts=round(b * 100, 1), status=status))
    plan = {'total': round(total, 2), 'cash': round(cash, 2), 'cash_pct': round(cash / total * 100, 1) if total else 0,
            'sleeves': rows, 'broken': broken, 'sells': [], 'buys': [], 'notes': []}
    cap = cfg.get('value_max_per_name', 0.025)
    for t, v in names.items():
        if v / total > cap: plan['notes'].append(f'{t}: {v/total*100:.1f}% of the portfolio, above the {cap*100:.1f}% per-name cap (flag only)')

    # ---------- what to do ----------
    mode = 'rebalance' if (broken or a.quarterly) else ('new_cash' if cash >= min_trade else 'nothing')
    plan['mode'] = mode
    core = [k for k, s in sleeves.items() if s['fund']]
    gap = {k: eff[k] * total - val[k] for k in core}  # + = needs buying
    if mode == 'nothing':
        plan['notes'].append('All sleeves inside their bands. Nothing to do.')
    if mode == 'rebalance':
        # sells: over-target sleeves, tax-advantaged accounts first, taxable last (flag it)
        accs = sorted(H['accounts'], key=lambda x: x['taxable'])
        status_of = {r['sleeve']: r['status'] for r in rows}
        for k in core:
            need = -gap[k]
            # sell only what is outside its band (or, on the quarterly run, more than 1% of the portfolio off)
            if status_of[k] != 'OVER' and not (a.quarterly and need > 0.01 * total): continue
            if need < min_trade: continue
            f = sleeves[k]['fund']
            for acc in accs:
                q = acc['positions'].get(f, 0)
                if q <= 0 or need < min_trade: continue
                amt = min(q * P[f], need); qty = round(amt / P[f], 3)
                plan['sells'].append(dict(account=acc['name'], symbol=f, qty=qty, approx=round(qty * P[f], 2),
                                          reason=f'{k} over target', tax_flag=bool(acc['taxable'])))
                acc['cash'] += qty * P[f]; need -= qty * P[f]
        # with no sells needed (only UNDER sleeves), new cash and idle cash fill the gaps
    if mode in ('rebalance', 'new_cash'):
        pool = [dict(name=acc['name'], taxable=acc['taxable'], cash=acc['cash']) for acc in H['accounts']]
        if a.new_cash: pool.append(dict(name='NEW CASH (pick the account)', taxable=None, cash=a.new_cash))
        # most underweight first
        for k in sorted(core, key=lambda k: -gap[k] / eff[k]):
            need = gap[k]; f = sleeves[k]['fund']
            for acc in sorted(pool, key=lambda x: (x['taxable'] is not False, -x['cash'])):
                if need < min_trade: break
                spend = min(acc['cash'] - 5, need)
                if spend < min_trade: continue
                qty = int(spend // P[f])  # whole shares; fractional if your broker allows
                if qty < 1: continue
                plan['buys'].append(dict(account=acc['name'], symbol=f, qty=qty, approx=round(qty * P[f], 2), reason=f'{k} under target'))
                acc['cash'] -= qty * P[f]; need -= qty * P[f]
        vgap = sleeves['VALUE']['target'] * total - val['VALUE']
        if vgap > min_trade:
            plan['notes'].append(f'Value sleeve has room for about {vgap:,.0f}. Use the Monday screen; starters of about '
                                 f'{min(vgap, cap*total):,.0f} each. Never auto-filled by the engine.')
    if any(s['tax_flag'] for s in plan['sells']):
        plan['notes'].append('Some sells are in taxable accounts: check gains, holding period and wash-sale timing first, '
                             'or fund the gap with new cash instead.')
    print(json.dumps(plan, indent=1))

if __name__ == '__main__':
    main()
```
</details>

<details>
<summary><code>config.json</code> (Classic defaults)</summary>

```json
{"sleeves": {"US": {"fund": "VTI", "target": 0.36}, "INTL": {"fund": "VXUS", "target": 0.27},
             "GOLD": {"fund": "GLDM", "target": 0.09}, "TBILLS": {"fund": "SGOV", "target": 0.09},
             "CLO": {"fund": "JAAA", "target": 0.09}, "VALUE": {"fund": null, "target": 0.10}},
 "value_max_per_name": 0.025, "min_trade": 100}
```
</details>

</details>

<details>
<summary><b>The fine print</b></summary>

<a id="the-fine-print"></a>

*Short version: this is a free, do-it-yourself template. You run it, you decide, you own the results.*

- **Not financial advice.** This guide and everything the agent produces are for **educational and informational purposes only**. They are not investment, financial, tax, or legal advice, and not a recommendation to buy or sell any security. The funds and tickers named are examples for a backtest and a screen, not recommendations.
- **Not an adviser.** The author is not a registered investment adviser, broker-dealer, tax adviser, or financial planner, and doesn't know your finances.
- **You decide.** You configure the agent and place every order yourself. You are solely responsible for your investments and their results.
- **Taxes are yours.** The agent only *flags* possible tax issues (gains, holding periods, wash sales). Check with a tax professional.
- **Past performance ≠ future results.** The numbers above are a **hypothetical backtest** with known limits (see above). Real investing adds fees, taxes, timing and human error.
- **AI makes mistakes.** Agents can misread a screenshot, use a stale price, or simply be wrong. **Check every number before you trade.**
- **Risk of loss.** All investments can lose value, including gold and bond funds. Only invest money you can leave alone for years.
- **No warranty.** Provided "as is", without warranty of any kind. The author is not liable for any loss or damage from using it.
- **Not affiliated.** Not affiliated with, endorsed by, or sponsored by Anthropic (Claude), Interactive Brokers, or any fund issuer. Product names are trademarks of their owners.
- **Keep it private.** Never share account numbers, passwords, or uncropped screenshots of your accounts with anyone, including whoever sent you this guide.

By using this guide, you accept these terms.

</details>

---

*Make it yours: rename the ship, trim the watchlist, pick an email vibe. Then let the bands do the steering.*
