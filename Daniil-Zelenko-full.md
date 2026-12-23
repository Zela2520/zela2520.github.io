# Даниил Зеленко

**Fullstack Tech Lead** | Москва, Россия · удалённо

[sugarbearzela@gmail.com](mailto:sugarbearzela@gmail.com) · [+7 916 555-50-55](tel:+79165555055) · [Telegram](https://t.me/zela28)

[Портфолио](https://zela2520.github.io/) · [GitHub](https://github.com/Zela2520)

---

Senior fullstack-разработчик в роли техлида, 6 лет в финтехе, EdTech и GenAI. В Сбере веду frontend-команду IDP Studio из 3–4 человек: планирование, релизы, архитектура и качество; редизайн платформы вышел в срок, поставили 6 продуктовых направлений. Ранее — тимлид frontend-команды из 3 человек в EdTech. Провожу технические собеседования, ментор VK Education.

## Опыт работы

## ПАО Сбербанк

**Senior Fullstack Developer** | Декабрь 2025 — настоящее время

Развиваю IDP Studio — no-code платформу для проектирования, оценки качества и вывода в production RAG-сценариев и LLM-скиллов на базе GigaChat; веду frontend-команду из 3–4 разработчиков. Перешёл из АО «СберТех» внутренним переводом.

- Веду frontend-команду из 3–4 разработчиков: спринты, релизы, хотфиксы. Редизайн платформы вышел в срок в Q2 2026, поставили 6 продуктовых направлений: GenAI, IDP OCR, Universal Agent и др.

- Задал архитектуру фронтенда для редизайна (Feature-Sliced Design) и закрепил её гейтом в CI на jscpd, knip и dependency-cruiser: команда не наращивает дубли, мёртвый код и нарушения слоёв.

- Восстановил тестовый контур команды: вернул в CI 4 155 unit-тестов, которые не запускались, полный прогон на релизах ускорил с 650 до 277 с, связанные тесты на коммите идут за ~10 с.

- Построил слой MSW-моков, общий для разработки, unit- и e2e-тестов. Восстановил e2e на Playwright: вместо одного рабочего сценария из четырёх — детерминированные тесты в каждом pull request и smoke против стенда ночью и после деплоя.

- Согласовал контракты frontend и backend: 14 наборов статусов backend свёл к доменному словарю из 17 значений с маппингом на границе API и выявил 6 расхождений контрактов.

- Внедрил в команде AI-assisted разработку на Claude Code и Codex и spec-driven процесс — через спецификации прошли 16 фич; настроил AI-ревью merge request с inline-комментариями по severity.

- Заложил основу редизайна на дизайн-системе v2 — токены, светлая и тёмная темы — и общие компоненты для всей команды: чат с просмотром кода для GenAI/RAG-интерфейса, FileTree, уведомления, страница ошибки.

- Довёл до production SSE-стриминг ответов LLM-агентов: события выводятся по мере генерации, порядок шагов рассуждения сохраняется, по таймауту неактивности соединение закрывается с понятной ошибкой.

- Провожу технические собеседования frontend-разработчиков и менторю новых участников команды.

- На FastAPI реализовал выгрузку архивов BI cold storage и встраивание дашбордов Superset с кешированием guest-токенов в Redis.

- Собрал AI-инструментарий команды: правила проекта (CLAUDE.md, AGENTS.md), общие субагенты, skills, хуки и MCP; научил разработчиков вести задачи параллельными агентами в git worktree.

**Стек:** React, TypeScript, Vite, Nx, Redux Toolkit, RTK Query, Tailwind CSS, shadcn/ui, React Hook Form, SSE, Vitest, MSW, Playwright, Storybook, Python, FastAPI, PostgreSQL, Redis, GitLab CI, Jenkins, Claude Code, Codex.

## АО «СберТех»

**Fullstack Developer** | Сентябрь 2023 — ноябрь 2025

Создал с нуля frontend админ-панели сервиса репликации данных. Развивал интегратор данных, его архитектуру и переход на корпоративную дизайн-систему.

- Выбрал стек и создал с нуля frontend админ-панели сервиса репликации: сравнил библиотеки по issues, уязвимостям, размеру бандла и удобству.

- Перевёл интегратор данных на микрофронтенды: команды деплоят свои модули независимо.

- Внедрил Feature-Sliced Design и перевёл интерфейсы с MUI на корпоративную дизайн-систему SDS: lead time задач сократился на 20%.

- Покрыл интегратор модульными тестами на 90%; количество багов в production уменьшилось в 2 раза.

- Перевёл сборку с Webpack на Vite (tree shaking, минификация, code splitting): production-сборка ускорилась в 5–6 раз, начальная загрузка — в 3 раза.

- Внедрил lazy loading через React.lazy и Suspense, prefetching и кеширование TanStack Query: переходы между страницами ускорились в 2 раза.

- Реализовал гибридную авторизацию с обратной совместимостью; поддерживал Node.js / Express-слой админ-панели и Docker-сборку сервиса.

- Менторил junior-разработчиков: код-ревью и помощь с архитектурой.

**Стек:** React, TypeScript, Redux Toolkit, Zustand, TanStack Query, Webpack, Vite, OpenAPI, MUI, SDS, React Hook Form, Express, Docker.

## NEXTEPIC

**Frontend Developer, Team Lead frontend** | Сентябрь 2021 — сентябрь 2023

EdTech-платформа онлайн-курсов с десятками тысяч страниц на Next.js: курсы, видео, тестирование, SSR и SEO.

- Возглавлял frontend-команду из 3 разработчиков; разделили frontend на модули курсов, видео и тестирования — новая функциональность разрабатывается в 1,5–2 раза быстрее.

- Создал дизайн-систему в Storybook с тестами и документацией: разработка новых экранов ускорилась на 30%.

- Внедрил feature toggles: гипотезы проверяются без релиза, в 2 раза быстрее.

- Перевёл модуль курсов с REST на GraphQL и Apollo Client: загрузка страницы курса ускорилась на 68%, до 1,2 с; конверсия в регистрацию выросла на 25%.

- Разработал Node.js BFF с GraphQL-схемой поверх сервисов платформы: агрегация данных курсов и уроков для клиента.

- Перевёл страницы курсов на ISR и SSG с генерацией по запросу: органический трафик вырос на 15%, удержание MAU — на 26%.

- Создал панель интерактивных курсов с прогрессом и рекомендациями в реальном времени на WebSocket: конверсия выросла на 18%.

**Стек:** Next.js, TypeScript, TanStack Query, WebSocket, Node.js, GraphQL, Apollo Server, Apollo Client, Tailwind CSS, Storybook, Docker.

## Иннотех, Группа компаний

**Frontend Developer** | Сентябрь 2020 — сентябрь 2021

Личный кабинет «Цифровой банковской платформы».

- Добавил offline-режим и push-уведомления в личный кабинет: DAU вырос на 6%.

- Перевёл кодовую базу на TypeScript и провёл рефакторинг.

- Оптимизировал Webpack: lazy loading, code splitting, минификация шрифтов, стилей и изображений. Первая загрузка ускорилась на 16%.

- Виртуализировал таблицу транзакций на react-window: интерфейс ускорился, потребление памяти браузера снизилось на 10%.

- Настроил CI/CD и раздачу через Nginx, взял на себя часть DevOps-задач.

**Стек:** React, Redux, TypeScript, Axios, OpenAPI, react-window, Formik, Webpack, ESLint, Nginx.

## Фриланс

**Fullstack Developer** | 2025 — настоящее время

В одиночку спроектировал, разработал и запустил с нуля два проекта: интернет-магазин мастер-классов Enjoy Toys и сайт музыкального лейбла Hajime.

- Enjoy Toys (enjoy-toys.store) — интернет-магазин мастер-классов по вязанию игрушек: каталог, карточки мастер-классов, корзина, личный кабинет с покупками и избранным.

- Enjoy Toys: Next.js на frontend, Strapi и PostgreSQL на backend, вход через VK ID, медиа в S3-совместимом хранилище, строгая Content Security Policy и SEO.

- Hajime — сайт музыкального лейбла: артисты, релизы, концерты, видео и поиск по каталогу.

- Hajime: Next.js на frontend, NestJS и MongoDB на backend, выдача изображений и медиа через собственный API, деплой на VPS за Nginx.

- Оба проекта веду с агентами Claude Code и Codex: спецификация, код, тесты и ревью под моим контролем. У каждого проекта свои агенты и правила (CLAUDE.md, AGENTS.md), задачи frontend и backend идут параллельно в отдельных git worktree.

**Стек:** Next.js, React, TypeScript, NestJS, Strapi, PostgreSQL, MongoDB, S3, Nginx, Claude Code, Codex.

## Навыки

**Frontend:** TypeScript, JavaScript ES2023+, React, Next.js, Redux Toolkit, RTK Query, TanStack Query, Zustand, React Hook Form, HTML, CSS.

**API и данные:** REST API, OpenAPI, GraphQL, Apollo Client, WebSocket, SSE.

**Backend:** Node.js, NestJS, Express, Python, FastAPI, PostgreSQL, MongoDB, Redis, Strapi.

**Дизайн-системы:** Tailwind CSS, shadcn/ui, Radix UI, MUI, Ant Design, Storybook, Figma, Emotion, SCSS Modules.

**Качество и поставка:** Vitest, Jest, React Testing Library, MSW, Playwright, ESLint, SonarQube, Vite, Webpack, Nx, Docker, GitLab CI, Jenkins, Linux.

**Архитектура:** FSD, Микрофронтенды, Монорепозитории.

**AI-assisted разработка:** Claude Code, Codex, Субагенты, Skills, Hooks, MCP, Git worktrees, CLAUDE.md / AGENTS.md, Spec-driven, AI-ревью.

## Образование и языки

**МГТУ им. Н. Э. Баумана, Москва · 2016–2021**

Бакалавриат. Холодильная, криогенная техника и кондиционирование.

**VK Education** · Выпускник образовательной программы; ментор по frontend-разработке и разработке на Django.

**Английский:** B1 (Intermediate).
