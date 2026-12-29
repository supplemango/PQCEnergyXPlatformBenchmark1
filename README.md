# PQCEnergyXPlatformBenchmark1

Code & results for paper: *Energy Benchmarking of Post-Quantum Cryptography: A Cross-Architecture Experimental Evaluation* (J. Cameron Patterson, William J. Buchanan and Naghmeh Moradpoor, Edinburgh Napier University).

The paper measures the energy of classical, post-quantum and hybrid key generation and key establishment on five platforms. 
These span ARM, x86 and RISC-V Instruction Set Architectures (ISAs). 
It builds on [Patterson, Buchanan and Turino (2025)](https://www.mdpi.com/2624-800X/5/3/42) and its source repository, [billbuchanan/energy_pqc](https://github.com/billbuchanan/energy_pqc).

**Status: in prep.** This repository is being populated alongside the draft paper.

## Where to start

| To find out | Read |
|---|---|
| What was run, in what order, and why | [EXPERIMENTS.md](EXPERIMENTS.md) |
| What every experimenter command line option does | [EXPERIMENTER_OPTIONS.md](EXPERIMENTER_OPTIONS.md) |
| What the Collector and calibration programs take (as arguments) | [TOOLS.md](TOOLS.md) |
| Which sessions feed the paper, and which were omitted | [SESSIONS.md](SESSIONS.md) |
| How the results became the paper's tables and figures | [REPRODUCE.md](REPRODUCE.md) |

## The four experiments

The paper numbers its experiments 1 to 4. 
The code, file names, and session names use older pre-finalised labels (E2, E2b, E2d, E2c, respectively), so use this table to translate as needed.

| No. | Name | What it measures | Code label |
|---|---|---|---|
| 1 | Per-process | Key generation with `openssl genpkey` started once per key | E2 |
| 2 | In-process | Key generation through calling the OpenSSL library in process directly, including X448 and its four hybrids | E2b |
| 3 | Key establishment | Encapsulation, decapsulation and shared-secret derivation comparisons | E2d |
| 4 | Clock sweep | Key generation with fixed processor clocks | E2c |

One program, `code/E2/experimenter_e2d.py`, runs all four. 
It runs as root (sudo) on the board under test, whilst `code/collector/collector.py` runs on the Collector, which has that board's inline power meter. 
The experiment is selected by `--method`, the conditions file and a few options as appropriate. 
The exact command used by every session contributing to the results is in [EXPERIMENTS.md](EXPERIMENTS.md).

## Platforms

Raspberry Pi 5, Raspberry Pi Compute Module 5, Orange Pi RV2 (RISC-V), GMKtec G5 NucBox (Intel N97) and Apple Mac mini (M4). 
Every board runs OpenSSL 3.5.8, and all use Ubuntu 24.04 LTS (except the Mac, which keeps its native macOS). 
Energy is measured by Ruideng TC66C USB meters in each board's supply path, and an independent Collector logs the energy results.

![The testbed with the Pi CM5 on test](docs/images/setup-photo.jpg)

*The testbed with the Pi CM5 on test: the TC66C energy meter, the Sabrent power supply, the isolated TP-Link switch, the Arctic external fan and a Raspberry Pi Collector. The RISC-V board visible at the top left is unused in this run and hence disconnected.*

## Method in brief

Each measured run (LIVE) is followed by a run (NULL) that has the same loop and the same duration but replaces the cryptographic operations with timed waits. 
The delta energy per operation is (E_LIVE − E_NULL) / N. 
Results are reported in joules per 1M operations, which equates to microjoules per operation.

Results are pooled over the repeats of one session (total delta energy divided by total operations) and reported with a 95% t-interval. 
The interval uses the larger of the spread between repeats and the half-width the meter's 3.6 J step would give. 
A half-width above 10 % is treated as not converged, and results from different sessions are never pooled. 
Where a later session replaces results (e.g. with more runs to tighten the results), that results cell comes from the later session alone.

Before these experiments were run, we ran a general benchmarking of the boards to set expectations for what each can do. 
This benchmarking is outside the scope of the paper. It is mentioned here for context only, is not included in this repository and is not needed to reproduce the results here.

## Contents

```
code/
  E2/          the experimenter, its conditions files, per-board calibration files,
               and one example figure-generating script
  lib/         platform_env.py and harness.py, the shared board set-up and run harness
  collector/   collector.py, records the meter's data and responds to run markers
docs/
  images/      the setup photo, the block diagram and the run-sequence diagram (PNG and/or PDF as appropriate)
results/
  collector1/  AllResults.csv, one row per run, for the sessions used in the paper
  collector2/  AllResults.csv, the same for the second Collector and meter
  screen/      the Experimenters' and Collectors' screen output for each session
  tables/
    used/      the LaTeX tables for the paper's tables and figures
    unused/    generated tables the paper does not use, but included for info
  figures/
    unused/    figures from the used sessions that the paper does not print
  supplement.tex  short document including these unused tables and figures together
  supplement.pdf  the same, compiled
```

Only the runs behind the paper are included.
Per-run meter traces and sessions that did not contribute are not.

Versions of the code that produced the results: `experimenter_e2d.py` v20261210.1800, `e2_common.py` v20261014.2301, `platform_env.py` v20261020.2345, `harness.py` v20261013.1537 and `collector.py` v20261016.1410. 
As these incremented as the additional experiment functionality was added only `experimenter_e2d.py` is included which has all variants. 
Most sessions of Exp 1, 2 and 4 ran under their earlier names, e.g. `experimenter_e2.py` and `experimenter_e2b.py`, etc., and ran with the identical, relevant options.
[EXPERIMENTS.md](EXPERIMENTS.md) gives each command as it was run and in its equivalent form for `experimenter_e2d.py`, to permit ready replication.

## Scope

ML-DSA signing & verification, and handshake-level measurements, are future work. 
One unit of each board was tested, so unit-to-unit variation is not separated from platform differences.

## Licence

The code is under the MIT licence (see `LICENSE`). The results and tables are under CC BY 4.0.

## Citation

See `CITATION.cff`.
This will need to be updated with publication/preprint location for the paper.