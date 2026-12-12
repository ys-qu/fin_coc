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
| 2 | **Is the price low enough?** | How much of a full position to buy today, a ladder of lower limit prices for the rest, and sell ranges for those already holding. |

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

## This week's calls

<!-- latest-week:start -->
**Batch of 2026-12-03** · 24 companies · 🟢 Strong buy 4 · 🔵 Hold 14 · 🟡 Wait 5 · 🔴 Reduce 1

| Company | Verdict | Long-term trend | Today (new money) | Buy ladder | Sell ladder (holders) |
| --- | --- | --- | --- | --- | --- |
| [MSFT](weeks/2026-12-03/reports/MSFT.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 90% | $455–470 (90%) · $430–445 (10%, bought anyway if not reached by 2027-01-28) | None |
| [CRM](weeks/2026-12-03/reports/CRM.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 75% | $174–186 (75%) · $160–168 (25%, bought anyway if not reached by 2027-02-26) | $245–260 (25%) · $275–295 (25%) |
| [NFLX](weeks/2026-12-03/reports/NFLX.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 55% | $61–62.2 (25%) · $59–60.5 (30%) · $51.5–58.9 (25%, in force from 2027-01-20, bought anyway if not reached by 2027-01-22) · $47.5–51 (20%) | $88–95 |
| [SOFI](weeks/2026-12-03/reports/SOFI.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 55% | $13–13.6 (55%) · $11.2–11.9 (20%) · $10–10.7 (15%) | None |
| [AMD](weeks/2026-12-03/reports/AMD.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 25% | $480–495 (25%) · $420–440 (30%) · $380–400 (25%) · $330–350 (20%) | $680–740 |
| [WDC](weeks/2026-12-03/reports/WDC.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $285–300 (30%) · $250–265 (35%) · $215–235 (35%) | $380–400 (15%) · $600–640 (25%) |
| [VST](weeks/2026-12-03/reports/VST.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $129–134 (50%) · $119–124 (25%, bought anyway if not reached by 2026-12-18) · $110–115 (25%, bought anyway if not reached by 2027-01-21) | None |
| [PLTR](weeks/2026-12-03/reports/PLTR.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $176–184 (50%) · $155–163 (25%, bought anyway if not reached by 2026-12-18) | $240–255 |
| [AVGO](weeks/2026-12-03/reports/AVGO.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 40% | $336–350 (40%) · $305–330 (30%, in force from 2026-12-10, bought anyway if not reached by 2027-01-15) · $268–295 (30%, bought anyway if not reached by 2027-03-15) | $405–425 (20%) · $450–480 (20%) |
| [AMZN](weeks/2026-12-03/reports/AMZN.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 85% | $250–262 (85%) · $224–232 (15%, bought anyway if not reached by 2027-02-19) | None |
| [MU](weeks/2026-12-03/reports/MU.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 35% | $745–775 (35%) · $620–665 (35%) · $530–575 (30%) | $900–1000 |
| [ORCL](weeks/2026-12-03/reports/ORCL.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $110–116 (50%) · $100–106 (30%) · $88–94 (10%) | $160–170 (25%) · $180–190 (25%) |
| [UNH](weeks/2026-12-03/reports/UNH.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 70% | $352–366 (70%) · $314–326 (15%) · 15% bought at the open on 2027-02-12 | $495–515 (25%) · $530–550 (25%) |
| [META](weeks/2026-12-03/reports/META.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $605–625 (40%) · $520–545 (30%) · 30% bought at that day's opening price on 2027-01-28 | $780–810 (25%) · $860–890 (25%) |
| [GOOGL](weeks/2026-12-03/reports/GOOGL.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $266–280 (50%) · $250–262 (25%) · $232–245 (25%) | $345–360 (25%) · $380–395 (25%) |
| [COST](weeks/2026-12-03/reports/COST.md) | 🔵 Hold | Up (strong, 3 years) | Buy 40% | $1085–1100 (40%) · $1035–1050 (35%, bought anyway if not reached by 2026-12-14) · $975–995 (25%, bought anyway if not reached by 2027-03-08) | $1240–1270 |
| [MCD](weeks/2026-12-03/reports/MCD.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $272–278 (35%) · $255–261 (30%) · $238–246 (35%, bought anyway if not reached by 2027-02-26) | $290–296 (30%) · $306–314 (30%) |
| [CRWV](weeks/2026-12-03/reports/CRWV.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 100% | $50–58 | None |
| [INTC](weeks/2026-12-03/reports/INTC.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $54–57 (50%) · $47–50 (30%) | None |
| [COIN](weeks/2026-12-03/reports/COIN.md) | 🟡 Wait | Flat (weak, 3 years) | No buy | $82–89 (50%) · $66–74 (25%) | None |
| [HOOD](weeks/2026-12-03/reports/HOOD.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $67.5–80 (40%) · $63–67 (30%) · $55–59 (30%) | $96–100 (25%) · $108–114 (25%) |
| [TSLA](weeks/2026-12-03/reports/TSLA.md) | 🟡 Wait | Up (weak, 3 years) | No buy | $335–350 (30%) · $290–315 (35%) | $445–480 (30%) · $481–540 (30%) |
| [KO](weeks/2026-12-03/reports/KO.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $92–93.5 (40%) · $89–91 (30%) | $110–114 |
| [ANT](weeks/2026-12-03/reports/ANT.md) | 🔴 Reduce | Up (moderate, 3 years) | No buy, sell 70% | $84–90 | $115–125 (70%) · $140–155 (30%) |

- ANT: Claude, the model that writes these analyses, is developed by this company: a conflict of interest. The analysis cites only public filings and data; read it as one party's view and check it yourself.
<!-- latest-week:end -->

<details>
<summary><b>How to read the table and the reports</b></summary>

**Verdicts**

- 🟢 **Strong buy** — the price is below the long-term judgement; worth buying more now.
- 🔵 **Hold** — the price roughly reflects the long-term judgement. Holders keep it; new money buys in steps at the
  ranges given.
- 🟡 **Wait** — do not buy now, for a stated reason: wait for a lower price or for a fact to land.
- 🔴 **Reduce** — the price is well above the long-term judgement; holders sell part at the sell range.

**Columns**

- *Long-term trend* — direction, strength and horizon of the business trend.
- *Today (new money)* — the share of a full position that someone without one buys (or sells) at the day's price.
- *Buy ladder* — limit prices for the rest; each rung's percentage is its share of a full position. "Bought anyway if
  not reached by *date*" means that rung is bought on that date even if the price never got there.
- *Sell ladder* — for holders; percentages are shares of the position.

**Inside a report** (click a ticker)

- The first three lines carry the whole conclusion: what to do today; whether it is a good business (two
  probabilities — that earnings per share are higher in two years than now, and that two-year growth beats the median
  large company's); and the price (among peers in the same situation and on the same side of the median price, how
  many did it in the past).
- Beside every rung: how often this stock reached that price before, how much further it usually fell, and the
  valuation there. These are history, not forecasts. The last line compares the ladder with a simple rule that sets
  prices from volatility alone.
- **Dated predictions** are settled by the next run before it says anything new.
- **What would change the view** and **What to check next time** are kept for the next run, and for readers to check.

**Terms** — *consensus*: the average of analysts' earnings forecasts. *P/E*: price divided by earnings per share.
*One-off items*: gains or costs that will not recur; "clean" earnings exclude them. *Beat the market*: rise more than
the S&P 500 index fund (SPY) over the same days, dividends included. *Break-even*: the chance of being right at which
buying does as well as the index fund over a year.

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
| 3. Timing | 🟡 Partly | Every report gives dated buy and sell ladders. But in the runs from 2026-10-14 to 11-13, against rungs of the same depth set from volatility alone, the system's rungs made more 38 times, less 77 times and the same 136 times. |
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
As the [2026-12-03 batch page](weeks/2026-12-03/batch.zh.txt) (Chinese) states it:

Every call since 2026-10-15 (for one company on one day, the last submitted), from the close on the day it was priced to the close on 2026-12-03: the stock's total return less the S&P 500 fund's (SPY) over the same days. SPY itself returned -4.2% from 2026-10-15 to 2026-12-03.

Submitted under the current meanings (the long-term trend written first):

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy | 9 (5) | 2 | -2.1 |
| Hold | 102 (37) | 51 | +0.0 |
| Wait | 15 (7) | 5 | -2.1 |
| Reduce | 2 (1) | 0 | -19.0 |

All meanings together:

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy | 19 (7) | 4 | -3.9 |
| Buy (old word) | 45 (18) | 27 | +3.7 |
| Hold | 188 (40) | 94 | +0.1 |
| Wait | 19 (9) | 7 | -2.1 |
| Reduce | 9 (2) | 0 | -38.0 |

"Wait" and "Reduce" say not to buy now, or to sell: they were right when the stock did not beat SPY. The window is still short (34 trading days at most), and several calls on one company count as several.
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
weeks/<date>/batch.zh.txt             the batch page as written (Chinese): every call, the record so far,
                                      the weekly review of the buy ranges
weeks/<date>/week.json                the data behind the table
```

## License

The reports and text in this repository are licensed under [CC BY-NC 4.0](LICENSE): you may share and adapt
them with attribution, but not for commercial purposes.

## Companies covered

<!-- names:start -->
41 companies: ABBV, AMD, AMZN, ANT, AVGO, BKNG, BRK-B, CB, COIN, COST, CRCL, CRM, CRWV, DAL, DUK, GOOGL, HOOD, IBM, INTC, JPM, KMI, KO, LLY, MCD, META, MSFT, MU, NFLX, NVDA, ORCL, PLTR, SOFI, TSLA, UBER, UNH, UNP, VST, VZ, WDC, WELL, XOM.
<!-- names:end -->
