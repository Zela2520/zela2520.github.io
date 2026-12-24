# Daniil Zelenko

**Senior Fullstack Developer** | Moscow, Russia · Open to relocation · Requires a work visa

[sugarbearzela@gmail.com](mailto:sugarbearzela@gmail.com) · [+7 916 555-50-55](tel:+79165555055) · [LinkedIn](https://www.linkedin.com/in/daniil-zelenko-610219281/) · [github.com/Zela2520](https://github.com/Zela2520) · [Portfolio](https://zela2520.github.io/en)

---

I specialise in frontend development with React, TypeScript and Next.js. Since 2020 I have built web applications in fintech, EdTech and GenAI. At Sber I own frontend architecture and releases for IDP Studio. I also build APIs in Node.js and Python, interview engineers and mentor developers.

## Skills

**Frontend:** React, TypeScript, Next.js, JavaScript, HTML, CSS, RTK Query, TanStack Query

**Backend:** Node.js, NestJS, Strapi, Python / FastAPI, PostgreSQL, MongoDB, Redis

**Quality & delivery:** Vitest, MSW, Playwright, Docker, GitLab CI

**Architecture & APIs:** FSD, microfrontends, REST, GraphQL, SSE

## Experience

### Senior Fullstack Developer · Sberbank · Dec 2025 – Present

IDP Studio at Sberbank, Russia's largest bank: a no-code platform for RAG scenarios and LLM skills built on GigaChat, Sber's large language model. Joined through an internal transfer from SberTech.

- I lead 3–4 frontend engineers and plan sprints and releases. We shipped the redesigned IDP Studio interface on schedule in Q2 2026.

- Implemented live LLM responses over SSE, preserving event order and notifying users when a connection times out.

- Restored 4,155 unit tests in CI and cut the full run from 650 to 277 seconds. Related tests run in about 10 seconds per commit.

- Built an MSW mock layer shared by local development, unit and e2e tests. Revived Playwright e2e: instead of one working scenario out of four, deterministic tests now run on every pull request and smoke tests hit the stand nightly and after deployments.

- Introduced a specification workflow for 16 features and adopted Claude Code and Codex for development and review.

- Designed the frontend using Feature-Sliced Design. Added CI checks for duplicate code, unused code and layer violations.

- Run technical interviews for frontend engineers and mentor new team members.

- Implemented BI archive exports and Superset dashboard integration in FastAPI, caching guest tokens in Redis.

**Stack:** React, TypeScript, Redux Toolkit, RTK Query, Vite, Vitest, MSW, Playwright, Storybook, Python, FastAPI, PostgreSQL, Redis.

### Fullstack Developer · SberTech · Sep 2023 – Nov 2025

Sber's in-house technology company: a data replication admin panel and a data integrator.

- Selected the stack and built a React admin panel for a data replication service from scratch.

- Migrated the data integrator to microfrontends so teams could deploy their modules independently.

- Introduced Feature-Sliced Design and migrated interfaces from MUI to Sber's corporate design system.

- Achieved 90% unit test coverage for the integrator; production bugs were reduced by half.

- Migrated the build from Webpack to Vite (tree shaking, minification, code splitting): production builds became 5–6 times faster and initial load 3 times faster.

- Mentored junior developers through code review and architecture guidance.

**Stack:** React, TypeScript, Redux Toolkit, TanStack Query, Vite, Webpack, Express, Docker.

### Frontend Developer / Frontend Team Lead · NEXTEPIC · Sep 2021 – Sep 2023

An EdTech online course platform on Next.js: courses, video, quizzes.

- Led three frontend developers. We split the application into course, video and assessment modules.

- Introduced feature flags to test ideas without a separate release.

- Migrated the course module from REST to GraphQL and Apollo Client. Course pages loaded in 1.2 seconds after the migration.

- Implemented ISR and on-demand static generation for tens of thousands of course pages.

- Built a course dashboard with live progress and recommendations over WebSocket.

**Stack:** Next.js, TypeScript, GraphQL, Apollo, Node.js, WebSocket, Storybook.

### Frontend Developer · Innotech Group · Sep 2020 – Sep 2021

Customer portal of a digital banking platform.

- Added offline access and push notifications to the banking portal. Virtualised the transaction table with react-window.

- Optimised Webpack: lazy loading, code splitting, minification of fonts, styles and images. Initial load became 16% faster.

**Stack:** React, Redux, TypeScript, Webpack, Nginx.

## Project · freelance, 2025 – Present

- **Enjoy Toys** — an online store of craft workshops, built solo from scratch: catalogue, cart, social sign-in. Next.js, Strapi, PostgreSQL, S3 · [enjoy-toys.store](https://enjoy-toys.store/)

## Education & languages

**Bauman Moscow State Technical University** · 2016–2021 · Bachelor's in Refrigeration, Cryogenic Engineering and Air Conditioning

**VK Education** · graduate and mentor in frontend development and Django

**Languages:** Russian — native; English — B1 (CEFR)
