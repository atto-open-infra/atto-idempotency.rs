# atto-idempotency.rs

Retry-safe operation deduplication. A public, independently adoptable component of [Atto Open Infra](https://github.com/atto-open-infra). Initial design; capabilities are planned, not verified.

## Architecture and interfaces

Define tenant-scoped operation keys, request fingerprints, pending/completed states and retention; atomically persist outcomes with effects where possible.

Expose typed Rust APIs with explicit errors, versioned formats, bounded resource consumption and cancellation/deadline propagation where applicable. Add Atto-native APIs and stable C ABI or wire interfaces when justified.

## Proposed dependencies

- [atto-storage.rs](https://github.com/atto-open-infra/atto-storage.rs)

No private Atto Infra dependencies. Product control planes, billing and hosted operations are out of scope.

## Correctness and qualification

Reject conflicting payloads for reused keys; test crash between effect and response; document retention limits. Document safety, liveness, failure assumptions and resource bounds. Add deterministic simulation, negative tests, concurrency tests and formal models where applicable. Publish evidence in [conformance](https://github.com/atto-open-infra/atto-open-infra-conformance); distinguish unexecuted tests from passing tests.

## Security and resource management

Validate untrusted inputs, enforce authority at mutation boundaries, avoid secret leakage and bound memory, queues and retries. Define cleanup on cancellation and failure.

## Language policy

Rust first; progressively adopt Atto as compiler and runtime support mature. Atto guest code must be fully AOT compiled and zero-GC capable, with deterministic reclamation and single/multithread parity where applicable.

**Python is blacklisted.** No Python source, scripts, tests, benchmarks, notebooks, generators, build tooling, CI automation or Python runtime/package dependencies. Use Rust, Atto, shell or declarative tooling.

## Roadmap

1. Specify interfaces, state transitions and invariants.
2. Implement Rust reference and deterministic tests.
3. Qualify failure recovery, resource bounds and interoperability.
4. Add Atto implementations or bindings and compare conformance.
5. Publish versioned releases and reproducible benchmarks.

## Contributing

Build instructions will be published when code exists. Use pull requests and identify AI model/flavor in AI-assisted commits and PR metadata. Do not claim production readiness without evidence.
