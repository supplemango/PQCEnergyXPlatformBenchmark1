# Other programs

The experimenter's command-line options are in [EXPERIMENTER_OPTIONS.md](EXPERIMENTER_OPTIONS.md). 
This file covers the rest. 
Only the options that need more than their name are explained. Each program prints the full list with `--help` (`calibrate_e2.py` needs `sudo` even for that).

## Collector: `code/collector/collector.py` (v20261016.1410)

Runs on the Collector Pi that has the meter and runs until stopped with Ctrl+C. 
It listens for the experimenter's messages (GETREADY, START, STOP, SUMMARY), reads the TC66C about once a second, and writes one row per run to `<outroot>/E<experiment>/AllResults.csv`, plus a trace file per run. 
On Ctrl+C it prints one line per row it wrote, grouped by session, with the LIVE minus NULL delta under each pair. 
That printout is the Collector screen output in `results/screen/`.

| Option | Default | Meaning |
|---|---|---|
| `--device PATH` | the TC66C's `/dev/serial/by-id/` path | Serial device of the meter. |
| `--port N` | 65432 | UDP port to listen on. The experimenter's `--port` must match. |
| `--outroot DIR` | `~` | Folder in which `E2`, `E3` and so on are created at the first GETREADY (the experiment number comes as a parameter in the experimenter's packet). |
| `--summary-timeout S` | 10 | Seconds after STOP before a row is written without a SUMMARY. The row is then flagged `no_summary`. The experimenter sends SUMMARY about 2 s after STOP, so this should not normally happen. |
| `--nonet-delaystart S`, `--nonet-duration S` | off | Self-test with no board attached. The Collector simulates one run with these delays. |

Both Collectors ran the same program, v20261016.1410, except for the Exp 1 sessions of the Pi 5 and the PC, which ran v20261015.2234. 
Collector 1 is 192.168.55.200 and Collector 2 is 192.168.55.201.

## Calibration: `code/E2/calibrate_e2.py` (v20261014.2301)

Used for Exp 1 only. 
It runs with `sudo` on the DUT experimenter board, times single `openssl genpkey` calls for each condition in `conditions.csv`, and writes `calibration_<board>.csv` next to the program. 
The experimenter divides the target run length by seconds per key to get the number of keys per run.
It aims for at least 5 keys per condition, so even a very slow condition (some of the larger RSA key sizes, because of the prime search) still gets a ballpark figure. A condition that ends with fewer than 5 keys is marked approximate. 
If the file already has an entry for a condition, it asks whether or not to redo it.

| Option | Default | Meaning |
|---|---|---|
| `--seconds S` | 60 | Measure each condition for at least this long, finishing the key in progress. |
| `--cap-seconds S` | 900 | Give up on a condition after this long. A single RSA-15360 key can take many minutes on the slower boards. |
| `--openssl PATH`, `--conditions FILE`, `--fan-confirmed`, `--cpu-clock X` | as the experimenter | Same meaning as the experimenter options of that name. |
