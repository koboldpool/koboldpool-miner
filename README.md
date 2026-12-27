# koboldpool-miner

> **23 Dec 2026:** we re-uploaded this repository to clean up its history, so download counts and release dates started over. The miners themselves are unchanged. You can check your download against `SHA256SUMS` in the release.

Kobold Pool's own miner for **BOUND**, **NEB**, **MCA** (Mercatura), **Vela**, **FDCX** (FearDC), **KRSS** (Korsis),
**RIME**, **RIC** (Riecoin) and **EPROOF** (Eonproof), on NVIDIA and AMD graphics cards and the CPU. **No dev fee.** It is made for [Kobold Pool](https://koboldpool.com): that is how the pool
pays for it.

Download it from the [releases](../../releases) page (Windows, Linux and HiveOS). Only the normal graphics driver is
needed. Linux needs glibc 2.34 or newer (Ubuntu 22.04, Debian 12 or later).

Not to be confused with "Kobold Miner" by kobold-dev, a separate project not made by Kobold Pool. Download
koboldpool-miner only from this [releases](../../releases) page or [koboldpool.com](https://koboldpool.com).
Up to 0.2.0 it was called kobold-miner.

## Quick start

```
koboldpool-miner --list                                   # the GPUs it finds
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1                 # MCA on every GPU (on the CPU if there is none)
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -g 0          # BOUND on NVIDIA card 0
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -g 0 --opencl # BOUND on AMD card 0
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -t 8          # BOUND on 8 CPU threads
koboldpool-miner -u YOUR_NEB_ADDRESS.rig1 -g 0,1          # NEB on cards 0 and 1
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -g 0            # MCA on card 0 (CUDA on NVIDIA, else OpenCL)
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -t 8            # MCA on 8 CPU threads only
koboldpool-miner -u YOUR_VELA_ADDRESS.rig1                # Vela on every card (downloads the model once)
koboldpool-miner -u YOUR_FDCX_ADDRESS.rig1                # FDCX on every card
koboldpool-miner -u YOUR_EPROOF_ADDRESS.rig1              # Eonproof on every card
```

Without `-g` and `-t` the miner uses every GPU (NVIDIA cards on CUDA, the others on OpenCL), so one setting fits
every rig.

The coin follows from the address (`B...` mines BOUND, `neb1...` mines NEB, `mca1...` mines MCA, `vela1...` mines
Vela, `fdcx1...` mines FDCX, `ep...` mines Eonproof). `.rig1` is the
worker name shown on the pool's dashboard.

## Options

| Option | Meaning |
|---|---|
| `-u ADDRESS[.worker]` | your payout address and a worker name |
| `-g all` | every GPU: NVIDIA on CUDA, the others on OpenCL (the default when neither `-g` nor `-t` is given) |
| `-g 0,1` | only these GPUs (numbers from `--list`) |
| `--opencl` | BOUND, MCA, Vela, FDCX: use OpenCL instead of CUDA for all cards (BOUND: needed for AMD cards picked with `-g 0,1`) |
| `--cuda` | MCA: use CUDA for all cards (with no `-g` or `-g all`: every NVIDIA card) |
| `--mca-classic` | MCA: use the slower 0.3.0 GPU code (see below) |
| `-t N` | BOUND, MCA: CPU threads (default: none when GPUs are used; without GPUs BOUND all, MCA half, at most 8). `-t` alone mines on the CPU only; add `-g all` for both |
| `--batch N` | hashes per card at once (default: what the card's memory allows) |
| `--pipeline simple\|rolling\|rolling3\|ringNmM\|deepN\|wave\|waveN\|auto` | MCA: how a card does its work (default `auto`: the miner measures them once per card; `ring*`, `deep*`, `wave*`: NVIDIA only) |
| `--reserve-mb N` | MCA: memory left free on each card (default: a tenth of the card; CUDA on Linux a twentieth; OpenCL on Windows a fifth) |
| `-p solo` | mine solo instead of PPLNS |
| `-o host:port` | pool server (default: `bound.koboldpool.com:3480`, `neb.koboldpool.com:3460`, `mca.koboldpool.com:3860`, `vela.koboldpool.com:3960`, `fdcx.koboldpool.com:4040`) |
| `-o stratum+ssl://host:port` | the same over TLS (encrypted): the pool's TLS port is the normal port + 10000, e.g. `stratum+ssl://mca.koboldpool.com:13860` |
| `--dataset FILE` | NEB: the dataset file (default: `neb-datasets.bin` next to the miner, included in the download) |
| `--bench S` | BOUND, MCA, FDCX: test each card for S seconds without a pool (MCA: add `-u YOUR_MCA_ADDRESS`) |
| `--pl W` | NVIDIA: power limit in watts |
| `--cclk MHz`, `--mclk MHz` | NVIDIA: lock the core / memory clock (`0` removes the lock) |
| `--coff MHz`, `--moff MHz` | NVIDIA: core / memory clock offset |

`koboldpool-miner --help` shows all options.

## MCA (Mercatura)

```
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -g 0 --opencl             # AMD card 0
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -g 0,1 --cuda             # NVIDIA cards 0 and 1
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -t 8                      # 8 CPU threads
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -o mca.koboldpool.com:3870  # solo
```

- NVIDIA and AMD cards in one rig: leave out `-g` (or `-g all`); NVIDIA cards mine on CUDA, the others on OpenCL.
  To pick cards, give `-g` the `MCA` numbers from `--list` (with `--cuda` or `--opencl`, the CUDA or OpenCL numbers).
- Pool: `mca.koboldpool.com:3860` (PPLNS, the default) or `:3870` (solo). Your address starts with `mca1z`.
- Each card checks itself against real Mercatura blocks when it starts, and is not used if any hash is wrong.
- If the new (0.3.1) GPU code fails that check on a card, the miner switches that card to the 0.3.0 GPU code by
  itself. `--mca-classic` uses the 0.3.0 code from the start.
- MercaHash needs a lot of memory bandwidth: a desktop CPU tops out at about 6-8 threads.
- On Intel CPUs with performance and efficiency cores, the CPU threads stay on the performance cores (faster).
- The first time a card mines MCA, the miner tries each pipeline for a few seconds and keeps the fastest
  (see Troubleshooting). On NVIDIA cards it also tries a few kernel settings.
- A card shared with another miner or games: set a smaller `--batch` so both fit in its memory (each hash of a batch
  takes about 20 MB in the simple pipeline, 45 MB in rolling, 16 MB in wave).

MCA speeds on our pool with 0.4.7, all shares accepted (most NVIDIA cards were rented):

| Device | H/s |
|---|---|
| RTX 5090 | ~37,500 |
| RTX 4090 | ~22,600 |
| RTX 5070 Ti | ~19,000 |
| RTX 3080 | ~13,400 |
| RX 9070 XT | ~8,300 |
| RTX 3060 | ~7,800 |
| RTX 2070 SUPER | ~7,000 |
| RTX 4060 (90 W) | ~6,500 |
| Tesla P40 | ~4,000 |
| Desktop CPU (i5-14600KF, 8 threads) | ~1,100 |


The first start on an NVIDIA card tunes for up to 4 minutes, once per card (and once again after each update). It already
mines while it tunes, at varying speed.

## Vela (beta)

Vela needs the model file `sd-turbo-int.vir` (1.2 GB). On the first start the miner downloads it once from the
official Vela project
([Hugging Face](https://huggingface.co/valereseach/vela-sd-turbo-int-v2-vir)), checks it and keeps it next to the
miner. You can also put it there yourself or give `--model FILE`.

```
koboldpool-miner -u YOUR_VELA_ADDRESS.rig1                # every card: NVIDIA on CUDA, AMD on OpenCL
koboldpool-miner -u YOUR_VELA_ADDRESS.rig1 -p solo -o vela.koboldpool.com:3970
```

- Tested: RTX 5070 Ti ~45.7 inf/s, RTX 3080 ~27.6 inf/s, RX 9070 XT ~25 inf/s, RTX 5060 Ti ~20 inf/s,
  RTX 4060 ~15 inf/s, RTX 3070 ~14 inf/s. In the same tests ffgv 0.5.1 did 33.3 (5070 Ti) and 21.2 (3080). Other cards are
  beta: before mining, each card checks its own results on real Vela blocks, and a card that fails is not used.
- NVIDIA needs an RTX 20 series card or newer.
- A card needs about 3 GB of free memory (12 GB+ cards use 5 GB for a bit more speed).

## FDCX (FearDC)

Cards with 6 GB or more: NVIDIA (GTX 10 series / P106 and newer) on CUDA, AMD on OpenCL.

```
koboldpool-miner -u YOUR_FDCX_ADDRESS.rig1                # every card, PPLNS
koboldpool-miner -u YOUR_FDCX_ADDRESS.rig1 -o fdcx.koboldpool.com:4050   # solo
```

- On each start the card builds the 4.9 GB dataset (15-75 s) and checks itself against the CPU on real FDCX blocks.
- Measured (MH/s): RTX 3080 65.7, RTX 5060 Ti 34.6, RTX 4060 20.9, GTX 1070 16.3, P106-100 14.65 (90 W).
  The official fdcxminer in the same tests: 3080 61.7, 5060 Ti 34.6, 1070 2.0. AMD: RX 9070 XT 26.3.

## Eonproof (EPROOF)

NVIDIA on CUDA, AMD on OpenCL, every card at once. Mainnet starts on 3 January 2027.

```
koboldpool-miner -u YOUR_EPROOF_ADDRESS.rig1              # every card, PPLNS
koboldpool-miner -u YOUR_EPROOF_ADDRESS.rig1 -p solo      # solo
```

- Pool: `eonproof.koboldpool.com:4560` (PPLNS) or `:4570` (solo). Your address starts with `ep`.
- Own share difficulty: add `+N` to the address (`YOUR_EPROOF_ADDRESS+100000000.rig1`).
- Measured: RTX 4060 ~957 MH/s (official miner 623 MH/s on the same card).

## KRSS, RIME and RIC

The miner also does what korsis-miner, koboldpool-rime-miner and ric-gpu-miner did. The coin follows
from the address (or `-a krss`, `-a rime`, `-a ric`).

```
koboldpool-miner -u krss1_YOUR_ADDRESS.rig1               # Korsis (KRSS), CPU
koboldpool-miner -u trime1YOUR_ADDRESS.rig1               # Rime (RIME) T0 testnet, CPU (test coins, no payouts)
koboldpool-miner -u ric1YOUR_ADDRESS.rig1 -g 0            # Riecoin (RIC), GPU (or -g all; numbers from -a ric --list)
```

- `-t N` sets the CPU threads, `-o host:port` another port (solo: KRSS 3990, RIME 4310, RIC 3550).
- RIME needs about 2.5 GB of free memory (`--light`: 256 MB, much slower).
- Each of these has more options: add `--help`, for example `koboldpool-miner -a ric --help`.
- Speed test without a pool: `koboldpool-miner -a krss --bench 30` (also `-a rime`, `-a ric`).

## HiveOS

Flight sheet:

- Coin: your coin (e.g. FDCX), wallet: your address
- Miner: *Custom*, then *Setup Miner Config*:
  - Installation URL: `https://github.com/koboldpool/koboldpool-miner/releases/download/v0.4.8/koboldpool-miner-0.4.8.tar.gz`
  - Miner name: `koboldpool-miner` (filled in from the URL)
  - Wallet and worker template: `%WAL%.%WORKER_NAME%`
  - Pool URL: empty (Kobold Pool's server for the coin of your wallet), or e.g. `fdcx.koboldpool.com:4050` for solo
  - Extra config arguments: empty (every card), or e.g. `-g 0,1`

So you only set the wallet and the worker. Card numbers for `-g`: `/hive/miners/custom/koboldpool-miner/koboldpool-miner --list`.
The HiveOS dashboard shows the speed for MCA, FDCX and Eonproof (0 for the other coins).

## Status line

Every 30 seconds the miner prints each card's speed, temperature, power and fan speed, and the accepted shares:

```
292214 H/s | GPU0 RX 9070 XT: 177.0 kH/s 58C 234W fan 35% | GPU1 RTX 4060: 115.2 kH/s 63C 90W fan 45%, shares accepted 40 rejected 0
```

`-` means the card doesn't report that value.

## NVIDIA clocks and power limit

`--pl`, `--cclk`, `--mclk`, `--coff` and `--moff` work as in OneZeroMiner.

- One value sets every card; a list sets each card in `-g` order (`--pl 90,125`).
- They work for every coin (FDCX gains most from a memory offset, `--moff`). On a rig with AMD cards too, leave the AMD places empty (`--pl 120,120,`)
  and set the AMD cards in HiveOS or AMD's software.
- Run the miner as administrator (Windows) or with `sudo` (Linux), or the settings are skipped.
- The settings stay after the miner stops. Undo them with `--cclk 0 --mclk 0 --coff 0 --moff 0`; the power limit
  resets when the PC restarts.
- For AMD cards, use AMD's own software (Adrenalin).

## Speeds

Measured on our own cards. NEB speeds are what the pool credited (0.2.0, November 2026); they change with each
NEB model.

| Card | BOUND | NEB |
|---|---|---|
| RX 9070 XT | 175 kH/s | ~235 MA/s |
| RTX 4060 (90 W) | 115 kH/s | not measured yet |
| RTX 2060 | 100 kH/s | ~118 MA/s (ffgn 1.0.10 in the same test: ~94) |

BOUND speed depends mostly on memory speed: a memory clock locked low (by another miner) slows it down a lot.

## Troubleshooting (MCA)

The miner sets itself up per card; most people never need these options.

**What it does by itself**

- First start on a card: it checks the card (`self-test passed`), then measures the `simple` and `rolling` pipelines
  (NVIDIA: also `rolling3`, `pool3`, `pool4` and a few kernel settings) for about 5 seconds each and keeps the fastest
  (`measured (...): using pool3 + ...`). This takes up to about 20 seconds (NVIDIA: about 2 minutes), once per card.
- If a start never gets past its first batches (the card or its driver hung and the miner was restarted, for example
  by HiveOS), the next start uses batches 20 % smaller and says so (`the last start did not get past its first
  batches ...`). This repeats until it works, down to 64.
- Older NVIDIA cards (GTX 10 series, P106, P104 and other Pascal cards) can't run the CUDA code: the miner mines on
  them through OpenCL by itself (`this card can't run the CUDA code (compute 6.1); using OpenCL`). With `--cuda`
  it stops instead; use `--opencl` for such cards.
- RTX 50 series: the `simple` pipeline uses batches of at most 640 for safety (two RTX 5070 Ti hung at about 700
  or more). If the card hangs, use a smaller `--batch`.
- If a card makes no progress for 90 seconds (the card or its driver is stuck), the miner says so and exits, so
  HiveOS or your script can start it again. If that happened while it was measuring a setup, the next start leaves
  that setup out.
- The pipeline choice and the batch limits are kept in `koboldpool-miner-tune.json` next to the miner. Delete that file to measure again (after a
  driver update, the miner measures again by itself).

**Options to try**

| Problem | Try |
|---|---|
| A card hangs or the miner stops on it | a smaller `--batch` (for example 400), or `--pipeline rolling` |
| A card is slower than expected | the other `--pipeline`, or `--opencl` (NVIDIA cards work on OpenCL too) |
| Out of memory, or the card is shared with games | a smaller `--batch`, or a bigger `--reserve-mb` |
| Windows, OpenCL card (AMD) slow, very long batches (`one batch took ... s`) | a smaller `--batch` or a bigger `--reserve-mb` (the miner leaves a fifth of the card free there, as Windows slows down instead of refusing memory) |
| The card fails its self-test | `--mca-classic` (the older, slower GPU code) |
| `no kernel image is available` on an NVIDIA card | leave out `--cuda` (the miner then uses OpenCL), or use `--opencl` |
| Pick cards or the CPU | `-g 0,1` for some cards, `-t 8` for the CPU only, `-g all -t 4` for both |

**Log lines**

- `self-test passed`: the card hashes correctly. `self-test FAILED`: it doesn't; the miner won't use the newer code
  on it. The usual cause is an overclock that is too high for MCA: lower that card's core or memory clock.
- `no answer to a share for 30 s: connection lost`: the network to the pool stopped passing data; the miner
  reconnects by itself.
- `connection ended after ...`: what that connection did (how long, how much came from the pool). Useful when
  reporting network problems.
- `one batch took ... s`: the card or its driver stalled.
- `out of memory with batches of N ...; trying M`: the card had less free memory than it reported; the miner tries
  smaller batches by itself and keeps the size that worked.

**Reporting a problem**

Send us the first 30 lines of the miner's log, the card model and the driver version (`nvidia-smi` on NVIDIA), on
Discord or through koboldpool.com.

## Safety

- Every share a GPU finds is checked on the CPU before it is sent.
- The miner needs only your address: no wallet file, no private key.
- Check the download against `SHA256SUMS` (`sha256sum -c SHA256SUMS` on Linux,
  `certutil -hashfile koboldpool-miner.exe SHA256` on Windows).

## Why only Kobold Pool

For BOUND and NEB, Kobold Pool signs every job it sends, and the miner checks the signature, so it doesn't work on
other pools. The pool software is open source: [bound-pool](https://github.com/koboldpool/bound-pool) and
[neb-pool](https://github.com/koboldpool/neb-pool).

## License

Free to use for mining on Kobold Pool; see `LICENSE`. Open-source parts and their licenses: `NOTICE`.
