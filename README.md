# Flexible job shop scheduling with finite buffers and AGVs

**1,080 instances** · [Synthetic scenarios](synthetic) · [vdata](vdata_new) · [rdata](rdata_new) · [Download ZIP](https://github.com/ddylan525/FJSP-AGV-Finite-Buffers/archive/refs/heads/main.zip)

This repository provides the benchmark instances used in *Event-driven and pullability-guided deep reinforcement learning for flexible job shop scheduling with finite buffers and automated guided vehicles*.

The objective is to minimize makespan, including delivery of finished jobs to the terminal. Scheduling decisions determine the processing order, the machine assigned to each operation, and the automated guided vehicle (AGV) assigned to each transport task. Each physical machine has **two input slots and two output slots**. The dispatching policy reserves an input slot when transport is dispatched and an output slot when processing starts.

## Synthetic instances

Each scenario contains **100 instances**, numbered 001–100. Counts below exclude the virtual terminal and its delivery operations. A mandatory machine is a physical machine that every job in an instance must visit. The generation manifest in each scenario records the seed, machine IDs, and mandatory operation positions.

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

### Reading a synthetic instance

Start with [S1, instance 001](synthetic/S1/10j_5m_2agv_001.fjs) and its [transport estimates](synthetic/S1/10j_5m_2agv_001_opes_trans_dist.fjs). Each pair represents one scheduling instance. When enumerating instances, exclude files ending in `_opes_trans_dist.fjs` from the processing file list.

1. **Header.** The first three fields give the job count, machine count **including the terminal**, and AGV count. Use these integers for parsing. The last two fields are summary statistics.
2. **Layout.** Each consecutive group of four integers gives the input capacity, output capacity, x-coordinate, and y-coordinate of one machine in ID order. The last group describes the terminal at (20, 20).
3. **Jobs.** Two lines follow for each job. The first describes its operations using the encoding below. The second contains one binary eligibility flag per operation–AGV pair, in operation-major order.
4. **Terminal.** The last operation of each job is a delivery marker with the virtual machine ID and processing time 0.01. For example, S1 contains five physical machines and uses ID 6 for delivery. Do not append another terminal operation.
5. **Transport.** The companion file gives initial distance estimates in job and operation order, including the terminal marker, with one column per AGV. Actual travel time is Manhattan distance divided by AGV speed (2 distance units per time unit). The source is at (0, 0).

## Adapted public benchmarks

The [vdata](vdata_new) and [rdata](rdata_new) folders each contain `la01.fjs` through `la40.fjs`. They adapt the processing data of the Hurink flexible job shop benchmarks to finite buffers and AGV transport. Identify each instance by **both** its dataset and filename. For example, [vdata/la01](vdata_new/la01.fjs) and [rdata/la01](rdata_new/la01.fjs) have different machine alternatives.

- **File layout.** The first three header fields give the numbers of jobs, physical machines, and AGVs. Two additional summary fields follow. Each subsequent line describes one job. All AGVs are eligible for all operations.
- **Travel times.** Use the shared [17 × 17 travel-time matrix](transport_time_matrix.txt) directly. Row and column 0 represent the source, indices 1 through M represent the physical machines, and index 16 represents the terminal. Use the terminal index even when M is less than 15. The files contain only processing operations, so include final delivery separately.
- **Coordinates.** [Machine layouts](machine_layouts.json) are keyed by folder name and instance stem, for example `rdata_new` and `la01`. Each list gives (x, y) pairs in machine ID order. The nearest-AGV rules use these coordinates for selection. Actual travel uses the matrix.
- **Initial estimates.** For reproducing the policy inputs, let D be the travel-time matrix with each entry divided by two and rounded down. For the first operation, average D from the source to its eligible machines. For each later operation, average D over all pairs of preceding and current eligible machines, and add the average from the preceding eligible machines to nodes 0 through M. Round the sum to two decimals. Estimate final delivery using the original travel-time matrix from the last eligible machines to node 16.

## Operation encoding

All machine IDs in job lines are **one-based**. The first integer is the operation count. For each operation, read the number of eligible machines followed by that many machine-ID and processing-time pairs.

```text
2   2 1 12 3 15   1 2 9
```

This illustrative job has two operations. The first takes 12 time units on machine 1 or 15 on machine 3. The second takes 9 time units on machine 2.

## Attribution

The public processing data are based on J. Hurink, B. Jurisch and M. Thole, “Tabu search for the job-shop scheduling problem with multi-purpose machines,” *OR Spectrum* 15, 205–215 (1994). The finite-buffer and transport settings are specific to this study. Please identify the benchmark family and scenario or instance IDs when reporting results, and credit the original benchmark authors when using the adapted instances.
