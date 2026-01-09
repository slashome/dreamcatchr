# Dreamcatchr ✨

**Dreamcatchr** helps you organize and share your shopping ideas, all in one place.

> **Make your wishes come true.**  
> *(Alternative baseline: “Don’t lose another wish.” / “Save every wish.” / “Turn ideas into purchases.”)*

---

## What is Dreamcatchr?

Dreamcatchr is an app designed to centralize all your wishes and shopping ideas.
Create collections, save products, organize them the way you like, and share them with friends or family.

---

## Monorepo Overview

This repository is organized as a **monorepo** to share code across mobile, desktop, and backend apps, powered by **Nx**.

- `apps/` contains deployable applications (API, mobile, desktop, etc.)
- `packages/` contains reusable libraries (types, core domain, UI, SDK, configs...)
- `docs/` contains documentation (architecture, runbooks, onboarding, ADRs)
- `fixtures/` contains shared mock data and factories
- `tooling/` contains scripts, generators, and infra-related tooling

---

## Repository Structure

```txt
repo/
├─ apps/
│  ├─ api/                 # backend (NestJS/Fastify)
│  ├─ mobile/              # Expo React Native
│  ├─ desktop/             # Tauri + React
│  ├─ web/                 # (optional) Next.js / Vite
│  └─ admin/               # (optional) backoffice
│
├─ packages/
│  ├─ ui/                  # shared design system
│  ├─ core/                # shared business logic (domain)
│  ├─ api-client/          # shared API SDK (tRPC/REST)
│  ├─ types/               # shared types (DTOs, models)
│  ├─ config/              # shared lint/ts/prettier/env configs
│  ├─ validation/          # shared schemas (Zod/Yup)
│  ├─ analytics/           # shared event tracking conventions
│  └─ test-utils/          # shared test helpers, mocks, factories
│
├─ tooling/
│  ├─ scripts/             # internal scripts (build, release, CI helpers)
│  ├─ generators/          # scaffolding templates
│  └─ docker/              # Docker-related utilities
│
├─ docs/
│  ├─ architecture/        # ADRs + diagrams
│  ├─ runbooks/            # production procedures (incidents, migrations)
│  ├─ api/                 # API docs + conventions
│  ├─ product/             # product specs, flows
│  ├─ onboarding/          # getting started docs
│  └─ decisions/           # Architecture Decision Records (ADRs)
│
├─ fixtures/
│  ├─ data/                # JSON/CSV sample datasets
│  ├─ api/                 # mocked API payloads/responses
│  ├─ images/              # shared test images
│  └─ factories/           # shared factories (faker)
│
├─ configs/
│  ├─ eslint/              # lint rules
│  ├─ tsconfig/            # tsconfig base + variants
│  ├─ prettier/
│  └─ commitlint/
│
├─ tests/
│  ├─ e2e/                 # end-to-end tests
│  ├─ contract/            # API contract tests
│  └─ perf/                # performance / load tests
│
├─ .github/
│  ├─ workflows/           # CI/CD
│  └─ ISSUE_TEMPLATE/
│
├─ .vscode/                # shared IDE settings
├─ .env.example            # global environment template
├─ README.md               # you are here
├─ nx.json
├─ pnpm-workspace.yaml
└─ package.json
```

---

## Getting Started

### Requirements
	•	Node.js (LTS recommended)
	•	pnpm
	•	(optional) Docker for local backend dependencies

### Install dependencies
```bash
  pnpm install
```

---

## Development

Run all apps in dev mode
```bash
pnpm dev
```

Run a specific app
```bash
pnpm --filter api dev
pnpm --filter mobile dev
pnpm --filter desktop dev
```

## Lint
```bash
pnpm lint
```

## Typecheck
```bash
pnpm typecheck
```

## Test
```bash
pnpm test
```
