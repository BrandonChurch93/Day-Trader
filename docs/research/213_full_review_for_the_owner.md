# 213. Full review for the owner: what was tested, what was found, what is worth anything

Written 2026-12-03 about 1:00 PM MT by the lead agent, at the owner's request ("pause all work ... review everything that we found and if there is anything potentially successful there"). Every figure is taken from the result pages, the scorecard ([doc 95](95_where_we_stand_after_32_tests.md)), the status page and the trial ledger; nothing was run or rescored to write this. Labels: MEASURED is from our own runs, STATED is from a plan or an outside source, INFERENCE is a reading, UNKNOWN is not measured.

## Short answer

- No. Nothing found so far lets an AI make reliable money on its own, and nothing found makes money fast on a small account.
- MEASURED: 46 scored trading tests, 4 counted passes. The two passes a small US account can place today are worth about $15 and $7 a year on $500 on past dates ([doc 149](149_what_the_passes_are_worth.md)).
- MEASURED: an AI making the trading calls was tested 9 times and has no counted pass.
- MEASURED: four deep dives outside trading (betting, agent jobs, stores, bounties, prizes) found no route where an unattended agent is paid, and the one route we could test offline came in below its mark (1 of 8, [doc 212](212_proof_test_stage_a_result.md)).
- No real money was used at any point. No account was opened.
- What is still open is five pretend-money forward tests. None of them can give a verdict within days, and the odds that any of them turns into fast money are low on the evidence so far.

## What was done

- MEASURED: ledger rows numbered to 243, research pages numbered to 212 before this one, idea rounds numbered to 74, queue items numbered to 156, and 33 trader cards, 17 of them forward practice cards (E01 to E17).
- MEASURED: 46 scored tests across eight families ([scorecard](95_where_we_stand_after_32_tests.md)).
- Built and reusable: the replay rig with held-back data, the time machine (an AI trades a past month with no knowledge of what follows), the practice desk, the dashboard, and a forecasting bot that is built and audited but never switched on.

| Family | Tested | Counted passes |
|---|---:|---:|
| Momentum and trend rules | 10 | 1 |
| AI makes the calls | 9 | 0 |
| Forced flow on a known date | 10 | 2 |
| Chart patterns | 6 | 0 |
| Carry | 2 | 0 |
| Calendar | 2 | 0 |
| Events | 6 | 1 |
| Copy-trading | 1 | 0 |
| Total | 46 | 4 |

## The four passes and what each is worth

- [Replay 25](69_replay_25_treasury_month_end.md), hold the long Treasury fund TLT for the last three sessions of each month. MEASURED: 9 of 9 marks, +0.2562% a window over 130 windows, t 2.36. On $500 that is about $15 a year before tax. Partial 2026 lost 5.50%.
- [Replay 48](103_replay_48_muni_cef_january.md), buy the five worst muni closed-end funds at the last December close and sell at the last January close. MEASURED: 7 of 7 marks, +1.39% a turn over 10 yearly turns, 8 of 10 positive. On $500 that is about $7 a year. Ten turns is thin evidence.
- [Plan 75](181_plan_75_heldback_result.md), a coin trend rule with a stop that only moves up. MEASURED: 4 of 4 marks, +9.04% over 34 months at 75 bp a side, about 3.1% a year. All of the gain came in 2024; 2025 lost 4.6% and 2026 to October lost 3.8%. It lost 3.9% at the harsher cost line, and it was tested on a stand-in price feed, not on a US venue.
- [Replay 20](71_replay_20_upbit_listing_short.md), short a coin after its Upbit listing turns red. MEASURED: 5 of 5 marks, +3.2088% a trade over 139 trades, t 2.839. It is the strongest result of the whole project and a US account cannot place it: it needs Binance.com perpetuals, which exclude US accounts.

INFERENCE: the passes share one shape. Someone is forced to trade on a known date and the rule stands on the other side for a short window. None came from an AI's judgment, and none is fast.

## Near misses

- [Replay 21](97_replay_21_odd_lot_tenders.md), odd-lot tender offers (a company buys back shares at a fixed price and holders of under 100 shares go first). MEASURED: +11.80% mean net a trade, median +4.32%, still +3.50% without the best three. It did not pass because there were only 14 trades from 106 filings in almost eleven years, against a floor of 30, and t was 1.688. The gain per trade is real-looking and large; there are far too few a year to live on or to prove.
- [Plan 76](200_plan_76_heldback_result.md), buy a coin after it falls 5% in one hour and hold a day. MEASURED: 3 of 4 marks at 75 bp a side (+0.36% a trade over 83 trades, but -0.28% without each year's best trade). All four marks were met at 15 bp a side. MEASURED on the same data at 15 bp a side: 2024 made +3.71% a trade, 2025 lost 0.44% and 2026 lost 0.91%, and one coin (SHIB) carried it. It is the closest miss on a rule that trades in days, and it rests on one year and on thinly traded pairs.
- [Replay 60](126_replay_60_special_dividends.md), buy after a special dividend is declared. MEASURED: 6 of 7 marks, +1.96% a trade over 339 trades, but only +0.96% more than the small-stock index over the same days (t 1.23). About half the gain was the market.
- [Replay 23](72_replay_23_ipo_fast_track.md), buy large new listings before index funds must. MEASURED: 7 of 8 marks, +2.64% a trade over 218 trades, but -1.42% on the 42 trades from 2023 on. The edge looks gone.
- [Replay 39](84_replay_39_iwm_pre_holiday.md), hold small stocks the session before a market holiday. MEASURED: 5 of 7 marks, +0.1909% a trade over 102 events, t 1.91 against a mark of 2.0.

## What failed

- MEASURED: rules that read the price chart (trend, momentum, breakouts, dips, peaks) failed on stocks and on coins, on daily, hourly and one-minute bars. The intraday rules on SPY and QQQ could stand a round-trip cost of at most 1.8 bp; the hourly coin rules went 0 for 80.
- MEASURED: the owner's hot-coin method as a fixed rule ([Replay 13](54_replay_13_year_or_method.md)) beat the other coins and still lost 66% to 76% in each of 2022, 2025 and 2026. The dip-buy version lost in 6 of 7 years.
- MEASURED: funding carry lost after US retail fees. Following Congress trailed the S&P 500 by 1.0% a year on 543 buys.
- MEASURED: six more forced-flow ideas on broad US funds failed. INFERENCE: broad, liquid US funds are too closely watched for a small account to find much there.
- STATED by the venues' own fee pages: a small account pays 80 bp a side on Kraken and 120 bp on Gemini. MEASURED on Binance.US order books in two two-hour readings, one at night and one in the US morning: a $250 order cost about 5 bp a side at the median, plus a stated 2 bp fee. Cost is why most fast coin rules die, and Binance.US is the only US venue read where they might not.

## AI as the trader

- MEASURED: six models traded a past month of coin prices in the time machine (TM01). None beat holding Bitcoin or its own random twins. Adding headlines (TM02) helped all six a little and still none beat either yardstick.
- MEASURED: six models set a daily Bitcoin weight (TM03) and picked stock baskets (TM04). None cleared the 90th percentile of shuffled answers.
- MEASURED: Fable 5.2 as a daily hot-coin picker scored in the 98.8th and 96.6th percentile of random twins on two runs and the 84.0th on the third, and all three runs were negative without the month of May ([doc 78](78_time_machine_tm06r_fable_repeat.md)). With six models over eight months the gains sat in April to June and all six lost from July to November ([doc 102](102_time_machine_tm06_six_models.md)).
- MEASURED: an AI reading earnings press releases ([Replay 11](44_replay_11_earnings_reader.md)) beat buying every release on the held-back half but did not beat the 95th percentile of random picks. The edge seen on the design half shrank to about a quarter.
- STATED by a third-party rebuild of public fills ([TradingAgentStack](https://tradingagentstack.com/alpha-arena-results/)): 31 of the 38 real-money AI accounts in the Alpha Arena contests lost money.
- INFERENCE: no AI result held up. Most could not be told apart from luck once costs and a random yardstick were applied. The one that cleared its random yardstick, the hot-coin picker, made its gains in April to June, months that may sit inside the models' memory, lost afterwards and did not repeat on the third run. Reading more data faster did not show up as an edge.
- Not finished: the direct test of the owner's design (cheap scouts feed one senior model, TM07) stopped after week 8 of 20 because its price data came from Coinbase, whose terms bar this use without written consent. The nearest live test is card E17, below, where scouts propose and plain code decides; it has no senior model.

## Outside trading

- [Deep dive 205](205_deep_dive_beyond_trading.md), legal ways for agents to earn outside trading, nine lanes. INFERENCE: no field shows an agent left alone turning a few hundred dollars into reliable income within weeks. MEASURED: Idaho bans retail and online sportsbooks, and the betting platforms checked ban bots.
- [Deep dive 209](209_deep_dive_ways_people_earn_that_an_agent_could_run.md), ways people earn that an agent could run, more than 120 methods. None is a build. MEASURED: the Apify Store lists 116,534 paid tools from 6,370 publishers and 77.4% of them have at most one user in 30 days.
- [Deep dive 210](210_deep_dive_businesses_an_agent_can_build_and_run.md), businesses an agent can build and run, 206 methods in ten lanes. No method came through with evidence that an ordinary newcomer earns from it.
- [Deep dive 211](211_deep_dive_earning_routes_that_are_not_a_store.md), earning routes that are not a store, nine lanes, 161 claims re-checked. No route is proven to pay within weeks with an agent working unattended.
- [Proof test 156](212_proof_test_stage_a_result.md), machine-checked maths proofs for bounties paid in a crypto token. MEASURED: eight blind provers on targets the site had already paid for; 1 of 8 solved, the pass mark was 2, and the one solved was the smallest award of the eight. Stopped.
- Forecasting bot ([doc 207](207_forecasting_bot_entry_facts.md)): built and audited, never switched on. It needs an account in the owner's name, and a bot entering late starts at 0 points in a season that stops opening questions a few weeks before January 1.
- INFERENCE: sites that pay for work either bar bots outright, require a person to stand behind the work, or are already crowded with automated entries.

## What is still running

All five are pretend money on Binance.US public data. Counts are MEASURED at 10:52 AM MT on 2026-12-03.

- Card E17, the live desk (AI scouts propose, plain code decides, beside a random line on the same books). 132 wakes, 33 scans, 69 scout calls, none failed. Its main card is judged at 240 closed pairs and has 27 after five and a half days. INFERENCE from that pace: about six more weeks. The dashboard's running tally, which is not a judging read, has one scout 0.2% a trade ahead of the random line and the other 0.1% behind; two scans earlier both were behind. That is noise at this count.
- Card E14, Plan 76's rule on live order books. 158 wakes and 2 void. One entry so far on the judged arm. It is judged at 60 closed trades or on 2028-11-30, with one cost-only reading after 20 signals.
- Card E12, three frozen dip-buy rules. Judged at 150 trades or on 2027-11-30. Its counts have not been read.
- Card E16, the Plan 75 trend rule. 5 daily wakes, none late or missed, 13 pretend fills of 18 tries. Scored once, not before a year after its first wake.
- Measurement 134, what a small order costs every hour for 30 days. One read after 2026-12-26 7:08 PM MT.
- Dated one-line records: closing quotes for 18 closing funds (December 9, 11 and 15) and the January fund turn (entries December 31, exits January 8 and 29).

## What slowed the work

- Three forward loggers failed on plumbing and had to be rebuilt and re-audited (E13 as E16, E15 as E17, Measurement 133 as 134). The platform also pauses the work machine when idle, which voided a handful of logger wakes until a helper was set to hold it awake.
- The lead agent stopped every logger that read Coinbase data on 2026-11-26 after reading its data terms. That cost the unfinished TM07 study, paused card E06 and closed four short logs (E09, E10, E11 and Measurement 132).
- A good share of the last week went to audits, rebuilds and hourly check-ins and not to new tests. INFERENCE: more speed would not have changed the answer. The 46 tests failed on their results, not for want of more tests, and the last seven idea rounds in a row (68 to 74) produced nothing worth a test.

## Is anything potentially successful

The lead agent's opinion, in order of how much it could matter. None is ready for real money.

- The live desk E17. It is the closest running test of the idea the project started from (AI scouts, with plain code deciding), and it is cheap to leave running. Odds are low: nine AI tests have no counted pass and its early tally is flat.
- The washout rule, Plan 76 and card E14. It is the only rule that trades in days and came close, and Binance.US costs measured in ordinary hours are far under the cost line it failed at. What an order costs in the hour after a 5% fall is UNKNOWN, and that is what E14 measures. Against it: both later years lost even at the low cost line, and signals on the judged arm are rare.
- Odd-lot tenders. The largest gain per trade found, with a plain reason behind it. It is a few trades a year capped at 99 shares, so it is pocket money done by hand, not a system.
- Replay 25, Replay 48 and Plan 75. Real on past dates and too small to matter: single dollars to low tens of dollars a year on $500, about 3% a year at best.
- Replay 20, the Upbit listing short. The strongest edge, closest to the owner's own 2021 method, and not reachable from the US.
- Not tested, and a stated limit: the owner's 2021 method as he traded it (leveraged shorts of small coins, chosen by eye). US-legal venues that allow small-coin shorts are few; MEASURED from venue lists, a US retail account can short about 35 coins across all US routes. The one fixed-rule version tested, shorting hot coins 5% off their peak ([Replay 17](57_replay_17_short_the_peak.md)), lost in 5 of 7 years even at zero cost.

INFERENCE: the experiment's question has a plain answer so far. With public data, a small account and US-legal venues, an AI did not find reliable money, in trading or outside it. The reasons were the same each time: costs eat fast rules, small edges pay small sums, and anything that pays an unattended agent is either barred to bots or already crowded with them.

## The choice now

The hourly research loop was paused at 12:51 PM MT on 2026-12-03 and no new research or test will be started. The five forward tests cannot be paused, only ended, and ending them voids them.

- End everything. The loggers and the helper that holds the machine awake are stopped. The repo stays as the record: every test, plan and result, with the rig and the time machine reusable later.
- Leave the five forward tests running quietly. No research, no hourly check-ins, one health check a day, and one message when a card reaches its count or the cost read is taken on December 26. The helper that holds the machine awake keeps running around the clock.
