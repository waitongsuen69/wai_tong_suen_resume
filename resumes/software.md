---
pagetitle: Waiton Suen - Software Engineering Resume
variant: Software
pdf-file: resume-software.pdf
description: Software engineering resume for Waiton Suen.
---

# Summary

Software engineer with 3+ years of C++ systems development and hands-on Go and Node.js backend experience. Debugs across Linux, drivers, build and CI; ships cross-repository releases; and builds the regression and conformance tests that keep software working, alongside usage-limit and subscription services for an AI API platform.

**Work rights:** Full Australian work rights (Subclass 485); permanent residency (Subclass 191) lodged; no sponsorship required. Based in Adelaide and open to relocation anywhere in Australia.

# Key Skills

**Languages:** Go, C++, Python, JavaScript\
**Backend & Data:** Node.js, REST APIs, MySQL, Redis (Lua scripts), scheduled jobs\
**Systems & Tools:** Linux/WSL, networking (TCP/IP), SystemC, GDB, Git, Docker\
**Testing & Build:** pytest, regression and conformance suites, coverage analysis, CMake, SCons, Jenkins CI

# Professional Experience

::: {.resume-entry organization="Cadence Design Systems (formerly ASTC)" dates="Mar 2023 - Present" role="Software Engineer" details="C++, Python, SystemC"}
Joined Australian Semiconductor Technology Company (ASTC) in 2023; ASTC was acquired by Cadence in 2025 and the role continued with the same team. Build and test C++/Python simulation software that runs real Linux and embedded software stacks.

- Took over a stalled Linux networking bug cluster (link flapping every 1-2 s, failed ping/wget): turned a tester's prototype fixes into tested production fixes across command handling, register access and TX/RX paths, including IPv6/UDP and multi-descriptor frames, restoring ping, wget and SSH in under 3 weeks.
- Drove a platform release whose branch was months behind master: measured the gap per repository, kept risky components out of scope, staged dependency upgrades across 4 tightly coupled repositories, and integrated four colleagues' work into one reviewed release.
- Fixed CI out-of-memory failures by regrouping parallel test workers, added a boot regression test that fails on unexpected console output, and filed reproducible hang reports with a logging switch so the owning team could fix them.
- Ported a vision SDK's host-emulation layer to a new major version: replaced ~25 separately linked libraries with one build target, fixed host/guest memory-boundary bugs, and packaged it as a one-script reproducible build with a setup guide.
- Built a 39k-test conformance harness with expected-count baselines, automatic recovery and parallel test groups, and documented remaining failures for the next owner.
- Learned USB from scratch and in 7 weeks shipped device components that unmodified Linux drivers recognise, verified with filesystem round-trip tests; redesigned a shared C++ interface, with mocks and tests, to fix a bug spanning other teams' code.
- Turned a four-sentence requirement into an agreed scope and acceptance test, then built a spec-driven component with ~147 tests, each traced to a section of a 2,000+ page standard.
- Shipped two customer releases of an SoC integration package with Python bindings, delivering a requested multi-device I2C feature 8 days after the customer asked.
- Built Python validation scripts and regression suites for 50+ components, and migrated 3+ legacy codebases to updated build and CI workflows on Linux and Windows.
- Raised DMA test coverage: lines **77.5% to 88.7%**, functions **83.6% to 97.5%**.
:::

::: {.resume-entry organization="AKC Code Next" dates="Jul 2025 - Nov 2025" role="Software Engineer (Part-time side role, alongside full-time role)" details="Go, Node.js, MySQL, Redis"}
Built usage-limit, subscription, model-routing, and diagnostics features for an AI API platform; **19 of 23** authored pull requests merged.

- Built per-user request-window limits in Go with expiry resets and time-until-reset errors, and fixed token accounting (duplicate cache tokens, missing input tokens) so limits and reports matched real usage.
- Delivered subscription lifecycle features: expiry and renewal APIs, a scheduled daily quota refresh, and access-group sync with cache invalidation to keep account state consistent.
- Built model-mapping rules scoped globally or per API key, with Redis Lua scripts for atomic rule statistics, plus correlated, redacted request/response logging for streaming AI calls.
- Built usage telemetry (per-key time-series metrics for requests, tokens and cost) and a secure log export with input validation.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
