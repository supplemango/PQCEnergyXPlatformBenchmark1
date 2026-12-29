# Experimenter options

Reference for `code/E2/experimenter_e2d.py` (version v20261210.1800), which runs all four experimental variations of the paper. 
The exact command used for each session is detailed in [EXPERIMENTS.md](EXPERIMENTS.md). 
This file explains in general what each option does.

Run it on the board under test with `sudo`, rather than from a root login, because it needs elevated rights for low-level control of the board (the CPU clock, the system clock and its sensors). The Collector must already be running, attached to the meter that is in-line with the board's USB-C power supply:

```
sudo python3 experimenter_e2d.py --method shell|library [options]
```

`--method` is required. There is no default. 
The program refuses to start unless run with elevated permissions, and it checks that before it does anything.

## What each experiment uses

| Paper | What it measures | Method | Typical options |
|---|---|---|---|
| Exp 1, per-process | Key generation, one `openssl genpkey` process per key | `shell` | `--conditions` filename |
| Exp 2, in-process | Key generation in a loop inside one process | `library` | `--target-seconds 300` |
| Exp 3, key establishment | Encapsulation, decapsulation and key derivation | `library` | `--conditions conditions_e2d.csv` |
| Exp 4, clock sweep | Key generation at pinned CPU clocks | `library` | `--freqs ...` |

[EXPERIMENTS.md](EXPERIMENTS.md) gives some practical examples as noted earlier.

## How a run works

Every entry in the schedule is a **pair**. 
First, a LIVE run does N operations. A NULL run of the same duration, in which the board only waits, is carried out immediately afterwards. 
The Collector measures the energy of both, and the analysis subtracts the NULL from the LIVE.

Each run goes through the same steps: clock sync, GETREADY to the Collector, a short ready-wait, a thermal gate (the board is held until it reaches the reference temperature), START, the loop, STOP, and after a short delay SUMMARY. 

The order follows the `execute_order` column of the conditions file. 
The `first` conditions are run `--repeats` times, then `--repeats` blocks follow that each hold every `shuffled` condition once in a fresh random order, then the `last` conditions are run `--repeats` times. 
The shuffle seed is recorded in the session record, so you can resume an interrupted experiment with the same random ordering.

## Required

| Option | Meaning |
|---|---|
| `--method shell` | Starts `openssl genpkey <args> -out /dev/null` for every key. The time/energy per key includes the resources needed to start the OpenSSL program from the OS CLI. Needs a `calibration_<hostname>.csv` made once per platform with `calibrate_e2.py`. Used for Exp 1 only. |
| `--method library` | Loads OpenSSL's `libcrypto` into Python (ctypes) and runs the operation in a loop in one process. For each key, it makes a new context, initialises it, sets options, generates, and frees. Nothing is written out. A keys-per-second snapshot is measured at the start of the session in place of a separate calibration. Used for Exp 2, 3 and 4. |

## What to run

| Option | Default | Meaning |
|---|---|---|
| `--conditions FILE` | `conditions.csv` (shell), `conditions_e2b.csv` (library), `conditions_e2c.csv` (with `--freqs`) | The conditions file. Columns are `label`, `openssl_args`, `unit`, `execute_order`. |
| `--freqs MHZ,MHZ,...` | none | An explicit comma list of CPU clocks in MHz. No ranges. Every condition is run at every listed clock. Each value is snapped to the nearest step the board offers if that is within 1 %, otherwise the run refuses to start. Between pairs the clock is pinned (`scaling_min` equals `scaling_max` on every cpufreq policy, read back), and the starting limits are restored at the end. The number of target keys scales with the clock so that every run lasts about the target time. Not available on the Mac, which offers no way to pin the clock. Cannot be combined with `--resume` or `--cpu-clock`. |
| `--only GROUPS` | all | Run only these `execute_order` groups (`first`, `shuffled`, `last`, as a comma list). |
| `--skip GROUPS` | none | Leave out these groups. Use `--only` or `--skip`, not both. Neither can be combined with `--resume` as above as not stored. |
| `--unshuffled` | off | Keep the file order inside every group, with no shuffling if you prefer this (typically short/test runs). |

### The conditions file for Exp 3 (activities)

A library condition understands `-algorithm NAME` and `-pkeyopt name:value`. 
For Exp 3 it also understands `-op keygen|encaps|decaps|derive`. 
The default is `keygen`, so every earlier key-generation condition file works unchanged. 
Each operation is checked once at the start (the two sides must agree on the secret as a double check), and the result is written to `session.log` as `op check ...`. 
The setup activities (the key pair, the buffers, the ciphertext, the peer key) happen before any timers/measurements, so the timed loop is the operation alone.

## How long

| Option | Default | Meaning |
|---|---|---|
| `--target-seconds S` | 600 (smoke: 10) | Target length of one LIVE run. The number of operations per run is chosen to meet this target time. |
| `--repeats R` | 3 (smoke: 1) | How many passes over the conditions. Three is the minimum used for this paper. |
| `--calibrate-seconds S` | 10 (smoke: 2) | Library only. Seconds spent per condition at the start, measuring the in-process rate. |
| `--max-duration-factor X` | 3.0 | A LIVE run is stopped and flagged `max_duration` after X times its expected length - as something has likely gone wrong. |
| `--ready-wait S` | 3.0 | Seconds between GETREADY and the thermal gate, giving the Collector time to open the meter and start reading. 3 s is ample. |
| `--summary-delay S` | 2.0 | Minimum seconds between STOP and the SUMMARY message being sent (includes temps and locally calculated stats by the Experimenter, sent to the Collector). |

## Planning and resuming

| Option | Meaning |
|---|---|
| `--plan` | Print the schedule and the time estimates, then exit. Touches nothing else. |
| `--smoke` | Bare minimum counts (one pass, 10 sec runs) to prove the whole environment/flow. These session names end `-SMOKE`. |
| `--resume SCHEDULE.CSV` | Start a **new** session at the first not-done pair of an earlier `schedule.csv`. It takes the key counts from the schedule. It reads the conditions file, the sub-experiment letter and the target length from its own command line. A session that aborts also prints the full resume command for the experimenter, ready to paste to resume. |

## Where results go and who receives them

| Option | Default | Meaning |
|---|---|---|
| `--collector IP` | 192.168.55.200 | Address of the Collector that has this board's meter in-line with the supply. |
| `--port N` | 65432 | Collector UDP port. |
| `--experiment N` | 2 | Experiment ID number sent to the Collector. |
| `--subexp LETTER` | by method | Sub-experiment letter sent to the Collector, and included in the file names to allow easy experimental results identification. By default, `shell` sends none, `shell` with `--freqs` sends `d`, `library` sends `b` and `library` with `--freqs` sends `c`. |
| `--out DIR` | `<user's home>/E2` | Data folder on the Experimenter board. |

The Collector writes the energy results (`AllResults.csv`). The Experimenter board writes its own record of the session into `<out>/<session_id>/`: a log of everything the program did (routine lines go only there, and the screen shows results, warnings and errors), the exact command line and settings so it can be recovered later, the schedule with a done flag for each pair (which `--resume` uses), and the timings, gate, clock-sync and throttle state of every run.

`<out>/STATUS` always holds the current state of the latest session, so it is a good place to look for a live experimental state.

## Board settings

| Option | Default | Meaning |
|---|---|---|
| `--cpu-clock` | `default` | Library only. `default`, `turbo`, `noturbo`, or a number in MHz. On the N97 PC, the default is a fixed 2600 MHz. Not with `--freqs`. |
| `--ntp-server IP` | 192.168.55.100 | The GPS controlled clock-sync server (JUMP). |
| `--libcrypto PATH` | first of the usual places under `/usr/local/ssl` | Library only. The `libcrypto` of the benchmark build. It must be OpenSSL 3.5.8. |
| `--openssl PATH` | `/usr/local/ssl/bin/openssl` | Shell only. The `openssl` program. It must be 3.5.8. |
| `--internet-always` | off | For a board with no separate internet cable (i.e. the Mac on Wi-Fi). Skips the check that the internet is unreachable. The Collector must still answer. |

## Operator checks

At the start of each run, the program interactively asks whether the testbed cable is connected, the internet cable is disconnected, whether the TC66 meter is in this board's power path, and whether the external fan is in place. These flags force answers (perhaps for an unattended run):

| Option | Meaning |
|---|---|
| `--meter-confirmed` | Skip the meter question. |
| `--fan-confirmed` | Skip the external-fan question. |

See also `--internet-always` above.

## Session fail hard-limits

The session stops by itself after three failed pairs in a row, three runs in a row where the thermal gate was not met, or three throttled runs in a row. 
It prints the reason and the command to resume once the underlying issue can be fixed.

## Debugging only

These are for testing the program, not for results. Any run made with them is flagged so it can be excluded from production data.

| Option | Meaning |
|---|---|
| `--no-sync` | Skip the clock sync. Every run is flagged `sync_skipped`. |
| `--no-gate` | Skip the thermal gate. Runs are flagged `gate_skipped`. |
| `--no-prompts` | No operator pauses and no network checks. |
| `--any-lib-version` | Accept a `libcrypto` that is not 3.5.8. |
| `--verbose` | Show the per-second thermal gate lines on screen. |
| `--version` | Print the versions of the experimenter and its libraries, then exit. |

## Run flags

Every run carries flags in `results.csv` and in the Collector's `AllResults.csv`. The ones set by the experimenter, with the likely cause of each:

| Flag | Meaning |
|---|---|
| `throttled` | The board throttled during the run (cooling or supply not good enough). |
| `gate_not_met` | The thermal gate was not reached in time. |
| `gate_plateau` | The burn stopped rising below the target, so the run started at the plateau temperature (usually cooling too effective). |
| `t_ref_unconverged` | The reference temperature did not converge. |
| `clocksync_failed` | The clock sync did not succeed (check JUMP NTP server). |
| `cpufreq_changed` | The CPU frequency settings changed during the run (throttled, result likely invalid as incomparable). |
| `freq_off` | The measured clock was more than 3 % from the target. |
| `length_off` | A LIVE run was more than 25 % longer or shorter than expected (something incorrect with setup/restore settings). |
| `clock_step` | The wall clock stepped during the run (while not critical as monotonic clocks are used, there is a time problem). |
| `max_duration` | The run was stopped at the maximum duration (time-out: find out why and re-run). |
| `internet_left_connected` | The operator overrode the internet check (just noting that external connectivity is available). |
| `interrupted` | The run was interrupted (by the user who forgot something or sees something wrong: a resume command is printed). |