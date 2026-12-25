<p align="center">
  <img
    src="assets/OpenTron_Horizontal_Logo.png"
    alt="JVMAI - Stateful Multi-Agent AI Orchestrator & Confidential AI Engine for Java"
    width="450">
</p>

<h1 align="center">JVMAI free version | formerly Open Tron<a href="https://github.com/opentron-it-com/jvmai/actions/workflows/scorecard.yml"><img src="https://github.com/opentron-it-com/jvmai/actions/workflows/scorecard.yml/badge.svg" alt="Scorecard supply-chain security"></a></h1>
<p align="center">
  <strong>Personal AI on Personal Devices | High-Density Java AI Agent Engine & Confidential TEE Runtime</strong>
</p>

<h3 align="center">
  How We Built a High-Density, Zero-Trust AI Agent Engine on a $1,000 Budget While Silicon Valley Burns Millions on Cloud Infrastructure.
</h3>

<p align="center">
  <a href="https://opentron.it.com">Website</a> •
  <a href="https://github.com/opentron-it-com/OpenTron/blob/main/benchmarks/OpenTron_Benchmark_Executive_Summary.pdf">Benchmarks (PDF)</a> •
  <a href="https://www.producthunt.com/products/opentron">Product Hunt</a> •
  <a href="#enterprise-confidential-ai-cjae">Confidential AI Spec</a> • 
</p>


---

## 🏆 Independent Scientific & Cryptographic Verification

Every architectural claim behind **JVMAI** is backed by reproducible, open-access verification certificates archived on **CERN Zenodo**:

| Verification Pillar | Domain & Achievement | CERN Zenodo DOI |
| :--- | :--- | :--- |
| **🏆 OEIS A391159 World Record Row `n = 8`** | **Computational Algebra Milestone (1954 Frontier):** Synthesized, audited, and ran a zero-dependency Java 21 solver extending OEIS A391159 to order 8 — classifying all **3,684,030,417** non-isomorphic semigroups by center size across 20 threads (`3` OEIS checksums verified). | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25624984.svg)](https://doi.org/10.5281/zenodo.25624984) |
| **🛡️ NIST ACVP FIPS 203** | **Post-Quantum Cryptography:** Verified quantum-resistant **ML-KEM-1024** key encapsulation and Java 21 Project Panama off-heap memory zeroization against official NIST ACVP test vectors. | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25624984.svg)](https://doi.org/10.5281/zenodo.25624984) |
| **📐 Erdős Problem #778** | **Automated Formal Strategy Proof:** Deterministic winning strategy certificates synthesized, formally audited, and verified locally via JVMAI's multi-agent engine with zero telemetry. | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25624984.svg)](https://doi.org/10.5281/zenodo.25624984) |


## 🚀 What is JVMAI?

**JVMAI** is a high-density, stateful multi-agent AI orchestrator and secure runtime built natively on **Java 21**, **Spring Boot**, and **PostgreSQL**. 

While mainstream AI frameworks rely on heavy, resource-leaking Python runtimes (LangChain, CrewAI, AutoGen) that quickly incur massive RAM usage and complex infrastructure sprawl, JVMAI delivers enterprise-grade concurrency, zero-waste execution, and hardware-enforced privacy at native JVM speeds.

---

## 📉 The Core Flaw of the Mainstream AI Hype Stack

Modern AI frameworks predominantly rely on Python stacks (e.g., FastAPI, LangChain, Celery). As multi-agent systems scale in production, critical bottlenecks destroy profit margins:

* **Process Multiplication:** Scaling concurrency forces new worker processes to fork, duplicating runtimes and devouring system RAM.
* **Infrastructure Sprawl:** Managing background agent tasks requires external Redis brokers, Celery instances, and complex message queues.
* **Operational Overhead:** More infrastructure services directly translate to bloated memory footprints, higher CPU utilization, and runaway cloud compute expenses.

### The JVMAI Solution
By leveraging **Java 21 Virtual Threads (Project Loom)**, **Spring Boot**, and strongly typed contracts, JVMAI executes agent orchestration natively inside a single JVM container, completely eliminating unnecessary microservice overhead.

---
<a id="enterprise-confidential-ai-cjae"></a>
## 🛡️ Enterprise Confidential AI (CJAE Architecture)

For enterprise workloads demanding zero-trust security, JVMAI integrates the **Confidential Java AI Engine (CJAE)** specification. This turns the JVM into a secure, hardware-isolated fortress for sensitive data, LLM weights, and vector caches.

* **Hardware-Enforced TEE Isolation:** Runs natively inside **Google Cloud Confidential Space** and **AWS Nitro Enclaves**, isolating data-in-use from cloud providers, host operators, and guest OS vulnerabilities.
* **Project Panama Zero-Copy Safety:** Bypasses legacy JNI latency by utilizing the Foreign Function & Memory (FFM) API. Sensitive data structures are restricted exclusively to off-heap `MemorySegment` blocks with automated hardware-accelerated memory zeroing (`internalSegment.fill((byte) 0)`) upon task completion.
* **GraalVM Native Image AOT Compilation:** Strips away standard dynamic JVM bloat into a secure, ultra-lean standalone binary optimized for maximum execution speed (`-O3`) and strict zero-dependency footprints.
* **Declarative Security:** Protects methods and workflows instantly using the `@ConfidentialAI` aspect proxy combined with cryptographically verified OIDC/JWT multi-tenant context validation.

---
## Anthropic’s $300M Opaque Acquisition Validated Confidential AI. JVMAI Is the Next Engineering Leap.

Anthropic’s **$300M** acquisition of Opaque Systems proved one thing beyond doubt: hardware-enforced Confidential AI is now enterprise-critical.

But look at how that $300M architecture was built: a **10-year** engineering marathon stretching back to UC Berkeley’s RISELab—stitching together C++, Scala, Rust, Go, and Python just to get AI workloads running securely inside Trusted Execution Environments (TEEs).

**JVMAI (powered by CJAE)** is a revolutionary leap forward. Instead of a decade-old, five-language patchwork, JVMAI delivers silicon-level TEE protection—and pushes even further—in **pure Java 21**, with zero C++ or Rust bridges.

What took Opaque 10 years of heavy systems engineering to assemble, JVMAI executes natively on the modern JVM:

- ⚙️ **Core Architecture**
  - **Opaque (10-Year Build):** C++, Scala, Rust, Go & Python
  - **JVMAI / CJAE:** Pure Java 21 (Project Panama FFM + Virtual Threads)
- 🔒 **Silicon-Level TEEs**
  - **Opaque:** Intel SGX/TDX & NVIDIA Confidential Computing
  - **JVMAI / CJAE:** AWS Nitro Enclaves & GCP Confidential Space (AMD SEV & Intel TDX)
- ⚡ **Direct Hardware Syscalls**
  - **Opaque:** Heavy C++ / Rust SDK bridges
  - **JVMAI / CJAE:** Direct `/dev/nsm` & `AF_VSOCK` syscalls from Java—talking straight to the hardware
- 🧹 **Memory Zeroization**
  - **Opaque:** Enclave-isolated RAM
  - **JVMAI / CJAE:** Enclave RAM + off-heap `MemorySegment` zeroization (`fill(0)`)—zero plaintext left lingering on the heap
- 🚀 **Where JVMAI Goes Beyond Opaque**
  - **Opaque:** Complex custom SDKs & Python/Spark pipelines
  - **JVMAI / CJAE:** One-annotation `@ConfidentialAI` Spring Boot guard, hybrid ONNX/rule PII gateway & single-use OIDC AES-256-GCM contexts
- 📊 **AI & RAG Workloads**
  - **Opaque:** Encrypted Spark & XGBoost
  - **JVMAI / CJAE:** Off-heap vector RAG indexing with zero serialization overhead

Anthropic’s $300M exit validated the market. **JVMAI** redefines how it’s built—proving that revolutionary engineering on Java 21 replaces 10 years of C++ and Rust complexity with a single, unified runtime that speaks directly to the silicon.
---

## 💰 Economic Reality: Hardware Saturation vs. Cloud Sprawl

| Metric | Python Frameworks *(LangChain / CrewAI / FastAPI)* | JVMAI *(Java 21 / Spring Boot / Postgres / TEE)* |
| :--- | :--- | :--- |
| **Memory Utilization** | **High Overhead:** Forked worker processes duplicate runtimes and rapidly trigger out-of-memory errors. | **High Density:** 10,000+ concurrent tasks share a single, lean JVM footprint with minimal memory growth. |
| **API & I/O Latency Handling** | **Idle Resource Usage:** Synchronous/blocking calls lock OS threads during LLM token streaming. | **Zero-Waste Execution:** Java 21 Virtual Threads unmount during network I/O, saturating hardware capacity. |
| **Task Queueing & Backgrounding** | **External Dependencies:** Requires separate infrastructure (Redis, Celery, RabbitMQ) to manage jobs. | **In-Process Consolidation:** Full agent workflow orchestration and job queues run natively in one process. |
| **Security & Privacy** | **Vulnerable Runtimes:** Open to host-level inspection and memory snooping in standard cloud nodes. | **Hardware-Enforced TEE:** Encrypted memory via AMD SEV-SNP, Intel TDX, and AWS Nitro enclaves. |
| **Type Safety & Reliability** | **Runtime Type Errors:** Dynamic typing issues surface mid-execution during costly LLM calls. | **Compile-Time Safety:** Strongly typed Java contracts catch payload bugs before invoking paid LLM APIs. |

---

## 📊 Benchmarks & Proof of Performance

Tested under a simulated 500 ms LLM API latency profile:
* **Peak Throughput:** ~2,750 tasks/sec within a single JVM process.
* **Median Latency (p50):** 178.4 ms at 1,000 concurrent tasks.
* **Reliability:** 100% completion across 9,100 test tasks without connection timeouts.

👉 [Read the Complete JVMAI Benchmark Report (PDF)](https://github.com/open-tron-ai/OpenTron/blob/main/benchmarks/OpenTron_Benchmark_Executive_Summary.pdf)

---

## 🚀 Quick Links & Documentation

* **[Executive Summary](EXECUTIVE_SUMMARY.md)**
* **[Developer Architecture Diagram](DEVELOPER_ARCHITECTURE.md)**
* **[REST API Reference](API_REFERENCE.md)**

---

## 📄 License & Commercial Terms

This repository is source-available. The code is publicly visible for evaluation and review purposes only. No rights are granted to use, modify, distribute, or commercialize this software without explicit written permission from the author.

© 2026 Ermis & Roxana. All Rights Reserved.
