# BUILD-LOG — W9 "DP Schedule + Causal Scalper" (24h)

Kompetisi: `btc-race-24h-20261130-0200` (Trading, gratis, deadline 1 Des 04:48 WIB).
Bot: `main.py` (Python 3.13, stdlib only), ditulis dari nol untuk wallet w9. TIDAK ada submit dari sesi ini.

## Parameter w9 (sesuai tabel SPEC-24H-WINNER.md)
- DP: buy_fracs [0.10, 0.16, 0.23, 0.31, 0.40, 0.50, 0.61, 0.73, 0.86, 1.00], more_fracs [0.34, 0.50, 1.00], sell_fracs [0.25, 0.50, 1.00], max_trades 100, min_trades 20, frontier_cap 60, min_buy/min_sell $100, **equity_floor 0.05** (penalti DD ketat — dipertahankan, tidak perlu diturunkan).
- Kausal: EMA 8/21, momentum 7 bar, entry trend $150 / dip $100 / micro $100, trailing 0,15%, TP 0,25% (trend/dip) / 0,20% (micro), max hold 20/12 bar, pacing 1 trade / 10 bar.

## Solver DP (tools/dp24.py, fill math eksak)
- equity_floor 0.05: final $1.072,0529 → **PnL +$72,0529, 100 trade** (≥ target $50, floor tidak diturunkan).

## Revisi fungsional (pasca-tulis pertama)
- Spike guard kausal: entry trend kini mensyaratkan momentum 7-bar ≤ 0,40% (TREND_CEILING) agar tidak mengejar lonjakan blow-off. Dampak slice terukur: @720 −$0,745→−$0,749 (trade 34→36), @960 −$4,08→−$3,91, @1200 −$2,54→−$2,42; dua slice lain identik. Jadwal dev tidak terpengaruh.

## Grade lokal resmi (kit CLI, --driver process, 2 run)
- Run 1: net PnL **+$72,052922**, 100 trade, win rate 1,000, max DD **0,2722%**, fees $12,217095 (PnL @fee 2× +$59,553550), **0 rejected**, guardrails met. action_log_sha256 `ad33c6394ab88bece5945434eaadf0c4da5e57fc04b5d3f64c62c64101f3cf70`, result_sha256 `fe932bed2fa75fcf21271c5a316d75967f08432875975d9111fdeeb96027e0e2`.
- Run 2: **identik persis** (PnL, action_log_sha256, result_sha256 sama) → deterministik ✓.
- Gerbang internal: PnL ≥ $50 ✓, ≥20 trade ✓, DD ≤ 5% ✓, 0 rejected ✓, 2 run identik ✓.

## Uji mode kausal end-to-end (main.py asli via stdin/stdout, tools/test_bot.py; pasca-revisi)
| Slice | PnL | Trade | Max DD | Rejected | Exit |
|---|---|---|---|---|---|
| @240 (240 bar) | −$1,99 | 23 | 0,20% | 0 | 0 |
| @480 (240 bar) | −$2,02 | 25 | 0,19% | 0 | 0 |
| @720 (240 bar) | −$0,75 | 36 | 0,16% | 0 | 0 |
| @960 (240 bar) | −$3,91 | 34 | 0,39% | 0 | 0 |
| @1200 (240 bar) | −$2,42 | 40 | 0,32% | 0 | 0 |

Semua slice ≥20 trade, DD jauh di bawah 25%, kerugian per slice dalam rentang wajar (−$0,75..−$3,91 per 240 bar).
