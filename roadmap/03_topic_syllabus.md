# Topic Syllabus

Study the active phase only. Use the existing library rather than duplicating lessons; mark each topic `not started`, `learning`, `can explain`, or `can demonstrate` in the scorecard.

## A. Linux systems and performance — highest priority

- Processes and threads; syscalls; file descriptors; signals; sockets; `mmap`; virtual memory and page faults.
- Scheduler basics, run queues, context switches, migrations, CPU affinity and real-time scheduling trade-offs.
- IRQs, MSI-X, NAPI, softirq, workqueues and `/proc/interrupts`.
- Cache, TLB, NUMA, first-touch allocation, memory bandwidth and false sharing.
- Huge pages, memory locking, reclaim, transparent huge pages and swap behaviour.
- Measurement: `perf stat/record`, `strace`, `ftrace`/tracepoints, eBPF awareness, `vmstat`, `pidstat`, `mpstat`, `numastat`, `ethtool`.
- Tuning method: baseline, hypothesis, controlled change, comparison, rollback and operational risk.

**Outcome:** diagnose a latency or packet-loss symptom by selecting observations that separate plausible causes.

## B. C and modern C++ systems programming

- C: pointers, arrays, lifetime, structs, alignment, ownership conventions, buffers, file/socket APIs, errors, build/debug tools.
- C++17/20: RAII, value/reference semantics, move operations, standard containers/algorithms, templates, lambdas, exceptions versus error codes.
- Concurrency: threads, atomics, memory ordering, mutexes, condition variables, bounded queues and backpressure.
- Performance: allocation, cache locality, branch behaviour, false sharing, batching trade-offs and profiling.
- Tooling: compiler warnings, sanitizers, `gdb`/`lldb`, `perf`, `objdump`, benchmark hygiene and reproducible builds.

**Outcome:** build a small network or queueing program, test failure paths and explain its memory and concurrency choices.

## C. Networking for trading systems

- Ethernet/IP, VLANs, routing, ARP/ND, MTU and packet capture.
- TCP sequencing, retransmissions, congestion, socket queues and framing; UDP loss/reordering/duplication.
- Multicast membership, IGMP/PIM concepts, sequence numbers, replay and snapshot recovery.
- RX/TX rings, DMA, RSS/RPS/XPS, queue steering, offloads, interrupt moderation and drops.
- `tcpdump`/Wireshark/tshark, `ss`, `ip`, `tc`, `ethtool`, `nstat` and counters at each layer.
- Time synchronisation: NTP/Chrony, PTP, PHC, hardware timestamps, drift and asymmetric paths.
- Kernel sockets versus OpenOnload, VMA/XLIO, DPDK, AF_XDP and RDMA: workload, cost, operations and fallback.

**Outcome:** trace packet flow, locate loss boundaries and explain a safe recovery path.

## D. HFT and colocation context

- Market-data and order-entry paths; feed handler, book, strategy, risk, gateway and drop copy.
- Exchange session basics, sequence recovery, stale data handling and deterministic failure behaviour.
- Physical topology, cross-connects, fibre distance, switch hops, server/NIC locality and site failure domains.
- Operational change, canaries, observability, incident command, RCA and rollback.

**Outcome:** communicate infrastructure boundaries and design an operable low-latency deployment without overstating protocol ownership.

## E. Networking curriculum and credentials

- Continue CCNP ENCOR/ENARSI concepts that support routing, multicast, assurance, security and automation.
- Build packet-flow and troubleshooting fluency; maintain labs already available in `01_networking/`.
- Reassess the CCIE lab exam only after measuring its opportunity cost against C++/Linux projects and work needs.

**Outcome:** use networking depth in practical HFT cases, not only exam-style configuration.

## F. GPU/HPC option

- Linux provisioning, accelerator and PCIe topology, GPU memory and cluster basics.
- InfiniBand/RoCE/RDMA concepts, congestion and fabric observability.
- NCCL workload behaviour, Slurm scheduling and fleet operations.
- AI infrastructure concerns: utilization, batching, reliability, monitoring and cost/performance.

**Outcome:** explain an HPC platform architecture and its bottlenecks, while keeping this track secondary until core ULL depth is strong.
