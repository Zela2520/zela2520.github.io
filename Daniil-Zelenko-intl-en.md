# Daniil Zelenko

**Fullstack Tech Lead** | Moscow, Russia · Open to relocation · Requires a work visa

[sugarbearzela@gmail.com](mailto:sugarbearzela@gmail.com) · [+7 916 555-50-55](tel:+79165555055) · [LinkedIn](https://www.linkedin.com/in/daniil-zelenko-610219281/) · [GitHub](https://github.com/Zela2520) · [Portfolio](https://zela2520.github.io/en)

---

Senior fullstack engineer acting as tech lead, 6 years in fintech, EdTech and GenAI. At Sber, I lead the IDP Studio frontend team of 3–4: planning, releases, architecture and quality; the platform redesign shipped on schedule along with 6 product areas. Previously led a frontend team of 3 in EdTech. I run technical interviews and mentor at VK Education.

## Skills

**Frontend:** React, TypeScript, Next.js, RTK Query, TanStack Query, GraphQL

**Backend:** Node.js, NestJS, Strapi, Python / FastAPI, PostgreSQL, MongoDB, Redis

**Quality & delivery:** Vitest, MSW, Playwright, Docker, GitLab CI

**Architecture & AI:** FSD, microfrontends, SSE, Claude Code, Codex, subagents, MCP

## Experience

### Senior Fullstack Developer · Sberbank · Dec 2025 – Present

IDP Studio at Sberbank, Russia's largest bank: a no-code platform for RAG scenarios and LLM skills built on GigaChat, Sber's large language model. Joined through an internal transfer from SberTech.

- Lead a frontend team of 3–4 engineers: sprints, releases and hotfixes. The platform redesign shipped on schedule in Q2 2026, and we delivered 6 product areas, including GenAI and document OCR.

- Set the frontend architecture for the redesign (Feature-Sliced Design) and enforced it with a CI gate on jscpd, knip and dependency-cruiser, so the team stops adding duplicates, dead code and layer violations.

- Restored the team's test pipeline: brought 4,155 dormant unit tests back into CI, cut the full release run from 650 to 277 s, and related tests now run on every commit in ~10 s.

- Built an MSW mock layer shared by local development, unit and e2e tests. Revived Playwright e2e: instead of one working scenario out of four, deterministic tests now run on every pull request and smoke tests hit the stand nightly and after deployments.

- Introduced AI-assisted development with Claude Code and Codex and a spec-driven process to the team, with 16 features delivered through specs; set up AI review of merge requests with inline comments ranked by severity.

- Brought SSE streaming of LLM agent responses to production: events render as they are generated, reasoning steps keep their order, and an inactivity timeout closes the connection with a clear error.

- Run technical interviews for frontend engineers and mentor new team members.

- Built BI cold storage archive export and embedded Superset dashboards on FastAPI, caching guest tokens in Redis.

- Built the team's AI toolkit: project rules (CLAUDE.md, AGENTS.md), shared subagents, skills, hooks and MCP; taught the engineers to run tasks with parallel agents in git worktrees.

**Stack:** React, TypeScript, Redux Toolkit, RTK Query, Vite, Vitest, MSW, Playwright, Storybook, Python, FastAPI, PostgreSQL, Redis.

### Fullstack Developer · SberTech · Sep 2023 – Nov 2025

Sber's in-house technology company: a data replication admin panel and a data integrator.

- Chose the stack and built the replication service admin panel frontend from scratch, comparing libraries by issues, vulnerabilities, bundle size and usability.

- Moved the data integrator to microfrontends: teams deploy their modules independently.

- Introduced Feature-Sliced Design and moved the interfaces from MUI to Sber's corporate design system: task lead time dropped by 20%.

- Achieved 90% unit test coverage for the integrator; production bugs were reduced by half.

- Migrated the build from Webpack to Vite (tree shaking, minification, code splitting): production builds became 5–6 times faster and initial load 3 times faster.

- Mentored junior developers through code review and architecture guidance.

**Stack:** React, TypeScript, Redux Toolkit, TanStack Query, Vite, Webpack, Express, Docker.

### Frontend Developer, Team Lead frontend · NEXTEPIC · Sep 2021 – Sep 2023

An EdTech online course platform on Next.js: courses, video, quizzes.

- Led a frontend team of 3 developers; split the frontend into course, video and quiz modules, so new features ship 1.5–2 times faster.

- Introduced feature toggles: hypotheses are tested without a release, twice as fast.

- Moved the course module from REST to GraphQL and Apollo Client: course pages load 68% faster, in 1.2 s; sign-up conversion grew by 25%.

- Moved course pages to ISR and on-demand SSG: organic traffic grew by 15% and MAU retention by 26%.

- Built an interactive course dashboard with progress tracking and real-time WebSocket recommendations: conversion grew by 18%.

**Stack:** Next.js, TypeScript, GraphQL, Apollo, Node.js, WebSocket, Storybook.

### Frontend Developer · Innotech Group · Sep 2020 – Sep 2021

Customer portal of a digital banking platform.

- Added offline support and push notifications to the customer account area, increasing DAU by 6%.

- Optimised Webpack: lazy loading, code splitting, minification of fonts, styles and images. Initial load became 16% faster.

**Stack:** React, Redux, TypeScript, Webpack, Nginx.

## Project · freelance, 2025 – Present

- **Enjoy Toys** — an online store of craft workshops, built solo from scratch: catalogue, cart, social sign-in. Next.js, Strapi, PostgreSQL, S3 · [enjoy-toys.store](https://enjoy-toys.store/)

## Education & languages

**Bauman Moscow State Technical University** · 2016–2021 · Bachelor's in Refrigeration, Cryogenic Engineering and Air Conditioning

**VK Education** · graduate and mentor in frontend development and Django

**Languages:** Russian — native; English — B1 (CEFR)
