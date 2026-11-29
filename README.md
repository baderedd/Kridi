# Kridi

**Kridi** ("credit" in Moroccan Arabic) is an offline-first ledger engine for the credit notebooks that neighborhood shops keep. It is written from scratch in C++17.

[![CI](https://github.com/baderedd/kridi/actions/workflows/ci.yml/badge.svg)](https://github.com/baderedd/kridi/actions/workflows/ci.yml)

> **Status: work in progress.** See the [roadmap](#roadmap) for what exists today. Features listed under "Goals" are planned for v1.0 (January 2027) and are not all built yet.

## The problem

Almost every neighborhood shop in Morocco sells on credit, and the record is a paper notebook or a phone note. In practice:

- Nobody knows exactly who owes what, or since when.
- Partial payments are recorded inconsistently: which debt did the 50 MAD pay?
- Entries get crossed out, rewritten or lost, so disputes cannot be settled.
- The owner cannot let an employee handle the till without trusting them blindly.

Kridi fixes this at the core, before any interface exists. It needs no internet, and it keeps its data safe through a crash or a power cut, which are normal conditions in a shop.

## Goals (v1.0)

- **Append-only journal.** Nothing is edited or deleted. A mistake is corrected by a reversal entry that references the original.
- **Derived balances.** A customer's balance always equals the sum of their entries. Replaying the journal must reproduce every balance exactly.
- **FIFO payment allocation.** A payment settles the oldest open sale first. Partial payments split correctly. An overpayment becomes a customer credit.
- **Credit limits** per customer, with owner override.
- **Roles.** Owner, cashier and auditor, each with different permissions.
- **Idempotent commands.** Retrying a command after a crash cannot charge a customer twice.
- **Crash recovery.** Restart from the last snapshot plus the journal, losing at most the record being written.
- **Day closing** and an **aging report** (0–7, 8–30, 31+ days).
- **Money as integer centimes.** No floating point anywhere near money.

The full list of business rules (R1 to R11) is in [`docs/SPEC.md`](docs/SPEC.md).

## Architecture

```mermaid
flowchart TD
    CLI[cli: commands, parsing, output] --> APP[app: use cases, roles, idempotency]
    APP --> DOMAIN[domain: Customer, Transaction, Ledger, allocation, invariants]
    DOMAIN --> STORAGE[storage: journal, snapshot, codec, CRC32]
    DOMAIN --> CORE[core: Money, Date, ids, Repository]
    STORAGE --> CORE
```

Dependencies only point downward. The `domain` layer knows nothing about files or the command line, which keeps it easy to test. More detail and the domain class diagram are in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md). Design decisions are recorded in [`docs/adr/`](docs/adr/).

## Build and test

Requirements: a C++17 compiler (GCC or Clang), CMake 3.20 or newer, and doctest.

On Fedora:

```bash
sudo dnf install gcc-c++ cmake doctest-devel
```

Build and run the tests:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

With sanitizers (AddressSanitizer and UndefinedBehaviorSanitizer):

```bash
cmake -S . -B build-asan -DCMAKE_BUILD_TYPE=Debug -DKRIDI_SANITIZE=ON
cmake --build build-asan
ctest --test-dir build-asan --output-on-failure
```

## Repository layout

```
kridi/
├── CMakeLists.txt
├── docs/            specification, architecture, decision records
├── include/kridi/   public headers, one folder per layer
├── src/             implementation
├── tests/           unit tests (doctest)
└── .github/workflows/ci.yml
```

## Roadmap

| Version | Content | Status |
|---|---|---|
| v0.1 | Project skeleton, specification, architecture, `Money` type with tests, CI | In progress |
| v0.2 | Domain objects: `Date`, `Customer`, `Transaction` hierarchy | Planned |
| v0.3 | Ledger engine: invariants, FIFO allocation, credit limits, reversals | Planned |
| v0.4 | Persistence: journal, checksums, snapshots, crash recovery | Planned |
| v0.5 | Application layer and CLI: roles, commands, idempotency, reports | Planned |
| v1.0 | Hardening, Docker, documentation, demo | Planned (6 January 2027) |

After v1.0:

- **v1.x:** TCP server for several tills on one ledger, benchmarks, property-based tests.
- **v2:** security hardening: threat model, authentication, tamper-evident journal (hash chain), encryption at rest, fuzzing of the parsers.

## Engineering practices

- Design before code: specification and architecture are written first.
- One commit per unit of work, using the format `type(scope): message`.
- Every business rule has at least one test.
- The code builds with `-Wall -Wextra -Wpedantic` and runs under sanitizers in CI.

## Disclaimer

Kridi is a learning and portfolio project. Until the security work of v2 is done, do not use it to store real financial records.

## License

MIT. Add a `LICENSE` file when you publish.