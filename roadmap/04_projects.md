# Portfolio Projects

Build projects with personal or synthetic data, outside employer systems. Each should include source, a short design, build/run instructions, test cases, benchmark method, results and limitations. Do not publish confidential material or imply production ownership from a lab.

## Project 1 — UDP sequence and latency lab

**When:** 2027 Q2. **Stack:** C first; Python may analyse output.

Create sender/receiver programs with sequence numbers, bounded buffers, loss/reorder detection and latency histograms. Start on loopback; use only a network you control for multicast exercises. State whether each number is one-way or round-trip and what clock was used.

**Done when:** build is reproducible; tests cover malformed input and gaps; results include repeated runs and a clear limitations section.

## Project 2 — CPU/NUMA benchmark notebook

**When:** 2027 Q3. Compare an allocation or queue workload under controlled affinity and memory-placement changes where the lab OS permits. Record environment, warm-up, sample count, p50/p99/p99.9, CPU use and variance.

**Done when:** another person can reproduce the experiment and understand why the conclusion is limited to the tested setup.

## Project 3 — Linux performance evidence collector

**When:** 2027 Q4–2028 Q1. Build a Python tool that gathers selected read-only system counters and timestamps, validates command failures and emits structured output. Add optional tracing only after documenting overhead and permissions.

**Done when:** safe by default, tested with fixtures, and useful for explaining a hypothesis rather than claiming automatic root cause.

## Project 4 — Bounded C++ event pipeline

**When:** 2028 Q2. Implement a bounded queue and simple event producer/consumer. Compare designs with correctness tests, sanitizers and repeated benchmarks. Explain memory ordering and backpressure.

**Done when:** the queue has clear full/empty semantics, stress tests, benchmark methodology and documented trade-offs.

## Project 5 — HPC infrastructure architecture lab

**When:** 2028 Q3, optional based on relevance. Document a small accelerator cluster design covering provisioning, PCIe/GPU and fabric topology, scheduling, telemetry, failure domains and capacity. Use accessible hardware if available; otherwise make assumptions explicit.

**Done when:** the design identifies bottlenecks, operational failure modes and validation steps without pretending a simulation is a measured production result.

## Project template

1. Problem and intended audience
2. Scope and assumptions
3. Architecture diagram
4. Build and run instructions
5. Correctness tests and failure cases
6. Measurement setup and raw results
7. Findings, trade-offs and limitations
8. What would change in production
