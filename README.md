# koboldpool-miner

Kobold Pool's own miner for **BOUND**, **NEB** and **MCA** (Mercatura), on NVIDIA and AMD graphics cards (and the
CPU for BOUND and MCA). **No dev fee.** It is made for [Kobold Pool](https://koboldpool.com): that is how the pool
pays for it.

Download it from the [releases](../../releases) page (Windows, Linux and HiveOS). Only the normal graphics driver is
needed. Linux needs glibc 2.34 or newer (Ubuntu 22.04, Debian 12 or later).

Not to be confused with "Kobold Miner" by kobold-dev, a separate project not made by Kobold Pool. Download
koboldpool-miner only from this [releases](../../releases) page or [koboldpool.com](https://koboldpool.com).
Up to 0.2.0 it was called kobold-miner.

## Quick start

```
koboldpool-miner --list                                   # the GPUs it finds
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -g 0          # BOUND on NVIDIA card 0
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -g 0 --opencl # BOUND on AMD card 0
koboldpool-miner -u YOUR_BOUND_ADDRESS.rig1 -t 8          # BOUND on 8 CPU threads
koboldpool-miner -u YOUR_NEB_ADDRESS.rig1 -g 0,1          # NEB on cards 0 and 1
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1 -g 0            # MCA on card 0 (CUDA on NVIDIA, else OpenCL)
koboldpool-miner -u YOUR_MCA_ADDRESS.rig1                 # MCA on the CPU
```

The coin follows from the address (`B...` mines BOUND, `neb1...` mines NEB, `mca1...` mines MCA). `.rig1` is the
worker name shown on the pool's dashboard.

## Options

| Option | Meaning |
|---|---|
| `-u ADDRESS[.worker]` | your payout address and a worker name |
| `-g 0,1` | the GPUs to mine on (numbers from `--list`) |
| `--opencl` | BOUND, MCA: use OpenCL instead of CUDA (needed for AMD cards on BOUND; MCA: for all cards) |
| `--cuda` | MCA: use CUDA for all cards |
| `--mca-classic` | MCA: use the slower 0.3.0 GPU code (see below) |
| `-t N` | BOUND, MCA: CPU threads (default: BOUND all, MCA half, at most 8; none when GPUs are given) |
| `--batch N` | hashes per card at once (default: what the card's memory allows) |
| `-p solo` | mine solo instead of PPLNS |
| `-o host:port` | pool server (default: `bound.koboldpool.com:3480`, `neb.koboldpool.com:3460`, `mca.koboldpool.com:3860`) |
| `--dataset FILE` | NEB: the dataset file (default: `neb-datasets.bin` next to the miner, included in the download) |
| `--bench S` | BOUND, MCA: test each card for S seconds without a pool (MCA: add `-u YOUR_MCA_ADDRESS`) |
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

- NVIDIA and AMD cards in one rig: give `-g` the `MCA` numbers from `--list`; NVIDIA cards mine on CUDA, the others
  on OpenCL. With `--cuda` or `--opencl`, the CUDA or OpenCL numbers.
- Pool: `mca.koboldpool.com:3860` (PPLNS, the default) or `:3870` (solo). Your address starts with `mca1z`.
- Each card checks itself against real Mercatura blocks when it starts, and is not used if any hash is wrong.
- If the new (0.3.1) GPU code fails that check on a card, the miner switches that card to the 0.3.0 GPU code by
  itself. `--mca-classic` uses the 0.3.0 code from the start.
- MercaHash needs a lot of memory bandwidth: a desktop CPU tops out at about 6-8 threads.
- On Intel CPUs with performance and efficiency cores, the CPU threads stay on the performance cores (faster).
- A card shared with another miner or games: set a smaller `--batch` so both fit in its memory (each hash of a batch
  takes about 20 MB on NVIDIA, 45 MB on AMD).

Tested on our own hardware (our cards run power-limited, so a stock card may be faster):

| Device | MCA |
|---|---|
| Desktop CPU (i5-14600KF, 8 threads) | ~1.1 kH/s |
| RX 9070 XT (OpenCL, Windows) | ~4.1-5.1 kH/s |
| RTX 2060 (CUDA, Linux) | ~3.7 kH/s |

## HiveOS

In the flight sheet choose *Custom* miner, installation URL = the `koboldpool-miner-VERSION.tar.gz` link (for example
`https://github.com/koboldpool/koboldpool-miner/releases/download/v0.3.3/koboldpool-miner-0.3.3.tar.gz`), miner name
`koboldpool-miner`, wallet template `%WAL%.%WORKER_NAME%`, pool URL empty (or `host:port`), extra config the options,
for example `-g 0,1` (add `--opencl` for BOUND on AMD cards). MCA on a rig with NVIDIA and AMD cards: list all
of them, for example `-g 0,1,2`, with the `MCA` numbers that
`/hive/miners/custom/koboldpool-miner/koboldpool-miner --list` shows. The HiveOS dashboard shows the speed for MCA only
for now.

## Status line

Every 30 seconds the miner prints each card's speed, temperature, power and fan speed, and the accepted shares:

```
292214 H/s | GPU0 RX 9070 XT: 177.0 kH/s 58C 234W fan 35% | GPU1 RTX 4060: 115.2 kH/s 63C 90W fan 45%, shares accepted 40 rejected 0
```

`-` means the card doesn't report that value.

## NVIDIA clocks and power limit

`--pl`, `--cclk`, `--mclk`, `--coff` and `--moff` work as in OneZeroMiner.

- One value sets every card; a list sets each card in `-g` order (`--pl 90,125`).
- They work for BOUND, NEB and MCA. On a rig with AMD cards too, leave the AMD places empty (`--pl 120,120,`)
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
