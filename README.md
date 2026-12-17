# Apple Platform Engineering Academy

An independent engineering curriculum for experienced iOS developers who want to understand the Apple platform beyond its public API surface: from ARM64 and Darwin to Swift internals, concurrency, tooling, rendering, performance, and architecture.

**52 weeks · 364 planned hours · 12 modules · 4 buffer weeks**

This is a self-directed learning program, not an accredited qualification. The goal is demonstrated technical depth through reproducible experiments, clear reasoning, and useful open-source projects.

## Roadmap

| Module | Focus | Weeks | Planned repository |
| --- | --- | --- | --- |
| M01 | Computer Science & ARM64 | 01–04 | [arm64-playground](https://github.com/marcusgrussner/arm64-playground) |
| M02 | Darwin & XNU | 05–08 | `darwin-experiments` |
| M03 | Swift Internals | 09–12 | `swift-internals` |
| M04 | Memory Management | 14–17 | `memory-lab` |
| M05 | Advanced Concurrency | 18–21 | `concurrency-lab` |
| M06 | Compiler & Toolchain | 22–25 | `compiler-explorer; mach-o-inspector` |
| M07 | Networking & Security | 27–30 | `networking-lab` |
| M08 | Rendering & UI Internals | 31–34 | `rendering-engine` |
| M09 | Performance Engineering | 35–38 | `performance-toolkit` |
| M10 | Advanced Software Architecture | 40–43 | `architecture-lab` |
| M11 | Apple Platform Engineering | 44–47 | `platform-lab` |
| M12 | Capstone Project | 48–51 | `capstone-project` |

Buffer weeks: 13, 26, 39 (capstone selection), and 52 (final review).

- [Full curriculum and assessment specification (Portuguese)](docs/curriculum.md)
- [Weekly progress tracker](PROGRESS.md)
- [Project README template](templates/project-readme.md)
- [Experiment journal template](templates/experiment.md)
- [Architecture decision record template](templates/adr.md)
- [Benchmark report template](templates/benchmark-report.md)

## How the program works

1. Form an explicit technical hypothesis.
2. Study primary sources and specifications.
3. Build a minimal reproducible experiment.
4. Measure and test, record limitations, and explain the trade-offs.
5. Publish a small, tested artifact and an engineering journal entry.

Seven hours per week, with practical experimentation prioritized. Each module begins with a diagnostic and finishes with a practical assessment; module completion requires evidence, not just time spent.

## Current status

M01 / Week 01 is in progress. The [ARM64 Playground](https://github.com/marcusgrussner/arm64-playground) starter repository is initialized; the student diagnostic and exercise evidence are pending. No study week has been marked complete. Other repositories listed above remain planned deliverables.

Start at Week 01 in the [curriculum](docs/curriculum.md#m01--computer-science--arm64), document the initial environment and baseline, and update [progress](PROGRESS.md) only after the evidence is recorded.

## Scope and safeguards

Use public platform APIs and owned test fixtures. Do not publish employer code, real customer data, secrets, or certificates. Distinguish documented guarantees from observations of specific compiler or OS versions. Record hardware, toolchain, inputs, test commands, and measurement limitations.

The curriculum is evolving; updates should preserve prior decisions and record the rationale. Repository licensing will be selected before accepting external contributions or distributing the project templates for reuse.
