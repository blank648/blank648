### Adrian Diaconescu
Final-year BSc Student in **Computer Science & Information Technology (CTI, 240 ECTS)** at the **University of Bucharest** · Fall 2027 MSc Applicant (Autonomous Systems, Distributed Systems & Formal Software Engineering).

---

### Research & Flagship Engineering Pillars

| Project | Domain & Stack | Key Verified Highlights | Status |
|---|---|---|---|
| **TalOS** *(BSc Thesis)* | Autonomous Multi-Robot Navigation · C++20, PyTorch, ONNX Runtime, ROS 2 Humble, Docker ARM64 | `0.050 ms` median ONNX inference (`arm64`); `98.8–99.2%` success at `N=5` (`0.00%` robot-robot collisions); `84.75–88.50%` zero-shot `N=10`; `36/36` `colcon` tests. | Private until **Jan 2027** (technical summary available in application portal) |
| **AEGIS** *(Formal Methods)* | Conflict-Zone Safety Kernel · PlusCal / TLA+ (TLC), C++20 (`TSan`), Rust (`Loom`) | Exhaustively model-checked (`1,617` states, `663` distinct, depth `13`); caught `ReleaseOnExpiry` trace at depth `8`; zero-race dual C++20 & Loom-verified Rust kernels. | Integrated with **TalOS** (public release planned **Jan 2027**) |
| **[market-data-processor](https://github.com/blank648/market-data-processor)** | Low-Latency Systems · Modern C++20, Lock-Free SPSC, `std::thread` + `mdp::StopToken`, Google Benchmark, GTest | `323.8M items/s` sequential ring buffer (`467.3M` burst); `150,001 book_ticks/s` sustained (`0.00%` drops); `410 ns` single-tick / `27.9 ns`/snapshot amortized; `107` tests (`96.2%` line cov.); `ASan`/`UBSan` CI passing & `TSan` `25/25` local. | **Public** |
| **[ophthacloud](https://github.com/blank648/ophthacloud)** | Modular Enterprise Backend · Java 21, Spring Modulith, PostgreSQL 16, Keycloak, React/TS | `12` DDD bounded contexts, `ArchUnit` boundaries, Outbox events; 3-engineer clinical extension (`16` stories / `89 SP`, PostgreSQL `btree_gist` exclusion, `14.58 ms` `pg_trgm`, append-only GDPR Art. 9 trigger, WCAG 2.1 AA). | **Public** *(active 2026 dev until Feb 2027)* |

---

### Core Technical Stack

* **Languages:** `C++20` · `Python` · `Java 21` · `Rust` · `SQL` · `PlusCal / TLA+` · `Go`
* **Systems & Robotics:** `ROS 2 Humble` · `ONNX Runtime` · `PyTorch` · `pybind11` · Lock-Free SPSC (`alignas(64)`, `acquire`/`release`) · Embedded ARM64 (NXP i.MX95) & STM32 (DAC, hardware watchdog) · EKF 6D / Nav2 AMCL
* **Verification & Architecture:** `TLA+ / TLC` · `Rust Loom` · `ASan / UBSan / TSan` · `GoogleTest / Google Benchmark` · `ArchUnit` · `Testcontainers` · `Spring Modulith (DDD)` · `PostgreSQL 16` · `Docker`

---

### Contact

[![Email](https://img.shields.io/badge/Email-adrian.diaconescu%40s.unibuc.ro-0b4f8a?style=flat&logo=gmail&logoColor=white)](mailto:adrian.diaconescu@s.unibuc.ro)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adrian%20Diaconescu-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/adrian-diaconescu-a084a3177)
