---
pagetitle: Waiton Suen - Embedded Systems Resume
variant: Embedded
pdf-file: resume-embedded.pdf
description: Embedded systems and SystemC resume for Waiton Suen.
---

# Summary

C++/SystemC engineer with 3+ years building virtual platforms for ARM-based SoCs. Develops PCIe, USB, and DMA peripheral models, brings up Linux and bare-metal/FreeRTOS software on them, and builds the regression tests that validate them.

**Work rights:** Full Australian work rights (Subclass 485); permanent residency (Subclass 191) lodged; no sponsorship required. Based in Adelaide and open to relocation anywhere in Australia.

# Key Skills

**Programming:** C++, Python\
**Systems & Protocols:** SystemC, ARM SoCs, PCIe, USB, DMA\
**Platforms & Tools:** Linux/WSL, bare-metal/FreeRTOS, Git, Docker\
**Testing & Build:** pytest, CMake, SCons, Jenkins

# Professional Experience

::: {.resume-entry organization="Cadence Design Systems (formerly ASTC)" dates="Mar 2023 - Present" role="Software Engineer" details="C++, SystemC, Python"}
Joined Australian Semiconductor Technology Company (ASTC) in 2023; ASTC was acquired by Cadence in 2025 and the role continued with the same team. Develop C++/SystemC virtual platform components and integration tests.

- Built a reusable PCIe simulation component and integrated it into a Linux-bootable virtual platform; extended integration tests.
- Developed USB simulation components running bare-metal/FreeRTOS examples; resolved controller defects during platform bring-up.
- Restored Linux networking in a virtual platform by tracing packet-processing and descriptor-handling defects; added regression tests for connectivity and data transfer.
- Raised DMA test coverage: lines **77.5% to 88.7%**, functions **83.6% to 97.5%**.
- Removed redundant payload copies and staging buffers from USB and storage data paths.
- Integrated and validated 50+ IP and subsystem models across communication, memory, security, and timing domains, backed by Python validation scripts and regression tests.
- Migrated 3+ legacy codebases to updated source-control and build workflows, resolving dependency and compatibility issues across Linux and Windows environments.
- Refactored shared model interfaces to support reuse across virtual platform configurations.
:::

::: {.resume-entry organization="AKC Code Next" dates="Jul 2025 - Nov 2025" role="Software Engineer (Part-time side role, alongside full-time role)" details="Go, Node.js, Redis"}
Built usage-limit and diagnostics features for an AI API platform.

- Built per-user request limits in Go and fixed token accounting so limits matched real usage.
- Added atomic Redis Lua rule counters and redacted, correlated logs for streaming AI calls.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
