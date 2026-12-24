# Daniil Zelenko

**Senior Fullstack Developer** | Moscow, Russia · remote

[sugarbearzela@gmail.com](mailto:sugarbearzela@gmail.com) · [+7 916 555-50-55](tel:+79165555055) · [@zela28](https://t.me/zela28)

[Portfolio](https://zela2520.github.io/en) · [github.com/Zela2520](https://github.com/Zela2520)

---

I specialize in frontend development with React, TypeScript and Next.js. Since 2020 I have built web applications in fintech, EdTech and GenAI. At Sber I own frontend architecture and releases for IDP Studio. I also build APIs in Node.js and Python, interview engineers and mentor developers.

## Experience

## Sberbank

**Senior Fullstack Developer** | December 2025 — present

Building IDP Studio, a no-code platform for designing, evaluating and shipping RAG scenarios and GigaChat-based LLM skills to production; I lead its frontend team of 3–4 engineers. Joined through an internal transfer from SberTech.

- I lead 3–4 frontend engineers and plan sprints and releases. We shipped the redesigned IDP Studio interface on schedule in Q2 2026.

- Implemented live LLM responses over SSE, preserving event order and notifying users when a connection times out.

- Built shared components for the new design system, including a chat with code previews, a file tree and notifications. Implemented light and dark themes.

- Designed the frontend using Feature-Sliced Design. Added CI checks for duplicate code, unused code and layer violations.

- Mapped 14 sets of API statuses to 17 shared UI values and identified six contract discrepancies.

- Restored 4,155 unit tests in CI and cut the full run from 650 to 277 seconds. Related tests run in about 10 seconds per commit.

- Built an MSW mock layer shared by local development, unit and e2e tests. Revived Playwright e2e: instead of one working scenario out of four, deterministic tests now run on every pull request and smoke tests hit the stand nightly and after deployments.

- Implemented BI archive exports and Superset dashboard integration in FastAPI, caching guest tokens in Redis.

- Run technical interviews for frontend engineers and mentor new team members.

- Introduced a specification workflow for 16 features and adopted Claude Code and Codex for development and review.

<!-- pagebreak -->

## SberTech

**Fullstack Developer** | September 2023 — November 2025

Built the frontend of a data replication admin panel from scratch. Developed the data integrator, its architecture and its move to the corporate design system.

- Migrated the data integrator to microfrontends so teams could deploy their modules independently.

- Introduced Feature-Sliced Design and migrated interfaces from MUI to the corporate SDS design system.

- Migrated the build from Webpack to Vite (tree shaking, minification, code splitting): production builds became 5–6 times faster and initial load 3 times faster.

- Introduced lazy loading with React.lazy and Suspense, prefetching and TanStack Query caching: page transitions became twice as fast.

- Implemented backward-compatible hybrid authentication; maintained the admin panel's Node.js / Express layer and the service's Docker build.

- Mentored junior developers through code review and architecture guidance.

## NEXTEPIC

**Frontend Developer / Frontend Team Lead** | September 2021 — September 2023

An EdTech online course platform with tens of thousands of Next.js pages: courses, video, quizzes, SSR and SEO.

- Led three frontend developers. We split the application into course, video and assessment modules.

- Built a Node.js and GraphQL BFF that aggregates course and lesson data from multiple services for the Next.js frontend.

- Migrated the course module from REST to GraphQL and Apollo Client. Course pages loaded in 1.2 seconds after the migration.

- Implemented ISR and on-demand static generation for tens of thousands of course pages.

- Built a course dashboard with live progress and recommendations over WebSocket.

- Built a design system in Storybook with tests and documentation.

## Innotech Group

**Frontend Developer** | September 2020 — September 2021

Customer portal of a digital banking platform.

- Added offline access and push notifications to the banking portal. Virtualized the transaction table with react-window.

- Optimized Webpack: lazy loading, code splitting, minification of fonts, styles and images. Initial load became 16% faster.

- Set up CI/CD and Nginx serving and took over part of the DevOps work.

<!-- pagebreak -->

## Freelance

**Fullstack Developer** | 2025 — present

Single-handedly designed, built and launched two projects from scratch: the Enjoy Toys online store of crochet workshops and the Hajime music label website.

- Enjoy Toys (enjoy-toys.store) is an online store of toy crochet workshops: catalog, workshop pages, cart, and a personal account with purchases and favorites.

- Connected the Next.js storefront to Strapi and PostgreSQL, integrated VK ID sign-in and stored media in S3.

- Hajime is a music label website: artists, releases, concerts, videos and catalog search.

- Hajime: Next.js on the frontend, NestJS and MongoDB on the backend, images and media served through a custom API, deployed on a VPS behind Nginx.

## Skills

**Frontend:** TypeScript, JavaScript ES2023+, React, Next.js, Redux Toolkit, RTK Query, TanStack Query, Zustand, React Hook Form, HTML, CSS.

**APIs & data:** REST API, OpenAPI, GraphQL, Apollo Client, WebSocket, SSE.

**Backend:** Node.js, NestJS, Express, Python, FastAPI, PostgreSQL, MongoDB, Redis, Strapi.

**Design systems:** Tailwind CSS, shadcn/ui, Radix UI, MUI, Ant Design, Storybook, Figma, Emotion, SCSS Modules.

**Quality & delivery:** Vitest, Jest, React Testing Library, MSW, Playwright, ESLint, SonarQube, Vite, Webpack, Nx, Docker, GitLab CI, Jenkins, Linux.

**Architecture:** FSD, Microfrontends, Monorepos.

**AI-assisted development:** Claude Code, Codex, MCP, Spec-driven, AI code review.

## Education & languages

**Bauman Moscow State Technical University · 2016–2021**

Bachelor's degree in Refrigeration, Cryogenic Engineering and Air Conditioning. Moscow, Russia.

**VK Education** · Program graduate; mentor in frontend development and Django.

**English:** B1 (Intermediate).
