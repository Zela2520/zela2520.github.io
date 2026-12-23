# Daniil Zelenko

**Fullstack Tech Lead** | Moscow, Russia · remote

[sugarbearzela@gmail.com](mailto:sugarbearzela@gmail.com) · [+7 916 555-50-55](tel:+79165555055) · [Telegram](https://t.me/zela28)

[Portfolio](https://zela2520.github.io/en) · [GitHub](https://github.com/Zela2520)

---

Senior fullstack engineer acting as tech lead, 6 years in fintech, EdTech and GenAI. At Sber, I lead the IDP Studio frontend team of 3–4: planning, releases, architecture and quality; the platform redesign shipped on schedule along with 6 product areas. Previously led a frontend team of 3 in EdTech. I run technical interviews and mentor at VK Education.

## Experience

## Sberbank

**Senior Fullstack Developer** | December 2025 — present

Building IDP Studio, a no-code platform for designing, evaluating and shipping RAG scenarios and GigaChat-based LLM skills to production; I lead its frontend team of 3–4 engineers. Joined through an internal transfer from SberTech.

- Lead a frontend team of 3–4 engineers: sprints, releases and hotfixes. The platform redesign shipped on schedule in Q2 2026, and we delivered 6 product areas, including GenAI, IDP OCR and Universal Agent.

- Set the frontend architecture for the redesign (Feature-Sliced Design) and enforced it with a CI gate on jscpd, knip and dependency-cruiser, so the team stops adding duplicates, dead code and layer violations.

- Restored the team's test pipeline: brought 4,155 dormant unit tests back into CI, cut the full release run from 650 to 277 s, and related tests now run on every commit in ~10 s.

- Built an MSW mock layer shared by local development, unit and e2e tests. Revived Playwright e2e: instead of one working scenario out of four, deterministic tests now run on every pull request and smoke tests hit the stand nightly and after deployments.

- Aligned frontend and backend contracts: mapped 14 backend status sets to a 17-value domain vocabulary at the API boundary and found 6 contract mismatches.

- Introduced AI-assisted development with Claude Code and Codex and a spec-driven process to the team, with 16 features delivered through specs; set up AI review of merge requests with inline comments ranked by severity.

- Laid the groundwork for the redesign on design system v2 (tokens, light and dark themes) and built shared components for the whole team: a chat with a code viewer for the GenAI/RAG interface, FileTree, notifications and an error page.

- Brought SSE streaming of LLM agent responses to production: events render as they are generated, reasoning steps keep their order, and an inactivity timeout closes the connection with a clear error.

- Run technical interviews for frontend engineers and mentor new team members.

- Built BI cold storage archive export and embedded Superset dashboards on FastAPI, caching guest tokens in Redis.

- Built the team's AI toolkit: project rules (CLAUDE.md, AGENTS.md), shared subagents, skills, hooks and MCP; taught the engineers to run tasks with parallel agents in git worktrees.

**Stack:** React, TypeScript, Vite, Nx, Redux Toolkit, RTK Query, Tailwind CSS, shadcn/ui, React Hook Form, SSE, Vitest, MSW, Playwright, Storybook, Python, FastAPI, PostgreSQL, Redis, GitLab CI, Jenkins, Claude Code, Codex.

## SberTech

**Fullstack Developer** | September 2023 — November 2025

Built the frontend of a data replication admin panel from scratch. Developed the data integrator, its architecture and its move to the corporate design system.

- Chose the stack and built the replication service admin panel frontend from scratch, comparing libraries by issues, vulnerabilities, bundle size and usability.

- Moved the data integrator to microfrontends: teams deploy their modules independently.

- Introduced Feature-Sliced Design and moved the interfaces from MUI to the corporate SDS design system: task lead time dropped by 20%.

- Achieved 90% unit test coverage for the integrator; production bugs were reduced by half.

- Migrated the build from Webpack to Vite (tree shaking, minification, code splitting): production builds became 5–6 times faster and initial load 3 times faster.

- Introduced lazy loading with React.lazy and Suspense, prefetching and TanStack Query caching: page transitions became twice as fast.

- Implemented backward-compatible hybrid authentication; maintained the admin panel's Node.js / Express layer and the service's Docker build.

- Mentored junior developers through code review and architecture guidance.

**Stack:** React, TypeScript, Redux Toolkit, Zustand, TanStack Query, Webpack, Vite, OpenAPI, MUI, SDS, React Hook Form, Express, Docker.

## NEXTEPIC

**Frontend Developer, Team Lead frontend** | September 2021 — September 2023

An EdTech online course platform with tens of thousands of Next.js pages: courses, video, quizzes, SSR and SEO.

- Led a frontend team of 3 developers; split the frontend into course, video and quiz modules, so new features ship 1.5–2 times faster.

- Created a Storybook design system with tests and documentation: new screens are built 30% faster.

- Introduced feature toggles: hypotheses are tested without a release, twice as fast.

- Moved the course module from REST to GraphQL and Apollo Client: course pages load 68% faster, in 1.2 s; sign-up conversion grew by 25%.

- Built a Node.js BFF with a GraphQL schema over platform services, aggregating course and lesson data for the client.

- Moved course pages to ISR and on-demand SSG: organic traffic grew by 15% and MAU retention by 26%.

- Built an interactive course dashboard with progress tracking and real-time WebSocket recommendations: conversion grew by 18%.

**Stack:** Next.js, TypeScript, TanStack Query, WebSocket, Node.js, GraphQL, Apollo Server, Apollo Client, Tailwind CSS, Storybook, Docker.

## Innotech Group

**Frontend Developer** | September 2020 — September 2021

Customer portal of a digital banking platform.

- Added offline support and push notifications to the customer account area, increasing DAU by 6%.

- Migrated the codebase to TypeScript and refactored it.

- Optimized Webpack: lazy loading, code splitting, minification of fonts, styles and images. Initial load became 16% faster.

- Virtualized the transactions table with react-window: the interface became faster and browser memory usage dropped by 10%.

- Set up CI/CD and Nginx serving and took over part of the DevOps work.

**Stack:** React, Redux, TypeScript, Axios, OpenAPI, react-window, Formik, Webpack, ESLint, Nginx.

## Freelance

**Fullstack Developer** | 2025 — present

Single-handedly designed, built and launched two projects from scratch: the Enjoy Toys online store of crochet workshops and the Hajime music label website.

- Enjoy Toys (enjoy-toys.store) is an online store of toy crochet workshops: catalog, workshop pages, cart, and a personal account with purchases and favorites.

- Enjoy Toys: Next.js on the frontend, Strapi and PostgreSQL on the backend, VK ID sign-in, media in S3-compatible storage, a strict Content Security Policy, and SEO.

- Hajime is a music label website: artists, releases, concerts, videos and catalog search.

- Hajime: Next.js on the frontend, NestJS and MongoDB on the backend, images and media served through a custom API, deployed on a VPS behind Nginx.

- I build both projects with Claude Code and Codex agents: specs, code, tests and review stay under my control. Each project has its own agents and rules (CLAUDE.md, AGENTS.md), and frontend and backend tasks run in parallel in separate git worktrees.

**Stack:** Next.js, React, TypeScript, NestJS, Strapi, PostgreSQL, MongoDB, S3, Nginx, Claude Code, Codex.

## Skills

**Frontend:** TypeScript, JavaScript ES2023+, React, Next.js, Redux Toolkit, RTK Query, TanStack Query, Zustand, React Hook Form, HTML, CSS.

**APIs & data:** REST API, OpenAPI, GraphQL, Apollo Client, WebSocket, SSE.

**Backend:** Node.js, NestJS, Express, Python, FastAPI, PostgreSQL, MongoDB, Redis, Strapi.

**Design systems:** Tailwind CSS, shadcn/ui, Radix UI, MUI, Ant Design, Storybook, Figma, Emotion, SCSS Modules.

**Quality & delivery:** Vitest, Jest, React Testing Library, MSW, Playwright, ESLint, SonarQube, Vite, Webpack, Nx, Docker, GitLab CI, Jenkins, Linux.

**Architecture:** FSD, Microfrontends, Monorepos.

**AI-assisted development:** Claude Code, Codex, Subagents, Skills, Hooks, MCP, Git worktrees, CLAUDE.md / AGENTS.md, Spec-driven, AI code review.

## Education & languages

**Bauman Moscow State Technical University · 2016–2021**

Bachelor's degree in Refrigeration, Cryogenic Engineering and Air Conditioning. Moscow, Russia.

**VK Education** · Program graduate; mentor in frontend development and Django.

**English:** B1 (Intermediate).
