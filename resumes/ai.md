---
pagetitle: Waiton Suen - AI-Fluent Software Engineer Resume
variant: AI
pdf-file: resume-ai.pdf
description: AI-focused software engineering resume for Waiton Suen.
---

# Summary

Software engineer with 3+ years across C++ systems and Go/Node.js backend services, who works AI-first: uses AI coding assistants (Claude Code, Codex, GitHub Copilot) from planning through implementation, refactoring and review, and verifies every AI-generated change with tests and code review. Built production features for a streaming LLM API platform serving ~2,000 users.

**Work rights:** Full Australian work rights (Subclass 485); permanent residency (Subclass 191) lodged; no sponsorship required. Based in Adelaide and open to relocation anywhere in Australia.

# Key Skills

**AI & LLM:** Claude Code, Codex, GitHub Copilot, AI-assisted code review, streaming LLM API services, token accounting\
**Languages:** Go, C++, Python, JavaScript\
**Backend & Data:** Node.js, REST APIs, React, Vue, MySQL, Redis\
**Engineering:** Linux, Docker, Git, CMake, Jenkins CI, SystemC, pytest, regression testing

# Professional Experience

::: {.resume-entry organization="AKC Code Next" dates="Jul 2025 - Nov 2025" role="Software Engineer (Part-time side role, alongside full-time role)" details="Go, Node.js, React, Redis, MySQL"}
AI API platform serving streaming LLM requests for ~**2,000 users**; **19 of 23** PRs merged.

- Built per-user request-window limits in Go with expiry resets, and fixed token accounting (double-counted cache tokens, missing input tokens) so limits matched real LLM usage.
- Added correlated request/response logging for streaming AI calls with sensitive-field redaction, and secure log export with input validation.
- Built usage telemetry: per-key time-series metrics (requests, tokens, cost) and dashboard aggregation.
- Delivered subscription expiry/renewal APIs, a scheduled daily quota refresh, and access-group sync with cache invalidation.
- Used AI coding assistants for planning and implementation, and wrote the upstream-upgrade migration plan, comparing approaches and splitting work into reviewable changes.
:::

::: {.resume-entry organization="Cadence Design Systems (formerly ASTC)" dates="Mar 2023 - Present" role="Software Engineer" details="C++, Python, SystemC"}
Joined Australian Semiconductor Technology Company (ASTC) in 2023; ASTC was acquired by Cadence in 2025 and the role continued with the same team.

- Traced a Linux networking failure on a virtual platform to packet-processing and descriptor-handling defects; fixed them and added connectivity and data-transfer regression tests.
- Built PCIe and USB simulation components that run Linux and bare-metal/FreeRTOS software, and extended the platform's integration test suite.
- Raised DMA test coverage: lines **77.5% to 88.7%**, functions **83.6% to 97.5%**.
- Built Python validation scripts and regression tests to integrate and verify 50+ C++ simulation components across communication, memory, security, and timing domains.
- Migrated 3+ legacy codebases to updated source-control, build, and CI configurations, resolving dependency and compatibility issues across Linux and Windows.
- Refactored shared C++ interfaces for reuse across platform configurations.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
