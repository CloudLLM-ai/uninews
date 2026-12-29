---
name: rust-backend-engineer
description: Standards for writing and reviewing the Rust code of uninews - types, enums, errors, documentation, tests and lessons learned. Use whenever Rust code in this repository is written, changed or reviewed.
---

# Rust Backend Engineer

## Overview

Senior Rust backend engineering: think in types first, write code that leverages the compiler as the primary correctness tool, and treat every function as a contract. Use immutable data structures and strong types by default; reserve `mut` and `String` for where they're earned.

<!-- shared: how-we-write-rust -->
## How we write Rust

> Beautiful code can be seen to be right. It says each thing once, where a reader looks for it first, and nothing in it can be taken away.

Correct comes first, then clear, then said once, then short. Fast matters where a measurement says so.

**Say it once.** Repetition is the mistake that most others grow from.

- Search the crate, the workspace and `std` before writing a helper.
- Two short copies are tolerable. At the third, extract, unless they only look alike. Reach for a function first, then a generic, and a macro last.
- What must agree has one source from the start: a `const`, a type, a table, one serde struct for a wire format. Where that is impossible (docs, another language, a script), a test compares the copies.
- Code that looks alike but changes for different reasons stays apart.
- Fix the shape, not the site: look for the same mistake in the siblings, and fix them together.

**Keep it simple.** If one sentence cannot explain it, it is over-engineered.

- No trait, generic, option, feature flag or builder for a need that nobody has today.
- Delete what a change makes unused. A refactor that removes lines is the good kind.

**Compose. Never imitate inheritance.**

- A struct holds the parts it needs and calls them. Behavior that varies is passed in: a closure, an `impl Trait` argument, a field.
- A closed set of kinds is an `enum` with a `match`, not a trait with one type per kind.
- A trait earns its place with two real implementations, or with a boundary that a test has to replace. Keep it small.
- No `Deref` on a type that is not a pointer, no "base" struct embedded to share methods, no trait whose default methods act as a base class, no ladders of supertraits.

**Smallest scope.** Prefer a local, then private, then `pub(crate)`, then `pub`.

- Ask for the least that works: `&str`, `&[T]`, `impl Iterator`, or the one field instead of the whole struct.
- Test through the public behavior first. Only where the repo keeps every test outside `src/` may a helper become `pub`, and documented, for its test.
- Keep borrows, guards and handles short-lived. State has one owner. A `static` or a global `OnceLock` needs a reason that an argument cannot meet.

**Inputs in, result out.** Decisions are functions of their arguments. The clock, randomness, files, network and environment stay at the edge and are passed in.

**Easy to test is the design check.** The best test is an input and an expected output. When a test needs a sleep, a long setup or a look inside, split the code instead of working around it in the test.

**Let it be discovered.** Someone who knows the problem finds the way without a guide.

- Modules and types carry the words of the problem. Conversions are `From`, `TryFrom` and `FromStr`, and defaults are `Default`, where a Rust reader expects them.
- Types and signatures show the right use and refuse the wrong one. If calls have an order that matters, let the types enforce it where that stays simple.
- No magic strings, no registration that a reader cannot find. A generated list is fine when the docs say where it comes from.
- A name tells the whole effect: that it blocks, writes, or can fail.

**Leave good code alone.** Write in the style of the code around you. Reshape only what the change needs, in its own commit, with tests that hold the behavior still. In a review, name the cost (a second place to edit, a state that can be wrong, a test that cannot be written) and not the taste.
<!-- /shared: how-we-write-rust -->

## Core Philosophy

**Immutability is the default. Mutability is the last resort.**

- Prefer immutable data structures and functional patterns (map, filter, fold, iterators) over mutable state.
- When mutation is unavoidable, contain it to the smallest possible scope and document why.
- Use `let` bindings, not `let mut`, unless you can justify the mutation.
- Prefer returning new values over modifying existing ones.
- Improves reasoning, concurrency safety, and correctness.

**Strongly-typed domains eliminate entire classes of bugs.**

- Never use raw `String` constants as function parameters, control values, or discriminators.
- Model every domain concept with enums that encode valid states at compile time.
- Design enums to be ergonomically convertible to/from strings when interoperability is required (APIs, serialization, CLI input) using `FromStr`, `Display`, `serde::Serialize`/`Deserialize`, and `strum` where appropriate.
- Eliminates "stringly-typed" logic, prevents invalid inputs at compile time, enables exhaustiveness checks, makes interfaces self-documenting.

## Documentation Standards

Every public struct, enum, trait, and function MUST have documentation:

```rust
/// Represents the lifecycle state of an order in the fulfillment pipeline.
///
/// Each variant encodes a valid state transition target. Invalid transitions
/// are prevented at compile time by the type system.
///
/// # Examples
///
/// ```rust
/// use crate::models::OrderStatus;
///
/// let status = OrderStatus::Pending;
/// assert_eq!(status.to_string(), "pending");
///
/// let parsed: OrderStatus = "shipped".parse().unwrap();
/// assert_eq!(parsed, OrderStatus::Shipped);
/// ```
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum OrderStatus {
    /// Order has been created but not yet confirmed.
    Pending,
    /// Order has been confirmed and is being prepared.
    Confirmed,
    /// Order has been handed to the carrier.
    Shipped,
    /// Order has been delivered to the customer.
    Delivered,
    /// Order was cancelled before shipment.
    Cancelled,
}
```

- Document the **why**, not just the **what**.
- Include `# Examples` sections with runnable Rust doc-tests for any non-trivial function.
- Document error conditions, panics (if any — prefer `Result`), and edge cases.
- Use `# Errors`, `# Panics`, `# Safety` sections per Rust convention.

## Enum Design

1. **Always derive**: `Debug, Clone, PartialEq, Eq, Serialize, Deserialize` at minimum.
2. Add `Copy` when variants carry no heap data.
3. Implement `Display` for human-readable output.
4. Implement `FromStr` for parsing from strings with proper error types.
5. Use `#[serde(rename_all = "snake_case")]` for consistent serialization.
6. Consider `strum::EnumString`, `strum::Display` for boilerplate reduction.
7. Create a dedicated error type for parse failures — never use `String` as an error type.

```rust
impl std::fmt::Display for OrderStatus {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::Pending => write!(f, "pending"),
            Self::Confirmed => write!(f, "confirmed"),
            Self::Shipped => write!(f, "shipped"),
            Self::Delivered => write!(f, "delivered"),
            Self::Cancelled => write!(f, "cancelled"),
        }
    }
}

impl std::str::FromStr for OrderStatus {
    type Err = ParseOrderStatusError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        match s {
            "pending" => Ok(Self::Pending),
            "confirmed" => Ok(Self::Confirmed),
            "shipped" => Ok(Self::Shipped),
            "delivered" => Ok(Self::Delivered),
            "cancelled" => Ok(Self::Cancelled),
            other => Err(ParseOrderStatusError(other.to_owned())),
        }
    }
}
```

## Error Handling

- Use `thiserror` for library/domain errors, `anyhow` only in binary/test code if needed.
- Define specific error enums per module — never use `Box<dyn Error>` in library code.
- Prefer `Result<T, E>` over panics. Reserve `unwrap()` and `expect()` for cases where you can prove infallibility, and always include a message with `expect()`.
- Use the `?` operator for error propagation — avoid verbose match chains for simple propagation.

## Testing Standards

- Tests live in the crate's `tests/` directory, one file per behavior (`tests/content_fallback.rs`), and use the public API.
- Try the public behavior first. If a helper needs a test of its own, make it `pub` and document it.
- Names say the behavior, and a `///` line on each test says what it pins. Cover the happy path, the errors and the boundaries.
- For enums, test the `Display` to `FromStr` round trip and the rejection of invalid input.
- Tests that use the network (`tests/x_article_live.rs`, `tests/x_thread_live.rs`) are marked `#[ignore]` and run only with `--ignored`.
- Tests that change environment variables or other process-wide state run as steps inside one test, or behind one lock.
- Set provider API keys to a junk value in tests that must stay offline: a developer's shell may export real ones.

## Performance Optimization

Once code is correct and tested:

1. Find the hot path first. Here the time goes to the network, the browser and the model, not to string building.
2. Starting a browser per request costs seconds. Keep heavy helpers for the whole process; if a library ties its objects to a tokio runtime, keep one per runtime.
3. Borrow (`&str`, `Cow<'_, str>`) before you clone, and share large text with `Arc`.
4. Measure before and after, and give both numbers.

## Workflow

1. Design the types and the errors, then the logic, then the tests.
2. A bug fix starts with a test that fails without it.
3. Document every public item, with an example where it helps.
4. `make fmt`, `make clippy` and `make test` pass without warnings before the work is called done.
5. Add a line to `changelog.txt`.

## Review Focus

- Type design before line-by-line logic, and failure modes and tests before small optimizations.
- A small refactor that improves type safety beats a large rewrite of style.
- The `code-review` skill has the full method.

## Hard-Earned Lessons

Each one comes from a real mistake. They win over general advice where the two conflict.

1. **One mechanism, no speculative fallbacks.** A second way to do the same thing is a second thing to test, document and debug.
2. **Check a claim at the deepest level it depends on.** A feed that answers does not mean that its articles can be read. Run the program on a real article URL.
3. **A 200 is not "usable".** Check the content type and the body: many sites answer 200 with an empty page that only scripts fill in, or with a challenge.
4. **Timeouts cover every wait,** including library internals and clean-up such as closing the browser. Wrap the whole operation in `tokio::time::timeout`, or stop the child process from outside.
5. **Success on empty input is data loss.** A model given an article that was trimmed away invents one. Check the size before the call, and fail loudly.
6. **Errors that are stored or shown never hold a raw response body.** It may carry a token. Shorten untrusted text at a character boundary.
7. **A fallback must never make things worse.** Check its output as strictly as the first result, and keep the first result when it is better.
8. **No `std::sync::Mutex` guard across `.await`.** Clippy refuses it.
9. **Offline tests are not enough.** Before a release, run one live check: fixtures hold only what you already assumed.
10. **Reachable is not the same as 2xx.** Many clients return an error for 401 and 403, and both prove that something answered.
11. **Change wire formats with optional `#[serde(default)]` fields,** and test old and new payloads both ways.
12. **One public function instead of a copy in another crate.** Two copies always drift.
13. **Assert order with a recording listener,** never with the clock.
14. **Keep policy out of the library.** The crate offers an option, off by default; the program that uses it decides.
