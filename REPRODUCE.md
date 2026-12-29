# How the results became the paper's tables and figures

This file describes the route from the Collectors' `AllResults.csv` files to the paper's tables and figures. 
The analysis programs are not part of this repository. 
The results they produced are in it, as LaTeX tables in [results/tables](results/tables).

## The path

1. **Per session.** Each session is analysed on its own, using only the sessions listed in [SESSIONS.md](SESSIONS.md). The NULL run of each pair is subtracted from its LIVE run, the pairs for a condition are pooled, and each cell is reported in joules per 1M operations with a 95% interval. A cell is considered converged when that interval is within 10 % of its value.
2. **Joining.** A table that needs results from more than one session takes each cell from one session only. Where a later session replaces a cell (the RISC-V top-ups, for example), the later session supplies it. Nothing else is recalculated, and sessions are never pooled.
3. **Tables and figures.** The paper's LaTeX tables are written from these results, and the figures are plotted from them.

## Where the paper's tables live

| Paper | Experiment | In `results/tables/used/` |
|---|---|---|
| Values behind the per-process figure (`fig:e2_energy`) | Exp 1 | `exp1_per_process/e2_main_table.tex`, and `e2_floor_table.tex` for the fast conditions that process start-up hides |
| `tab:e2b_main` | Exp 2 | `exp2_in_process/e2b_main_table.tex` |
| `tab:e2d_main` | Exp 3 | `exp3_key_establishment/e2d_rows_v3.tex`, with the printed listing in `e2d_compare_12dec_c.txt` |
| `tab:e2c_ratio` | Exp 4 | `exp4_clock_sweep/e2c_ratio_table.tex` |

The tables and figures the paper does not print, from the same sessions, are in `results/tables/unused/` and `results/figures/unused/`. They are collected in [results/supplement.pdf](results/supplement.pdf) (source `results/supplement.tex`) for convenient review if needed. 
The Exp 1 table also exists without the meter-step floor (`unused/exp1_per_process/e2_main_table_no_floor.tex`). The two differ only in the half-widths. 
With the floor, each half-width is the larger of the interval across repeats and the half-width that the meter's 3.6 J step alone would give.

## An example figure: Exp 3, the complete exchange

[`code/E2/e2d_exchange_fig.py`](code/E2/e2d_exchange_fig.py) plots the complete-exchange figure of Exp 3 (`fig:e2d_exchange`). 
It is included as an example of how to create a figure. 
The pooled values are entered into the script, taken from the Exp 3 tables above and from the key-generation values of Exp 2, and `matplotlib` is used to create the figure itself.

```
python3 code/E2/e2d_exchange_fig.py yellow
```

It writes `e2d_exchange_yellow.png` and `.pdf`. 
The top panel shows the energy of 1M complete exchanges on a log axis, one marker per board. 
The bottom panel, beneath it, shows each operation's share of the energy of an exchange. 
A complete ECDH exchange is two key generations and two derivations, and a KEM or hybrid exchange is a key generation, a decapsulation and an encapsulation.
The main item of note once more is the non-optimised P-256 implementation on the RISC-V board, which skews the shares of the stages of both the pure exchange and the hybrid containing it.
The yellow parameter selects whether to highlight the hybrid methods with a light yellow background.
