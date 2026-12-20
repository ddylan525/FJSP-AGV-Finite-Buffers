# Flexible job shop scheduling with finite buffers and AGVs

**1,080 instances** · [Synthetic scenarios](synthetic) · [vdata](vdata_new) · [rdata](rdata_new) · [Download ZIP](https://github.com/ddylan525/FJSP-AGV-Finite-Buffers/archive/refs/heads/main.zip)

This repository provides the benchmark instances used in *Event-driven and pullability-guided deep reinforcement learning for flexible job shop scheduling with finite buffers and automated guided vehicles*.

## Synthetic instances

Each scenario contains **100 instances**, numbered 001–100.

| Scenario | Jobs | Machines | AGVs | Operations per job | Total processing operations | Mandatory machines |
|:--|--:|--:|--:|--:|--:|--:|
| [S1](synthetic/S1) | 10 | 5 | 2 | 4–6 | 50 | 1 |
| [S2](synthetic/S2) | 20 | 5 | 2 | 4–6 | 100 | 1 |
| [S3](synthetic/S3) | 20 | 10 | 5 | 6–8 | 140 | 2 |
| [S4](synthetic/S4) | 30 | 5 | 2 | 4–6 | 150 | 1 |
| [S5](synthetic/S5) | 30 | 10 | 5 | 8–12 | 300 | 2 |
| [S6](synthetic/S6) | 40 | 5 | 2 | 4–6 | 200 | 1 |
| [S7](synthetic/S7) | 40 | 10 | 5 | 8–12 | 400 | 2 |
| [S8](synthetic/S8) | 50 | 5 | 2 | 4–6 | 250 | 1 |
| [S9](synthetic/S9) | 50 | 10 | 5 | 8–12 | 500 | 2 |
| [S10](synthetic/S10) | 60 | 10 | 5 | 8–12 | 600 | 2 |

## Adapted public benchmarks

The [vdata](vdata_new) and [rdata](rdata_new) folders each contain `la01.fjs` through `la40.fjs`. They adapt the processing data of the Hurink flexible job shop benchmarks to finite buffers and AGV transport. 
