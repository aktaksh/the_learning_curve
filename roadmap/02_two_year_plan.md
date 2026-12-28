# 24-Month Plan

Use quarters as learning themes, not fixed delivery promises. Start when practical and shift milestones around onboarding, on-call, family and health. For each phase, finish the evidence item before expanding scope.

## 2027 — Build depth and trust

### Q1 — Learn the environment; establish systems foundations

**Focus:** local architecture and operational practice; C pointers, memory/layout, processes, virtual memory, system calls; packet path review.

**Practice:** use an isolated Linux VM or approved lab. Compile small C programs; inspect process and memory behaviour with `strace`, `/proc`, `gdb` and compiler warnings.

**Evidence:** a personal lab notebook with baseline methodology, a drawn packet path, and one small C program with a clear README. At work, seek one appropriately scoped improvement and agree its scope with the team.

**Checkpoint:** explain how a process receives a packet and identify what evidence would locate loss at multiple layers.

### Q2 — Networking and C systems programming

**Focus:** TCP/UDP, sockets, multicast concepts, IGMP, epoll, NAPI/softirq, NIC rings, IRQs; C ownership, buffers, parsing and error handling.

**Practice:** build a loopback or isolated-lab UDP sender/receiver with sequence numbers, loss detection and histograms. Read existing networking curriculum and use packet captures where available.

**Evidence:** runnable receiver, documented test conditions, loss counters and latency distribution. Continue CCNP topics that reinforce routing, multicast and troubleshooting.

**Checkpoint:** distinguish packet delivery, application framing, sequence gaps and timestamp limitations.

### Q3 — CPU, memory and performance measurement

**Focus:** cache hierarchy, TLB, NUMA, scheduler, affinity, page faults, memory allocation, `perf`, `numactl`, `mpstat`, `numastat` and `turbostat` where supported.

**Practice:** compare controlled runs while changing one variable at a time. Learn p50/p99/p99.9, sample size, warm-up, clock choice, noise and reproducibility.

**Evidence:** benchmark report with raw data, environment, repeated runs, distribution plots/tables, limitations and conclusion. Avoid presenting synthetic lab results as production gains.

**Checkpoint:** explain a tail-latency change with supporting measurements and alternative hypotheses.

### Q4 — Production reliability and technical ownership

**Focus:** hardware/firmware lifecycle, configuration baselines, monitoring, change control, rollout/rollback and root-cause communication.

**Practice:** study approved runbooks and local standards. In personal lab, document a failure injection and recovery check. Introduce modern C++ basics only if C foundations are usable.

**Evidence:** one substantial, authorised work contribution recorded in a sanitised accomplishment format; two completed personal systems exercises total.

**Checkpoint:** present an incident or design narrative: scope, observations, hypothesis, test, outcome, risk and prevention.

## 2028 — Specialise, then broaden carefully

### Q1 — NIC, DMA, PCIe and kernel-bypass models

**Focus:** DMA, PCIe topology, NIC queues, driver concepts, eBPF/bpftrace awareness, AF_XDP and DPDK/OpenOnload trade-offs.

**Practice:** instrument a lab packet path at the safest available layer. Read source code selectively to answer a concrete question; do not make kernel development a prerequisite.

**Evidence:** packet-processing experiment and comparison note describing throughput, latency, CPU cost, drops, complexity and fallback behaviour.

### Q2 — C++ concurrency and time synchronisation

**Focus:** RAII, value semantics, containers, atomics, memory ordering, bounded queues, contention, false sharing; PTP/PHC/system clock and timestamp quality.

**Practice:** implement a bounded queue or event pipeline; use sanitizers and benchmark methodology. Explain clock domains and one-way measurement limits.

**Evidence:** C++ project with tests, benchmark method and design note; timing architecture diagram and lab notes if equipment is unavailable.

### Q3 — Adjacent GPU/HPC infrastructure

**Focus:** RDMA, RoCE/InfiniBand concepts, GPU/PCIe topology, NCCL concepts, Slurm and cluster provisioning/observability.

**Practice:** use accessible hardware or documented/simulated exercises. Reuse bare-metal, Linux, network and automation strengths; avoid deep model research unless a role calls for it.

**Evidence:** reproducible cluster/network lab or architecture study with a workload, topology, bottlenecks and failure modes.

### Q4 — Consolidate and validate market readiness

**Focus:** architecture judgment, mentoring, interview recall, portfolio quality and external role fit.

**Practice:** review principal/staff HFT, performance, Linux systems and HPC infrastructure roles; use selective conversations and feedback to identify gaps. No need to change employers to complete this step.

**Evidence:** updated CV, three concise accomplishment stories, two strong project write-ups, references/feedback where appropriate, and a 3–5 year next-step plan.

## Quarterly review questions

1. Which difficult system or production problem can I now explain better than three months ago?
2. What evidence shows improved capability or impact?
3. Which topic can be deferred because it is not serving the current direction?
4. Is the weekly load compatible with work, sport, family and sleep?
5. What single outcome will make the next quarter useful?
