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
**Batch of 2026-12-18** · 6 companies · 🟢 Strong buy 2 · 🔵 Hold 4

| Company | Verdict | Long-term trend | Today (new money) | Buy ladder | Sell ladder (holders) |
| --- | --- | --- | --- | --- | --- |
| [MSFT](weeks/2026-12-18/reports/MSFT.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 80% | $440–462 (80%) · $410–428 (20%, bought anyway if not reached by 2027-01-28) | None |
| [NVDA](weeks/2026-12-18/reports/NVDA.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 60% | $138–143 (60%) · $120–126 (25%, bought anyway if not reached by 2027-02-26) · $106–112 (15%, bought anyway if not reached by 2027-02-26) | None |
| [AMD](weeks/2026-12-18/reports/AMD.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 25% | $495–515 (25%) · $440–460 (30%) · $395–415 (25%) · $360–380 (20%) | $680–740 |
| [AVGO](weeks/2026-12-18/reports/AVGO.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 35% | $375–395 (35%) · $340–358 (35%, bought anyway if not reached by 2027-02-12) · $300–322 (30%, bought anyway if not reached by 2027-03-15) | $440–460 (20%) · $490–520 (20%) |
| [LLY](weeks/2026-12-18/reports/LLY.md) | 🔵 Hold | Up (strong, 3 years) | Buy 100% | $1250–1350 | None |
| [MU](weeks/2026-12-18/reports/MU.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 35% | $765–810 (35%) · $620–665 (35%) · $530–575 (30%) | $1050–1150 |

**Batch of 2026-12-17** · 35 companies · 🟢 Strong buy 4 · 🔵 Hold 25 · 🟡 Wait 4 · 🔴 Reduce 2

| Company | Verdict | Long-term trend | Today (new money) | Buy ladder | Sell ladder (holders) |
| --- | --- | --- | --- | --- | --- |
| [UBER](weeks/2026-12-17/reports/UBER.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 70% | $57.5–59.5 (70%) · $51.5–54 (30%, bought anyway if not reached by 2027-02-19) | $82–86 |
| [SOFI](weeks/2026-12-17/reports/SOFI.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 80% | $12.2–12.8 (80%) · $10–10.7 (12%) | None |
| [NFLX](weeks/2026-12-17/reports/NFLX.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 25% | $61–62.2 (25%) · $59–60.5 (30%) · $51.5–58.9 (25%, in force from 2027-01-22, bought anyway if not reached by 2027-01-26) · $47.5–51 (20%, bought anyway if not reached by 2027-04-23) | $88–95 |
| [CRM](weeks/2026-12-17/reports/CRM.md) | 🟢 Strong buy | Up (moderate, 3 years) | Buy 60% | $152–162 (60%) · $136–146 (40%, bought anyway if not reached by 2027-02-26) | $230–245 (25%) · $265–285 (25%) |
| [WDC](weeks/2026-12-17/reports/WDC.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $285–300 (30%) · $250–265 (35%) · $215–235 (35%) | $380–400 (15%) · $600–640 (25%) |
| [WELL](weeks/2026-12-17/reports/WELL.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 60% | $250–256 (60%) · $236–241 (20%) · $220–226 (20%) | $288–296 |
| [VST](weeks/2026-12-17/reports/VST.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $129–136 (50%) · $119–124 (25%, bought anyway if not reached by 2027-01-22) · $110–115 (25%, bought anyway if not reached by 2027-02-26) | None |
| [PLTR](weeks/2026-12-17/reports/PLTR.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $186–196 (50%) · $160–170 (25%) | $240–255 |
| [ORCL](weeks/2026-12-17/reports/ORCL.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 90% | $114–120 (90%) · $98–104 (10%) | $160–170 (25%) · $180–190 (25%) |
| [UNH](weeks/2026-12-17/reports/UNH.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 70% | $340–352 (70%) · $314–326 (15%) · 15% bought at the opening price on 2027-02-12 | $495–515 (25%) · $530–550 (25%) |
| [GOOGL](weeks/2026-12-17/reports/GOOGL.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $266–280 (50%) · $250–262 (25%) · $232–245 (25%) | $345–360 (25%) · $380–395 (25%) |
| [AMZN](weeks/2026-12-17/reports/AMZN.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 85% | $250–262 (85%) · $224–232 (15%, bought anyway if not reached by 2027-02-19) | None |
| [ABBV](weeks/2026-12-17/reports/ABBV.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 67% | $280–292 (67%) · $262–272 (33%, bought anyway if not reached by 2027-01-13) | None |
| [DAL](weeks/2026-12-17/reports/DAL.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 100% | $78–81 | $101–105 |
| [META](weeks/2026-12-17/reports/META.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $605–625 (40%) · $520–545 (30%) · 30% bought at the opening price on 2027-01-28 | $780–810 (25%) · $860–890 (25%) |
| [BKNG](weeks/2026-12-17/reports/BKNG.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 50% | $145–152 (50%) · $132–140 (25%, bought anyway if not reached by 2027-02-25) · $120–131 (25%, in force from 2027-02-25, bought anyway if not reached by 2027-03-31) | $240–260 |
| [CRCL](weeks/2026-12-17/reports/CRCL.md) | 🔵 Hold | Flat (weak, 3 years) | Buy 50% | $43–45 (50%) · $35–38 (25%, bought anyway if not reached by 2027-03-05) · $29–32 (25%) | $62–66 (35%) · $72–76 (35%) · $84–90 (30%) |
| [COST](weeks/2026-12-17/reports/COST.md) | 🔵 Hold | Up (strong, 3 years) | Buy 50% | $1010–1030 (50%) · $965–985 (30%) · $900–920 (20%, bought anyway if not reached by 2027-03-08) | $1240–1270 |
| [JPM](weeks/2026-12-17/reports/JPM.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 60% | $296–306 (60%) · $266–278 (40%, bought anyway if not reached by 2027-04-30) | $370–390 (30%) · $391–415 (30%) |
| [DUK](weeks/2026-12-17/reports/DUK.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 67% | $124–126 (67%) · $119–122 (33%, bought anyway if not reached by 2027-02-09) | $142–146 |
| [MCD](weeks/2026-12-17/reports/MCD.md) | 🔵 Hold | Up (moderate, 3 years) | No buy | $272–278 (35%) · $255–261 (30%) · $238–246 (35%, bought anyway if not reached by 2027-02-26) | $290–296 (30%) · $306–314 (30%) |
| [UNP](weeks/2026-12-17/reports/UNP.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 60% | $274–281 (60%) · $258–266 (40%, bought anyway if not reached by 2027-01-27) | $345–360 |
| [IBM](weeks/2026-12-17/reports/IBM.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 30% | $264–272 (30%) · $238–248 (35%) · $205–218 (35%) | $285–295 (25%) · $305–315 (25%) |
| [BRK-B](weeks/2026-12-17/reports/BRK-B.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 67% | $555–575 (67%) · $520–535 (33%, bought anyway if not reached by 2027-03-01) | None |
| [VZ](weeks/2026-12-17/reports/VZ.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 70% | $48–48.7 (70%) · $45.6–46.3 (15%, bought anyway if not reached by 2027-02-26) · $43.6–44.3 (15%) | $52–53 |
| [CB](weeks/2026-12-17/reports/CB.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 75% | $348–358 (75%) · $330–340 (25%) | $398–410 (30%) · $425–440 (30%) |
| [KMI](weeks/2026-12-17/reports/KMI.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 60% | $31.2–32.2 (60%) · $29.8–30.6 (20%, bought anyway if not reached by 2027-01-22) · $28.6–29.4 (20%) | $37.5–39 (25%) · $40–41.5 (25%) |
| [XOM](weeks/2026-12-17/reports/XOM.md) | 🔵 Hold | Flat (moderate, 3 years) | Buy 66% | $148–155 (66%) · $136–142 (34%, bought anyway if not reached by 2027-02-01) | $184–190 (25%) · $200–208 (25%) |
| [CRWV](weeks/2026-12-17/reports/CRWV.md) | 🔵 Hold | Up (moderate, 3 years) | Buy 60% | $46–52 (60%) · $38–42 (40%, bought anyway if not reached by 2027-02-26) | $68–75 |
| [INTC](weeks/2026-12-17/reports/INTC.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $52–55 (50%) · $45–49 (30%) | None |
| [HOOD](weeks/2026-12-17/reports/HOOD.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $67.5–80 (40%) · $63–67 (30%) · $55–59 (30%) | $96–100 (25%) · $108–114 (25%) |
| [TSLA](weeks/2026-12-17/reports/TSLA.md) | 🟡 Wait | Up (weak, 3 years) | No buy | $335–350 (30%) · $290–315 (35%) | $430–460 (30%) · $461–520 (30%) |
| [KO](weeks/2026-12-17/reports/KO.md) | 🟡 Wait | Up (moderate, 3 years) | No buy | $89–91 (70%) · $84–86 (30%) | $99–101 (20%) · $110–114 (20%) |
| [COIN](weeks/2026-12-17/reports/COIN.md) | 🔴 Reduce | Flat (weak, 3 years) | No buy, sell 50% | $64–72 (25%) · $52–58 (25%) | $85–90 (50%) · $104–112 (25%) |
| [ANT](weeks/2026-12-17/reports/ANT.md) | 🔴 Reduce | Up (moderate, 3 years) | No buy, sell 70% | $84–90 (30%) · $70–76 (30%) | $115–125 (70%) · $140–155 (30%) |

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
As the [2026-12-18 batch page](weeks/2026-12-18/batch.zh.txt) (Chinese) states it:

Every call since 2026-10-15 (for one company on one day, the last submitted), from the close on the day it was priced to the close on 2026-12-18: the stock's total return less the S&P 500 fund's (SPY) over the same days. SPY itself returned -5.8% from 2026-10-15 to 2026-12-18.

Submitted under the current meanings (the long-term trend written first):

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy | 19 (8) | 9 | -1.0 |
| Hold | 144 (37) | 85 | +1.2 |
| Wait | 24 (8) | 8 | -2.0 |
| Reduce | 5 (2) | 2 | -0.3 |

All meanings together:

| Verdict | Calls (companies) | Beat SPY | Median against SPY, points |
| --- | --- | --- | --- |
| Strong buy | 29 (10) | 12 | -1.0 |
| Buy (old word) | 45 (18) | 28 | +6.6 |
| Hold | 230 (40) | 135 | +1.6 |
| Wait | 28 (10) | 10 | -2.0 |
| Reduce | 12 (3) | 2 | -30.9 |

"Wait" and "Reduce" say not to buy now, or to sell: they were right when the stock did not beat SPY. The window is still short (45 trading days at most), and several calls on one company count as several.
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
