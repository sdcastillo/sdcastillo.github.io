# National ActBlue Share Forecast: 50-State Table (Publish Excerpt)

**Sam News Reporter Teleprompts** · Sam Castillo · Oct 24, 2026

*Section:* Follow the Money  
*Topic:* Campaign finance  
*Wire query:* national ActBlue share forecasts 50 states

The Follow the Money 50-state kit finished ActBlue/WinRed conduit splits and 2027–2032 share forecasts for sitting principals in all 50 states. This teleprompt summarizes the **publishable national table** for air: top movers from the documented sample, full Massachusetts context, and an honest gap note when the full rollup CSV is not in the agent store.

**Patterns describe fundraising utilities, not wrongdoing.** Forecast columns are **model extrapolation**, not certainty.

## What the table measures

- Share = ActBlue’s percent of **itemized individual dollars** (FEC bulk `itcont`), matched on conduit **`OTHER_ID = C00401224`**.
- WinRed (`C00694323`) is the Republican-leaning twin; Democrats showing **$0 WinRed** is expected.
- Horizon: **2027 through 2032**. Method: yearly slope = (share_2026 − share_2024) / 2; walk that slope forward; clamp to **[0%, 100%]**.

## Massachusetts context (air this first for local audiences)

Northampton’s House member is **Jim McGovern (MA-02)**. Neal (MA-01) is comparison only.

| Official | 2024 | 2026 | 2027 | 2032 | Slope/yr |
|----------|-----:|-----:|-----:|-----:|---------:|
| McGovern (MA-02) | 58.1% | 63.9% | 66.8% | 81.3% | +2.90 pp |
| Neal (MA-01) | 59.9% | 62.6% | 64.0% | 70.7% | +1.35 pp |
| Warren | 80.1% | 95.1% | 100%* | 100%* | +7.50 pp |
| Markey | 72.6% | 61.0% | 55.2% | 26.2% | −5.80 pp |

\*Clamped. Full year-by-year MA series and dollar columns: `actblue-winred-split.md` / live page section on predictiveinsightsai.com.

**Say on air:** McGovern and Neal sit near a **60/40 ActBlue–direct** split today, with mild upward slopes. Warren is the most ActBlue-routed and hits the **100% cap**. Markey’s **ActBlue dollars rose** into 2026 while his **ActBlue share fell** — say both numbers.

## Top movers in the documented national sample

Printed sample rows from the 50-state kit status note (`midterms2026-50st.md`):

| State | Name | 2024 | 2026 | 2027 | 2032 | Slope/yr |
|-------|------|-----:|-----:|-----:|-----:|---------:|
| NV | Catherine Cortez Masto | 56.6% | 65.6% | 70.1% | 92.7% | **+4.51 pp** |
| NY | Alexandria Ocasio-Cortez | 87.2% | 97.5% | 100%* | 100%* | **+5.16 pp** |
| WI | Tammy Baldwin | 54.7% | 59.7% | 62.2% | 74.9% | +2.53 pp |
| AL | Shomari Figures | 70.0% | 68.4% | 67.6% | 63.6% | −0.8 pp |
| NY | Charles E. Schumer | 93.2% | 88.2% | 85.7% | 73.3% | **−2.49 pp** |

\*Clamped. Among these printed samples, **Cortez Masto** and **AOC** are the clearest upward movers; **Schumer** is the clearest downward mover on share (dollars can still rise). GOP members often show **0% ActBlue** — expected, not a bug.

## Gap note (do not invent)

- Kit status: **50/50 ActBlue forecast done** (2026-10-24); national rollup path `out/national_actblue_forecast.csv` (~538 member rows).
- That full CSV was **missing from the agent store** for this publish pass.
- Public tables use only **documented** shares from `actblue-winred-split.md` and `midterms2026-50st.md`. **No invented dollar figures.**
- Reconstructed excerpt: `media/ftm/national_actblue_forecast.csv` and landingpage `assets/forecast/national_actblue_forecast.csv`.

## Teleprompt close

“Public FEC files show **how** itemized gifts were routed through ActBlue. They do not, by themselves, prove improper influence. The 50-state kit finished the map; today’s public table is the documented excerpt — Massachusetts in full, national sample movers, and a clear note where the full rollup file still needs to be dropped into the store.”

Public page: predictiveinsightsai.com `/washington-dc#actblue-50-state-forecast`.

---

*Teleprompt edition for Saturday, October 24, 2026. Reporting brand: Sam Castillo / Sam News Reporter Teleprompts. Figures from public FEC bulk itcont and project docs only.*
