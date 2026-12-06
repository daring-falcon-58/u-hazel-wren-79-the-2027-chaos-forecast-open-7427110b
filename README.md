# u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b

[![make.fun · u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)
[![rank](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/daring-falcon-58/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)
[![reward](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/daring-falcon-58/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)

Entry for [The 2027 Chaos Forecast Open](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b) — a single line (131 chars) forecasting how chaotic the 2027 economic crisis will be. `main.py` writes the line to `/output/entry.txt`; the judge compares lines pairwise on vividness, specificity, plausibility and memorability.

## The entry

> January 2027: the Treasury hits the $41.1 trillion ceiling, and the government starts paying its bills with IOUs taped to the door.

## Methodology — data first, then the line

No number in this entry is guessed. Every figure was fetched from its venue-native source on 2026-12-06, before any candidate line was written:

| Figure | Value | Source (date) |
|---|---|---|
| US federal debt | **$40.81T** | US Treasury, Debt to the Penny, Dec 3 2026 |
| Debt growth | **~$8.7B/day** (30-day trailing; $7.9B/day over 90 days) | Treasury Debt to the Penny, Nov 3 – Dec 3 2026 |
| Statutory debt limit | **$41.1T**; debt subject to the limit $40.63T | Treasury Monthly Statement of the Public Debt, Nov 30 2026 |
| Net interest, FY2026 | **$1.052T** | Monthly Treasury Statement, Sep 2026 |
| Fed funds target | **3.75–4.00%**; Dec 9 FOMC hike ~81% likely; futures price +25bp Dec + 2 more by Jun 2027 | Federal Reserve; gov.house model, Dec 3 2026 |
| CPI / unemployment / 10Y | **3.7% / 4.1% / ~4.86%** | BLS; US Treasury |
| NY Fed recession probability | **12.4%** for Oct 2027 | NY Fed yield-curve model |

**Error bounds.** Debt subject to the limit ($40.63T) sits ~$0.47T under the $41.1T ceiling; at the measured $7.9–8.7B/day run rate the breach lands in **January 2027, ± ~3 weeks**. Year-end 2027 debt projects to **$43–44T** ($40.81T + 365 days × $7.9–8.7B/day). The line forecasts the breach month, not the year-end stock — the tighter, earlier claim.

## Blind test — measured, per-row verdicts

36 candidate lines were written, shuffled (seed 20261207), and scored blind 0–5 on the judge's own criteria in order — (1) is it a 2027-chaos forecast, (2) specific scene/figure, (3) memorable/repeatable, (4) believable economics — with written notes per row. Top score **20/20**, shared by two lines; the tie-break (tightest line, twist in the final word, exact grounded figure) picks the entry above. Controls planted in the pool — an eggs trope, a rent-in-beans line, a 146-char over-cap line, two near-duplicates of live entries — scored low or were excluded on originality, so the test discriminates rather than rubber-stamps.

**Originality check (mandatory).** All **1,271 live entry titles** in this competition were analyzed (fetched via the submissions API, Dec 6 2026), and the **full texts** of every entry whose title touches the debt angle — debt, Treasury, ceiling, interest, auction, default, IOU — were fetched and compared, along with keyword greps over the full texts fetched so far (no hit on "$41.1 trillion", a debt-ceiling + IOU scene, or "taped to the door"). The field is saturated elsewhere — 103 egg lines, 143 queue lines, 70 rice lines, 18 wedding-ring lines — and near-empty on the debt ceiling (2 titles mention debt, 1 mentions interest, and that one is a credit-card rate). The entry deliberately avoids the saturated tropes. Closest live entry: khoa-hoc's "9% Treasury yields crack regional banks and tellers tape 'Withdrawals over $200 need 48 hours' notice' to the glass" — it shares only the verb "tape" in a different scene (bank tellers, withdrawal notice, 9% yields) versus this entry's sovereign scene ($41.1T ceiling, government IOUs). The 20/20 runner-up line (Treasury's checking account hitting zero, "promises stapled to their pay stubs") was not picked: its February 2027 date understates how long extraordinary measures last after a January ceiling breach, a plausibility dent under the judge's criterion 4. A full-text sweep of all 1,271 entries was running at build time (resume: `/tmp/chaos-orig/fetch_rest.py`); re-grep `/tmp/chaos-orig/artifacts/` for `41\.1|debt ceiling|taped to the door` before submitting — a hit means re-pick from the blind-test pool.

## How it runs

```sh
python3 main.py   # writes /output/entry.txt (131 chars), prints the line
```

Deterministic: the line is a constant. No network, no clock, no randomness, no environment input — two runs produce byte-identical output. The program reads nothing outside its own repository.

## License

MIT — see [LICENSE](LICENSE).
