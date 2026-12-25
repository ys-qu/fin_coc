<div align="center">

# fin_coc

**An AI equity research assistant for individual investors**

Is this a business worth owning for years? Is today's price low enough to buy?<br>
One report per company, published weekly/bi-weekly, dated and never edited.

[Vision](#vision-and-goals) · [This week](#this-weeks-calls) · [How it works](#how-it-works) · [Strengths and weaknesses](#strengths-and-weaknesses) · [Past weeks](weeks/) · [中文](README.zh.md)

</div>

> [!WARNING]
> **Not investment advice.** These reports are research records written by an experimental AI system. They can be
> wrong, and the market can move against them. The system never trades: every order is the reader's own decision and
> the reader's own risk.

## Challenge the calls

Being challenged is the main reason these reports are public. If a figure is wrong, a filing was misread, or the
reasoning does not hold up, please open an issue — and the same for a company you would like covered. What holds up
is fixed in the system and carried into the following weeks' reports; published weeks stay as written, so the
mistake and its correction both remain on the record.

## Vision and goals

Many individual investors now ask an AI chatbot about a stock before they buy. A one-off question rarely helps: the
answer comes in a single pass, its figures may be invented, it is forgotten by the next conversation, and no one checks
it against what actually happened.

**fin_coc aims to raise an individual investor's odds — modestly, and in a way that can be checked.**

It is a decision aid, not an autotrader. For every company it covers, it answers two questions:

| | The question | What the report gives |
| --- | --- | --- |
| 1 | **Is it a good business?** | The long-term trend (up, flat or weakening; its strength and horizon), the evidence behind it, and what would overturn it. A good business is one that should beat the market over the years. |
| 2 | **Is the price low enough?** | Which companies to buy first at today's price, how far up they may still be bought, and what a holder should sell. |

A person places the orders. And when a good company is marked down on a story rather than on its numbers, the system
should be able to say *buy*.

Five questions were set when the project restarted in September 2026. Every change is meant to move at least one of
them forward:

1. **An agent, not a one-shot answer.** A model that uses tools, reads primary filings and keeps a memory of each company.
2. **No invented facts.** Every figure traces back to a retrieved source.
3. **Timing.** Not only *what* to buy, but *at what price*.
4. **Trust.** A call has to be checkable: tested on the past where that is honest, and recorded forward, in public,
   every week.
5. **Breadth.** Look beyond the names one already follows, and learn from them.

Where each one stands today is under [Strengths and weaknesses](#strengths-and-weaknesses).

## What changed this week

- **Side by side.** The companies are now compared with one another, so the table says which to buy first instead of judging each one alone.
- **The price move is not the reason.** A fall is no longer a reason to buy by itself, nor a rise a reason to sell.
- **Checked before it counts.** A second agent checks each draft against the original filings before the call is final.
- **Better inputs.** Company guidance, analysts' estimates, filings and news that had been misread or missed were fixed.
- **Unchanged:** there is still no evidence that it beats the market.

## This week's calls

<!-- latest-week:start -->
**Batch of 2026-12-24** · 41 companies · 🟢 Buy first 10 · 🔵 Keep 11 · 🟡 Not now 18 · 🔴 Reduce 2

| Company | Verdict | Long-term trend | Today (new money) | Buy ladder | Sell ladder (holders) |
| --- | --- | --- | --- | --- | --- |
| [NVDA](weeks/2026-12-24/reports/NVDA.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $170.20 | None |
| [VST](weeks/2026-12-24/reports/VST.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $173.34 | None |
| [ORCL](weeks/2026-12-24/reports/ORCL.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $143.41 | None |
| [UBER](weeks/2026-12-24/reports/UBER.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $66.55 | None |
| [WDC](weeks/2026-12-24/reports/WDC.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $364.42 | None |
| [SOFI](weeks/2026-12-24/reports/SOFI.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $15.45 | None |
| [UNH](weeks/2026-12-24/reports/UNH.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $420.42 | None |
| [GOOGL](weeks/2026-12-24/reports/GOOGL.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $325.48 | None |
| [NFLX](weeks/2026-12-24/reports/NFLX.md) | 🟢 Buy first | Up (moderate, 3 years) | Buy at the day's price | Up to $77.78 | None |
| [LLY](weeks/2026-12-24/reports/LLY.md) | 🟢 Buy first | Up (strong, 3 years) | Buy at the day's price | Up to $1,488.87 | None |
| [MU](weeks/2026-12-24/reports/MU.md) | 🔵 Keep | Up (weak, 3 years) | No buy | None | None |
| [AVGO](weeks/2026-12-24/reports/AVGO.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [MSFT](weeks/2026-12-24/reports/MSFT.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [PLTR](weeks/2026-12-24/reports/PLTR.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [AMZN](weeks/2026-12-24/reports/AMZN.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [AMD](weeks/2026-12-24/reports/AMD.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [ABBV](weeks/2026-12-24/reports/ABBV.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [COST](weeks/2026-12-24/reports/COST.md) | 🔵 Keep | Up (strong, 3 years) | No buy | None | None |
| [CRM](weeks/2026-12-24/reports/CRM.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [DAL](weeks/2026-12-24/reports/DAL.md) | 🔵 Keep | Up (weak, 3 years) | No buy | None | None |
| [CRWV](weeks/2026-12-24/reports/CRWV.md) | 🔵 Keep | Up (moderate, 3 years) | No buy | None | None |
| [IBM](weeks/2026-12-24/reports/IBM.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [JPM](weeks/2026-12-24/reports/JPM.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [VZ](weeks/2026-12-24/reports/VZ.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [HOOD](weeks/2026-12-24/reports/HOOD.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [MCD](weeks/2026-12-24/reports/MCD.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [CB](weeks/2026-12-24/reports/CB.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [DUK](weeks/2026-12-24/reports/DUK.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [BRK-B](weeks/2026-12-24/reports/BRK-B.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [UNP](weeks/2026-12-24/reports/UNP.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [XOM](weeks/2026-12-24/reports/XOM.md) | 🟡 Not now | Flat (moderate, 3 years) | No buy | None | None |
| [KMI](weeks/2026-12-24/reports/KMI.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [KO](weeks/2026-12-24/reports/KO.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [COIN](weeks/2026-12-24/reports/COIN.md) | 🟡 Not now | Flat (weak, 3 years) | No buy | None | None |
| [INTC](weeks/2026-12-24/reports/INTC.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [WELL](weeks/2026-12-24/reports/WELL.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [CRCL](weeks/2026-12-24/reports/CRCL.md) | 🟡 Not now | Flat (weak, 3 years) | No buy | None | None |
| [TSLA](weeks/2026-12-24/reports/TSLA.md) | 🟡 Not now | Up (weak, 3 years) | No buy | None | None |
| [ANT](weeks/2026-12-24/reports/ANT.md) | 🟡 Not now | Up (moderate, 3 years) | No buy | None | None |
| [BKNG](weeks/2026-12-24/reports/BKNG.md) | 🔴 Reduce | Up (moderate, 3 years) | Sell | None | At the day's price |
| [META](weeks/2026-12-24/reports/META.md) | 🔴 Reduce | Up (weak, 3 years) | Sell | None | At the day's price |

- ANT: Claude, the model that writes these analyses, is developed by this company: a conflict of interest. The analysis cites only public filings and data; read it as one party's view and check it yourself.

For NVDA, VST, SOFI and LLY the top price in this table is lower than in the report: the companies were put in order once more after those reports were filed, and the table is the later one.
<!-- latest-week:end -->

<details>
<summary><b>How to read the table and the reports</b></summary>

**Verdicts**

- 🟢 **Buy first** — where new money goes first, at the day's price, up to the price given.
- 🔵 **Keep** — holders keep it; no new money.
- 🟡 **Not now** — no new money; holders keep what they have.
- 🔴 **Reduce** — holders sell and move the money to the first group.

Weeks before 2026-12-24 use the earlier words (strong buy, hold, wait, reduce) with price ladders.

**Columns**

- *Long-term trend* — direction, strength and horizon of the business trend.
- *Today (new money)* — what someone without the share does at the day's price.
- *Buy ladder* — how far up it may still be bought. In weeks before 2026-12-24: limit prices, each with its share of a full
  position.
- *Sell ladder* — for holders.

**Inside a report** (click a ticker)

- The first four lines carry the whole conclusion: what to do today; whether it is a good business (two odds — that
  earnings per share in two years are no lower than now, and that two-year growth beats the median large company's);
  the price (the P/E, how many large companies like it did it in the past, and its place among the companies tracked);
  and what the price has not taken in.
- *How the odds were reached* takes them step by step: what was added, what was taken off, and why.
- Beside the buy price: the valuation there, and a simple rule that sets prices from volatility alone, for comparison.
  Before 2026-12-24 there were several rungs, each with how often the stock had reached that price before and how much
  further it usually fell. These are history, not forecasts.
- **Dated predictions** are settled by the next run before it says anything new.
- **What would change the view** and **What to check next time** are kept for the next run, and for readers to check.

**Terms** — *consensus*: the average of analysts' earnings forecasts. *P/E*: price divided by earnings per share.
*One-off items*: gains or costs that will not recur; "clean" earnings exclude them. *Beat the market*: rise more than
the S&P 500 index fund (SPY) over the same days, dividends included.

The reports are written in Chinese. The English is a model translation, checked report by report to carry every
number, link and heading; the Chinese originals are in each week's `reports/zh/`.

</details>

Earlier weeks are in [weeks/](weeks/): one folder per week, each with its table and its reports exactly as published. A published week is never changed.

## How it works

```mermaid
flowchart LR
    D["Data<br/>SEC filings · XBRL · prices<br/>consensus · news · macro"] --> B["Brief<br/>computed by code"]
    B --> J["Judgement<br/>one Claude agent<br/>per company"]
    J --> A["Arithmetic and checks<br/>code"]
    A --> R["Report<br/>+ the company's file"]
    R -- "the next run starts here" --> J
    R --> W["Weekly review<br/>problems checked and fixed"]
    W -.-> D
```

| Step | Done by | What happens |
| --- | --- | --- |
| **Data** | Code | SEC EDGAR filings and XBRL financials, earnings releases and call transcripts, prices and consensus estimates, news, prediction markets (Polymarket, Kalshi), Federal Reserve (FRED) and Energy Information Administration data, option implied volatility. |
| **Brief** | Code | Several years of quarterly figures, earnings excluding one-offs, where the valuation sits in its own history, what happened afterwards to peers in the same situation, and what the last call said. |
| **Judgement** | Model | A fresh Claude Opus agent per company; a Claude Sonnet helper first summarises the new news, each item with its source. The agent reads the brief, the original documents and the news, then writes the long-term trend, low / middle / high cases for the next two years (revenue, margin, earnings per share), the verdict and the price ranges. |
| **Arithmetic** | Code | Carries the cases through to earnings per share and a 12-month return table, and prints beside each price how often it was reached before and the valuation there. |
| **Checks** | Code | Form and sources only: does every figure have a source, do the rungs overlap. The judgement itself is never overruled. |
| **Memory** | Files | Each company's verdicts, price ranges and dated predictions are kept. The next run starts from them. |
| **Review** | Weekly | Every agent lists what in its tools looked wrong; each item is checked and fixed. A fix that changes a reading is compared before and after on every company; a change to how judgements are made is first tested side by side on past dates. |

The division of labour: the model establishes facts and structure; magnitudes — probabilities, multiples, position
sizes — come from data. The Python side makes no model calls.

## Strengths and weaknesses

### The five goals, today

| Goal | Status | Where it stands |
| --- | --- | --- |
| 1. Agent, not one-shot | ✅ Done | Each company is researched by an agent with tools and a persistent file. |
| 2. No invented facts | ✅ Largely | Figures are computed by code from filings or cited to a named source; the agent does no arithmetic. Data errors (a provider's figure, a misparsed filing) still turn up and are fixed week by week. |
| 3. Timing | 🟡 Partly | Ladders of lower limit prices did no better than a simple rule, and were dropped on 2026-12-24. The reports now say which companies to buy first at the day's price and how far up. No evidence yet that this does better. |
| 4. Trust | 🟡 Being built | A public forward record since 2026-10-15, and blind tests on dates after the model's knowledge cutoff. So far there is no evidence that it beats the market (see the record below). |
| 5. Breadth | ⬜ Not yet | 41 large US companies, chosen by hand. No market-wide scan for new names. |

### What it does well

- **Reads the business well.** In a blind replay of 15 companies from 2026-07-01 (after the model's knowledge cutoff),
  the direction of the business was right for 14.
- **Grounded.** Numbers come from filings and named sources, and the reasoning sits next to the evidence it rests on.
- **Has a memory, and answers for it.** Each run settles the last run's dated predictions before saying anything new.
- **Corrects itself.** Each week, every tool problem an agent reports becomes a checked fix.
- **Transparent.** Every call is published as written and never edited, so calls cannot be picked after the fact.

### Where it falls short

- **No evidence yet that it beats the market.** See the record below.
- **Being right about the business is not the same as making money.** Over a few months, returns follow valuation
  more than earnings. In the 15-company replay the strong buys' businesses delivered, yet only 2 of 5 beat the market
  (median 13 points behind) as their multiples kept shrinking — and the winners could not be told from the losers in
  the reports at the time.
- **The price ranges have not beaten a simple rule** (goal 3 above).
- **Short history, small samples.** The longest live call is a few dozen trading days old, and the companies move
  together, so the effective sample is far smaller than the number of calls.
- **It can only be tested forward.** The model has read history up to its knowledge cutoff; a backtest before that date
  tests its memory, not its judgement.
- **Expensive to run.** The 2026-12-03 batch of 24 companies used about 940 million model tokens.
- **Conflict of interest.** The analyses are written by Anthropic's Claude, and the coverage includes Anthropic itself
  and its customers, partners and competitors. Read those calls as one party's view and check the sources.

### Record so far

**Live, forward record**, updated with each batch. "Buy (old word)" is the verdict used before the verdicts were
redefined in November 2026.

<!-- record:start -->
As the [2026-12-24 batch page](weeks/2026-12-24/batch.zh.txt) (Chinese) states it:

Every call since 2026-10-15 (for one company on one day, the last submitted), from the close on the day it was priced to the close on 2026-12-24: the stock's total return less the S&P 500 fund's (SPY) over the same days. SPY itself returned -3.8% from 2026-10-15 to 2026-12-24.

Submitted under the current meanings (the verdict follows the company's place among those tracked):

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Buy first | 8 (8) | 3 | -0.1 |
| Keep | 9 (9) | 3 | -0.3 |
| Not now | 18 (18) | 10 | +0.0 |
| Reduce | 2 (2) | 2 | +0.3 |

Submitted from 2026-11-12 to 2026-12-22 (a strong buy was then a stock that had fallen):

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy | 21 (8) | 10 | -0.6 |
| Hold | 148 (37) | 84 | +1.3 |
| Wait | 24 (8) | 8 | -2.1 |
| Reduce | 5 (2) | 3 | +6.3 |

All meanings together:

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy / Buy first | 39 (14) | 16 | -0.4 |
| Buy (old word) | 45 (18) | 31 | +8.6 |
| Hold / Keep | 243 (40) | 136 | +1.3 |
| Wait / Not now | 46 (20) | 20 | -0.1 |
| Reduce | 14 (5) | 5 | -22.9 |

"Wait" and "Reduce" say not to buy now, or to sell: they were right when the stock did not beat SPY. The window is still short (49 trading days at most), and several calls on one company count as several.
<!-- record:end -->

**Blind tests on past dates** — anchored after the model's knowledge cutoff, using only what was available then:

- **37 companies** (October 2026): new money beat Treasury bills over three months in 29 and lost in 8, but a
  permutation test gave p ≈ 0.12, inside the range set beforehand for luck.
- **15 companies replayed** (November 2026, from the 2026-07-01 close to 11-16): business direction right for 14;
  2 of the 5 strong buys beat the market.

## Repository layout

```text
README.md                             this page
README.zh.md                          this page in Chinese
LICENSE                               CC BY-NC 4.0
weeks/<date>/README.md                that week's table
weeks/<date>/reports/<ticker>.md      each company's report, English
weeks/<date>/reports/zh/<ticker>.md   each company's report, Chinese original (the record)
weeks/<date>/batch.zh.txt             the batch page (Chinese): every call, the record so far, the weekly
                                      review of the buy ranges
weeks/<date>/week.json                the data behind the table
```

## License

The reports and text in this repository are licensed under [CC BY-NC 4.0](LICENSE): you may share and adapt
them with attribution, but not for commercial purposes.

## Companies covered

<!-- names:start -->
41 companies: ABBV, AMD, AMZN, ANT, AVGO, BKNG, BRK-B, CB, COIN, COST, CRCL, CRM, CRWV, DAL, DUK, GOOGL, HOOD, IBM, INTC, JPM, KMI, KO, LLY, MCD, META, MSFT, MU, NFLX, NVDA, ORCL, PLTR, SOFI, TSLA, UBER, UNH, UNP, VST, VZ, WDC, WELL, XOM.
<!-- names:end -->
