# atto-saga-engine.atto

Durable distributed business transactions using compensating actions.

## Proof of concept

Fail one step and verify the correct compensations replay safely.

## Status

- **Executed lane:** `src/main.atto` (pinned Java guest qualification), unchanged.
- **Tip-of-spec implementation (2026-12-26, TARGET SOURCE, NOT_EXECUTED):** `tip/` holds a journaled saga coordinator with idempotent participants, retries, compensation in the right order (refund before release) and crash recovery by replay. It also exercises both annotation styles (`@Name(...)` and `#[...]`). `tip/parity_test.atto` checks it against the executed lane on all 1,296 four-step histories. See [docs/TIP_CONSTRUCTS.md](docs/TIP_CONSTRUCTS.md).

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

This is proposed work, not new verification evidence. Preserve existing holds and acceptance gates.

**First executable demonstration:** Simulate reservation failure and compensate earlier steps.

### Architecture
- coordinator
- step executor
- compensation log
- retry policy

Keep state in explicit owners; use typed operations and bounded queues, with deterministic fixtures before real I/O.

### Milestones
1. Define state, operations, errors and a reference oracle; create an Atto package and runnable entry point if absent.
2. Implement the listed components and compare the demo with the oracle.
3. Add applicable actor isolation, cancellation, resource limits, and negative cases for invalid input, overload and duplicates.
4. Add applicable persistence and transport; test interruption, recovery, and deterministic replay.
5. Check the invariant below via property tests and bounded model checking/SMT where practical; document assumptions and counterexamples.
6. Qualify real guest execution and benchmark fixed workloads (throughput, p50/p95/p99 latency, peak memory, allocations).

### Acceptance criteria
- Idempotent steps and compensation; auditable terminal state.
- Distinguish planned, implemented, and executed behavior; do not claim production readiness.
- Qualify applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS separately; AOT and zero-guest-GC where supported. Record source/compiler SHA, command, runner and outcome; zero-step CI is NOT_EXECUTED and host-only tests do not certify guests.
- Keep negative tests, formal assumptions and reproducible fixtures. Report compiler/runtime/library gaps upstream.

Suggested layout: `src/` domain and adapters; `tests/` fixtures; `formal/` models; `bench/` workloads; `docs/` evidence. See [Atto specification](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Durable workflow journal, step runner, compensation registry, retry scheduler. Use typed messages, bounded queues and explicit state owners.

### Algorithm and implementation order
Define explicit step/compensation pairs and stable idempotency keys. Journal intent and outcome; on failure compensate completed steps in reverse order, retry failed compensations and surface unresolved state.

### Executable acceptance workload
Simulated order reserves stock, authorizes mock payment and books shipping; fail last step, crash during compensation, resume without double refund or reservation leak.

### Formal obligations
Check legal transition graph, idempotent compensation under adapter contract, no completed state with unresolved required step. Record assumptions, model bounds and counterexamples; model evidence alone is not guest evidence.

### Benchmark
Recovery time, journal bytes per saga and concurrent workflow throughput. Pin workload, source/compiler SHA, actual runner, allocations and peak memory.

### Delivery gates
- Implement deterministic Atto reference fixture and negative tests.
- Execute real guest integration and failure-injection tests with bounded resources.
- Run formal checks and qualify applicable backends independently; AOT and zero-guest-GC need measured evidence. Host-only and zero-step CI are not executed guest results.
<!-- /atto-poc-implementation-v2 -->

## Bounded executable saga foundation (qualification pending)

Seven-state serialized order workflow; 1,296 histories; ordered refund then release; duplicate operation idempotence and terminal state immutability. Six SMT queries. Effects are modeled state flags, not actual stock, payment or shipping adapters; no durable recovery or external exactly-once guarantee.
