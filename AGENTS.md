# AGENTS.md — руководство для агентов (DSH)

> Проект: «Личный AI-преподаватель по английскому» (голосовой бот-тренажёр).
> Этот файл автоматически загружается DeepSeek Harness (DSH) в каждой сессии, открытой из каталога проекта.

## Контекст проекта

- Целевая среда: Windows 11, PowerShell 7+, корень репозитория — рабочий каталог.
- Контур разворачивается локально (Docker Compose); внешние сервисы — только официальные API LLM (DeepSeek, GigaChat).
- Документация и общение с пользователем — на русском; код, идентификаторы и коммиты — на английском.

## Стек

- Backend: Python 3.12, FastAPI, LangChain (LCEL), LangServe.
- Хранилища: Postgres 16 (проектная БД), Qdrant (RAG, гибридный поиск BM25+векторы).
- Наблюдаемость: Langfuse self-hosted (трассировка), structlog (JSON-логи).
- LLM: DeepSeek (`deepseek-chat`) и GigaChat, выбор провайдера в UI.
- Frontend: React/Vite (этап 8 плана; сейчас заглушка).

## Структура

- `specs/` — SDD-артефакты: constitution.md, spec.md, plan.md, tasks.md.
- `.specify/` — память и шаблоны Spec Kit; `.dsh/skills/` — навыки `/speckit-*`.
- `backend/` — FastAPI/LangServe (`app/core`, `app/api`, `app/llm`, `app/rag`, `app/agent`, `app/voice`, `tests/`).
- `infra/` — docker-compose.yml; `docs/` — база знаний RAG; `scripts/` — вспомогательные скрипты; `frontend/` — React/Vite.

## SDD-дисциплина (обязательна)

1. Изменения функциональности фиксируются сначала в спецификации/плане/задачах (Spec Kit), затем реализуются кодом.
2. Цикл: `/speckit-specify` → `/speckit-clarify` → `/speckit-plan` → `/speckit-tasks` → `/speckit-implement` → `/speckit-analyze`.
3. Артефакты версионируются в Git; формат коммитов: `type: краткое описание` (init, sd, feat, fix, docs).
4. Принципы проекта — в `.specify/memory/constitution.md`; при противоречиях приоритет у constitution.

## Работа с кодом

- Бизнес-логика — цепочки/агенты LCEL в `backend/app/agent` и `backend/app/llm`.
- Секреты — только в `.env` (в Git не коммитить); образец переменных — `.env.example`.
- Запуск контура: из `infra/` выполнить `docker compose up -d --build`.
- Зависимости Python — через `uv`, изменения отражать в `backend/pyproject.toml`.
- Качество: код без тестов не считается завершённым (unit-тесты в `backend/tests/`);