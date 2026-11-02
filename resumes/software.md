---
pagetitle: Waiton Suen - Software Engineering Resume
variant: Software
pdf-file: resume-software.pdf
description: Software engineering resume for Waiton Suen.
---

# Summary

Software engineer with 3+ years of C++ systems development and hands-on Go and Node.js backend experience. Builds virtual platform components, usage-limit and subscription services, and the regression tests behind them.

# Key Skills

**Languages:** Go, C++, Python, JavaScript\
**Backend & Data:** Node.js, REST APIs, MySQL, Redis\
**Systems & Tools:** Linux/WSL, SystemC, Git, Docker\
**Testing & Build:** pytest, CMake, SCons, Jenkins

# Professional Experience

::: {.resume-entry organization="Cadence Design Systems" dates="Jun 2025 - Present" role="Software Engineer" details="C++, Python, SystemC"}
Develop C++/SystemC virtual platform components and integration tests.

- Built PCIe and USB simulation components that run Linux and bare-metal/FreeRTOS software on a virtual platform, and extended its integration tests.
- Restored Linux networking in a virtual platform by tracing packet-processing and descriptor-handling defects; added regression tests for connectivity and data transfer.
- Raised DMA test coverage: lines **77.5% to 88.7%**, functions **83.6% to 97.5%**.
- Removed redundant payload copies and staging buffers from USB and storage data paths.
:::

::: {.resume-entry organization="AKC Code Next" dates="Jul 2025 - Nov 2025" role="Software Engineer, Part-time" details="Go, Node.js, MySQL, Redis"}
Built usage-limit, subscription, model-routing, and diagnostics features for an AI API platform; **19 of 23** authored pull requests merged.

- Built per-user request-window limits in Go with expiry resets and time-until-reset errors, and fixed token accounting (duplicate cache tokens, missing input tokens) so limits and reports matched real usage.
- Delivered subscription lifecycle features: expiry and renewal APIs, a scheduled daily quota refresh, and access-group sync with cache invalidation to keep account state consistent.
- Built model-mapping rules scoped globally or per API key, with Redis Lua scripts for atomic rule statistics, plus correlated, redacted request/response logging for streaming AI calls.
:::

::: {.resume-entry organization="Australian Semiconductor Technology Company (ASTC)" dates="Mar 2023 - Jun 2025" role="Software Engineer" details="C++, SystemC, Python"}
Developed and validated register-accurate C++/SystemC models for ARM-based SoC simulation.

- Integrated and validated 50+ IP and subsystem components across communication, memory, security, and timing domains, backed by Python validation scripts and regression tests.
- Migrated 3+ legacy codebases to updated source-control and build workflows, resolving dependency and compatibility issues across Linux and Windows environments.
- Refactored shared C++ interfaces to support model reuse across platform configurations.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
