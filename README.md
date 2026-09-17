# Awesome Deterministic Simulation Testing
A curated list of awesome deterministic simulation testing resources.

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

## Case studies, blogs, talks

### 🎞️ ["Testing Distributed Systems w/ Deterministic Simulation" by Will Wilson](https://www.youtube.com/watch?v=4fFDFbi3toc)
An overview of the deterministic simulation testing in FoundationDB, influential for many following cases.

### [BUGGIFY](https://transactional.blog/simulation/buggify)
An overview of `BUGGIFY` macro from FoundationDB.

### [What's the big deal about Deterministic Simulation Testing?](https://notes.eatonphil.com/2024-08-20-deterministic-simulation-testing.html)

### [(Mostly) Deterministic Simulation Testing in Go](https://www.polarsignals.com/blog/posts/2024/05/28/mostly-dst-in-go)
> How we used WASM and some Go runtime modifications to run deterministic simulation tests against FrostDB

### [sled simulation guide (jepsen-proof engineering)](https://sled.rs/simulation.html)

> This guide contains basic information about deterministic testing of distributed, message-based, event-driven, or actor systems.

### 🎞️ [Random seeds and state machines: An approach to deterministic simulation testing in Rust](https://fosdem.org/2026/schedule/event/GNTZDT-rust-deterministic-simulation-testing/)

> This talk will cover how we implemented DST of our distributed storage system at Polar Signals by modelling our core components as state machines and why this was the right choice for us over other approaches that use deterministic async runtimes (e.g. https://github.com/madsim-rs/madsim).

### A blog series on Deterministic simulation from RisingWave

[Deterministic Simulation: A New Era of Distributed System Testing (Part 1 of 2)](https://risingwave.com/blog/deterministic-simulation-a-new-era-of-distributed-system-testing/)

> This article discusses the background and principles of deterministic simulation, introduce our deterministic testing framework Madsim, and share our experience applying deterministic testing to RisingWave.

[Applying Deterministic Simulation: The RisingWave Story (Part 2 of 2)](https://risingwave.com/blog/applying-deterministic-simulation-the-risingwave-story-part-2-of-2/)

> Delve into the world of deterministic simulation as we introduce Madsim, a cutting-edge testing framework built on Rust's asynchronous programming ecosystem. Join us in this article as we unravel the fascinating utilization of deterministic simulation in RisingWave, a cloud-native distributed database.

### [Testing sync at Dropbox](https://dropbox.tech/infrastructure/-testing-our-new-sync-engine)

> … and how we rewrote the heart of sync with confidence.

### Case studies of Antithesis
- [Deterministic Simulation Testing for Our Entire SaaS](https://www.warpstream.com/blog/deterministic-simulation-testing-for-our-entire-saas).
- [Chaos Testing Stardog Cluster for Fun and Profit](https://labs.stardog.ai/chaos-testing-fun-and-profit).
- [Accelerating developers at MongoDB](https://antithesis.com/case_studies/mongodb_productivity/).
- [Testing the Ethereum merge](https://antithesis.com/case_studies/ethereum_merge/).


### [Deterministic Simulation Testing at TigerBeetle](https://docs.tigerbeetle.com/about/vopr)

> Deterministic Simulation Testing (DST) is one of our favorite parts about TigerBeetle, and it is a key way that we improve the system's reliability.

### [Deterministic Simulation Testing at Resonate](https://blog.resonatehq.io/deterministic-simulation-testing)

> At Resonate, we consider deterministic simulation testing (DST) to be a cornerstone of our mission to build correct and reliable distributed systems. While an increasing array of projects, including Foundation DB, TigerBeetle DB, and Resonate itself, have embraced DST, along with companies like Antithesis providing platforms dedicated to this approach, comprehensive information remains limited.

### [Hiisi](https://github.com/penberg/hiisi) by Pekka Enberg

> Hiisi is a proof of concept libSQL written in Rust following TigerBeetle-style with deterministic simulation testing.

The [Twitter thread](https://x.com/penberg/status/1821888879718281303).

### 🎞️ [Deterministic simulation testing](https://www.youtube.com/live/29Vz5wkoUR8) talk by Pekka Enberg

> In this session, Pekka Enberg will focus on the topic of deterministic simulation testing.

## Software

### [Antithesis](https://antithesis.com/)

> Antithesis is a continuous reliability platform that autonomously searches for problems in your software within a simulated environment. Every problem we find can be perfectly reproduced, allowing for efficient debugging of even the most complex problems.

### [MadSim](https://github.com/madsim-rs/madsim)

A deterministic simulator for distributed systems in Rust.

[MadRaft](https://github.com/madsim-rs/madraft) - the labs of Raft consensus algorithm based on MadSim.

### [Turmoil](https://github.com/tokio-rs/turmoil)
A framework for testing distributed systems, which provides deterministic execution by running multiple concurrent hosts within a single thread.

### [Unthread](https://github.com/mpdn/unthread)
An implementation of POSIX threads API designed for fuzzing and debugging of concurrent programs written in C/C++ languages.

### [Tickloom](https://github.com/unmeshjoshi/tickloom)
Tickloom is a lightweight Java framework for building deterministic, testable distributed systems.

### [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay)

Record/replay at the seam you do not control. Everything else in this section gets determinism by owning the runtime the system runs on: MadSim and Turmoil replace scheduling and networking in Rust, Tickloom does the same for Java services, Unthread swaps out POSIX threads. That works when the nondeterminism is inside your own process boundary. It stops working when the nondeterminism is a remote service you cannot instrument, cannot re-seed and cannot reschedule — for an LLM-backed system, that is the model provider, and it is usually the largest source of nondeterminism in the stack.

OrcaReplay treats that boundary as the seam. It sits as an HTTP proxy between the process and its provider and records the exchange byte-for-byte — requests, tool calls, responses, headers — into a local trace; the replay serves those exact bytes back, so the recorded run re-executes step by step with no provider contact and no model nondeterminism. A failure that could not be reproduced becomes a repeatable offline run. Checkpoints let you re-enter mid-run, `compare` diffs two executions, and a recording can be forked onto a different model to see where behaviour diverges.

Node 20+ CLI (`npm i -g orcareplay`, installed binary `orca`), Apache-2.0. CI coverage against OpenAI Agents SDK, LangGraph, CrewAI, OpenHands, Aider, Vercel AI SDK / Mastra, goose, Agno, smolagents and others.
