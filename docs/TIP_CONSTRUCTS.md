# Tip-of-spec Atto source: construct traceability

Status: **TARGET SOURCE, NOT_EXECUTED.** Written on 2026-12-26 against
[atto-spec](https://github.com/atto-lang/atto-spec) `main` @ `a4902dfb`.

## Two lanes

| Lane | Files | Status |
| --- | --- | --- |
| **Executed** | `src/main.atto` | Unchanged. `.github/workflows/qualification.yml` compiles and runs it on the pinned Java compiler (`4736062`) and diffs stdout against `PASS saga-engine`. |
| **Tip** | `tip/*.atto` | The saga as a journaled coordinator with participants, retries and crash recovery. It sits outside `source.roots = ["src"]`, so `OresMain --check` does not see it. Checked locally: with `tip/` present, `--check` exits 0 and the guest prints exactly `PASS saga-engine`. |

`tip/parity_test.atto` imports the executed lane (`+src/main`) and requires
the tip `transition` to reach the same phase, stock and payment holdings on
all 6^4 = 1,296 four-step histories. A transcription of both tables into
Python already agrees on every history and on all 42 single steps. That
is a host check, not guest evidence.

| File | Role |
| --- | --- |
| `tip/saga.atto` | `Phase` / `Op` enums, total `transition`, holdings, `owed_compensation`, `define protocol OrderSagaProtocol` |
| `tip/participants.atto` | Idempotent participant actor (inventory, payments, shipping) with injected permanent and transient faults |
| `tip/coordinator.atto` | `serial durable actor SagaCoordinator`: journal before acting, forward steps with bounded retries, compensations that retry until they succeed, recovery by replay |
| `tip/main.atto` | Demo: happy path, payment refused, shipping refused, flaky payments, crash recovery, safe replay |
| `tip/parity_test.atto` | Executed-lane parity and compensation-order tests |

## Annotations: both styles

Atto has one annotation system with two spellings
(`language/unified-annotations-attributes-v1.md`). Both are exercised:

| Spelling | Where |
| --- | --- |
| `@retention(#runtime)` / `@target(#method)` on `define annotation SagaStep { Symbol step; int max_attempts = 5; }` | `tip/coordinator.atto` |
| Typed use with named argument: `@SagaStep(#forward, max_attempts: 3)` | `tip/coordinator.atto` |
| `@Compensates(#refund_or_release)` together with `#[inline(never)]` on one declaration | `tip/coordinator.atto` |
| Contract annotations `@pure`, `@ensures(...)` | `tip/coordinator.atto` (`apply_event`, `retry_policy`) |
| Actor policy annotations `@mailbox_capacity(16)`, `@supervision(#transient)` | `tip/coordinator.atto` |
| `@deprecated("...")` on a legacy shim, and `#[allow(deprecated)]` on the test that uses it | `tip/parity_test.atto` |
| Rust-style `#![deny(unsafe)]`, `#[derive(Debug, Clone, Eq)]`, `#[test]` | `tip/coordinator.atto`, `tip/parity_test.atto` |

`@name` in a binding position (`using x as mut @span`) is a const alias, not
an annotation. The declaration grammar distinguishes them; the spec's
"Sigil compatibility" section keeps `@voltage = 12 V;` as a const binding.

## Owner rules applied (2026-12-26)

1. Value-producing `{ ... }` blocks end with `^ value`. Implicit results only
   in `if ... then ... else ... fi` and `::` bodies (`transition`, `replay`,
   `apply_event` and friends use `::`).
2. `using ... as @name` / `as mut @name`.
3. Ownership sigils only at call sites (`take! journal`); none in signatures,
   and no `borrow!`.
4. Paren-free `check::do cond, "why";` and `assert.equal::do a, b;`. A bare
   call whose first argument would start with `(` is bound first instead.

## Surfaces assumed but not yet named by the spec

`actors.UnaryRequest` replies, `ActorRef.request`, `MemoryJournal.clone_ref`.
The `@supervision` and `@mailbox_capacity` actor annotations are named in the
spec's section 5 ("Contracts and actors") but have no ratified argument
vocabulary.
