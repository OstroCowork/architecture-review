# SOLID & Architecture Deep Review (`architecture-review`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-prompts-7c3aed.svg)](https://marketplace.ostrojs.com/prompts/architecture-review)
[![Category](https://img.shields.io/badge/Category-architecture-f59e0b.svg)](https://marketplace.ostrojs.com/prompts/architecture-review)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/prompts/architecture-review)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fprompts-1f2937.svg)](https://github.com/OstroCowork/architecture-review)

Comprehensive architecture, SOLID compliance, coupling, line-budget, and performance audit for a module or repository.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`prompt.json`](./prompt.json) | Canonical prompt manifest, variables schema, governance fields, and repository metadata |
| [`PROMPT.md`](./PROMPT.md) | Prompt template governing architectural and SOLID review criteria |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Variables & Governance

- **Extension Type:** `prompts` (`architecture`)
- **Publisher Tier:** `official_optional` · **Audience:** `system_only` · **Removable:** `true`
- **Invocation:** `@prompts:architecture-review`

| Variable | Required | Purpose |
| :--- | :--- | :--- |
| `scope` | Declared in `variables` | Target module, directory, or repository scope to audit |

---

## Structured Prompt Blueprint & Review Criteria (`PROMPT.md`)

1. **Single Responsibility & Cohesion**
   - Check Single Responsibility adherence, file line budgets, and module cohesion.
2. **Hygiene & Anti-Patterns**
   - Identify any `any` casts, hardcoded config constants, duplicated logic, or missing error boundaries.
3. **Runtime & Resource Safety**
   - Verify caching behavior, async concurrency safety, and memory cleanup.
4. **Prioritized Actionable Report**
   - Output findings categorized by severity (`Critical` / `High` / `Medium`) with exact file links and concrete refactoring steps.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/prompts/architecture-review](https://marketplace.ostrojs.com/prompts/architecture-review)
- **Repository:** [https://github.com/OstroCowork/architecture-review](https://github.com/OstroCowork/architecture-review)
- **Issues:** [https://github.com/OstroCowork/architecture-review/issues](https://github.com/OstroCowork/architecture-review/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
