# log-aggregator.rs 🦀

[![Rust](https://img.shields.io/badge/language-Rust-orange.svg)](https://www.rust-lang.org/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-active-success.svg)]()

A high-performance, real-time telemetry hub engineered for distributed observability. Built as a deep-dive into systems programming, asynchronous networking, and memory safety with Rust.

## 🚀 Overview

In distributed architectures, logs are often fragmented across multiple environments. **log-aggregator.rs** serves as a centralized "Vault" that ingests, parses, and stores telemetry data from various microservices (Agents) with sub-millisecond latency.

### Core Objectives
- **Centralized Ingestion:** Collect logs via UDP/TCP from multiple sources simultaneously.
- **Extreme Efficiency:** Utilize zero-copy parsing to minimize CPU overhead.
- **Thread Safety:** Leverage Rust's ownership model to handle concurrent data streams without race conditions.
- **Persistence:** Efficiently store logs into memory-mapped files or indexed databases.

## 🛠️ Tech Stack

- **Runtime:** [Tokio](https://tokio.rs/) (Multi-threaded Async)
- **Serialization:** [Serde](https://serde.rs/) / Bincode
- **Parsing:** [Nom](https://github.com/Geal/nom) (Combinator-based parsing)
- **Networking:** Custom UDP/TCP socket implementation

## 🏗️ Architecture



```text
[ Agent A ] --(UDP)--> \
                        \
[ Agent B ] --(UDP)--> [ LOG AGGREGATOR HUB ] ---> [ PERSISTENCE LAYER ]
                        /      (Tokio)              (Mmap / Postgres)
[ Agent C ] --(UDP)--> /