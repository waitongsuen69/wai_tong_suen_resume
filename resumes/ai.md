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
**Engineering:** Linux, Docker, Git, CMake, Jenkins CI, SystemC, pytest\
**Testing:** regression and conformance suites, spec-traced tests, coverage analysis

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
Joined Australian Semiconductor Technology Company (ASTC) in 2023; ASTC was acquired by Cadence in 2025 and the role continued with the same team. Develop C++/Python virtual platform software, using LLM-based tools for spec extraction, coding and review.

- Ported a vision SoC SDK's OpenVX host emulation to a new major version so a deep-learning inference demo runs end to end on a virtual platform: replaced ~25 linked libraries with one build target, fixed host/guest memory-boundary bugs, and packaged a one-script reproducible build.
- Built a 39k-test conformance harness for the emulated vision API with expected-count baselines, automatic recovery and parallel test groups, and documented remaining failures for the next owner.
- Built a PCIe 6.4 root-complex model from a 2,000+ page spec, using an LLM pipeline to extract registers and requirements and ~147 spec-traced tests to verify the result; Linux detects an NVMe drive through it with MSI-X interrupts.
- Took over a stalled Linux networking bug cluster and turned a tester's prototype fixes into tested production fixes across command handling, register access and TX/RX paths, restoring ping, wget and SSH in under 3 weeks.
- Learned USB from scratch and in 7 weeks shipped device components that unmodified Linux drivers recognise; redesigned a shared C++ interface, with mocks and tests, to fix a bug spanning other teams' code.
- Drove a platform release months behind master across 4 tightly coupled repositories, integrating four colleagues' work and fixing CI out-of-memory failures.
- Turned a four-sentence requirement into an agreed scope and acceptance test before building, and kept follow-up suggestions in separate tickets instead of growing the change.
- Split cross-repository features into slices (device model, controller fix, integration test) that merged together, so dependent tests never broke, and tracked deferred items as tickets with a recorded reason.
- Built Python validation scripts and regression tests for 50+ C++ simulation components, and migrated 3+ legacy codebases to updated build and CI workflows.
:::

# Education

::: {.resume-entry organization="University of Adelaide" dates="2020 - 2023" role="Bachelor of Computer Science"}
:::
