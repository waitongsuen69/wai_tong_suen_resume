---
pagetitle: Waiton Suen - Embedded Systems Resume
variant: Embedded
pdf-file: resume-embedded.pdf
description: Embedded systems and SystemC resume for Waiton Suen.
---

# Summary

C++/SystemC engineer with 3+ years building virtual platforms for Arm-based SoCs. Develops PCIe, USB, Ethernet and DMA peripheral models and Cortex-M integrations, brings up Linux and bare-metal/FreeRTOS software on them, debugs across driver, protocol and model layers, and builds the regression tests that keep them working.

**Work rights:** Full Australian work rights (Subclass 485); permanent residency (Subclass 191) lodged; no sponsorship required. Based in Adelaide and open to relocation anywhere in Australia.

# Key Skills

**Programming:** C++ (C++14/17), Python, Go\
**Systems & Protocols:** SystemC/TLM, Arm Cortex-A/M, GIC, PCIe, USB (EHCI/xHCI), Ethernet, I2C, GPIO, DMA\
**Platforms & Tools:** Linux/WSL, bare-metal/FreeRTOS, GDB, Git, Docker\
**Testing & Build:** pytest, regression and conformance suites, coverage analysis, CMake, SCons, Jenkins CI

# Professional Experience

::: {.resume-entry organization="Cadence Design Systems (formerly ASTC)" dates="Mar 2023 - Present" role="Software Engineer" details="C++, SystemC, Python"}
Joined Australian Semiconductor Technology Company (ASTC) in 2023; ASTC was acquired by Cadence in 2025 and the role continued with the same team. Develop C++/SystemC virtual platform models and integration tests for Arm-based SoCs.

- Learned USB from scratch and in 7 weeks shipped HID and mass-storage (Bulk-Only/SCSI) device models that unmodified Linux drivers and bare-metal/FreeRTOS SDK examples enumerate; USB3 storage passes raw-block and ext4 round-trip tests.
- Fixed the EHCI, xHCI and Type-C controller bugs those devices exposed, including xHCI address assignment: added an address-assigned notification to the shared USB interface and honoured the Block Set Address flag.
- Built a PCIe 6.4 ECAM root-complex model that Linux enumerates with an NVMe endpoint and MSI-X routed to the Arm GIC ITS, verified by ~147 spec-traced tests; fixed a bus-routing bug that duplicated devices in `lspci` and worked around a framework gap so MSI-X carries the right requester ID.
- Restored Linux Ethernet on an Arm SoC platform, turning a tester's prototype fixes into tested fixes for controller command handling, XPCS writes, PHY registers and TX/RX descriptor paths in under 3 weeks; decided register by register where the model follows the spec or the hardware, and documented the exceptions.
- Wrapped a full Cortex-M microcontroller model for a legacy SystemC environment with transaction-level I2C/GPIO, GDB access, ELF loading and Python bindings; shipped two customer releases, adding multi-slave I2C 8 days after the request.
- Drove an automotive platform release across 4 tightly coupled repositories, integrating four colleagues' work; fixed CI out-of-memory failures, added a boot regression test, and filed reproducible CPU-core hang reports with a logging switch for the core team.
- Ported a vision SoC SDK's OpenVX host emulation to a new major version so a deep-learning demo runs on the virtual platform, backed by a 39k-test conformance harness with automatic recovery.
- Turned a four-sentence requirement into an agreed root-complex-only scope and a Linux + NVMe acceptance test, and rewrote the limitations and specification pages for customer-facing docs.
- Split cross-repository features into slices (device model, controller fix, integration test) that merged together, so dependent tests never broke, and tracked deferred items as tickets with a recorded reason.
- Integrated and validated 50+ IP and subsystem models with Python validation scripts and regression tests; raised DMA test coverage: lines **77.5% to 88.7%**, functions **83.6% to 97.5%**.
:::

::: {.resume-entry organization="AKC Code Next" dates="Jul 2025 - Nov 2025" role="Software Engineer (Part-time side role, alongside full-time role)" details="Go, Node.js, Redis"}
Built usage-limit, subscription and diagnostics features for an AI API platform; **19 of 23** authored pull requests merged.

- Built per-user request-window limits in Go and fixed token accounting (duplicate cache tokens, missing input tokens) so limits matched real usage.
- Added atomic Redis Lua rule counters, a scheduled daily quota refresh, and redacted, correlated logs for streaming AI calls.
- Delivered subscription expiry and renewal APIs and access-group sync with cache invalidation to keep account state consistent.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
