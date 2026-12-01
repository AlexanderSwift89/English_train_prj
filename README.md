# Личный AI-преподаватель по английскому

Голосовой бот-тренажёр разговорной практики английского с RAG-памятью. Исправляет ошибки с объяснением правил, даёт подсказки, ведёт краткосрочную память (5–7 реплик) и долговременную память через семантический поиск по истории диалогов.

## Стек

- Backend: Python 3.12, FastAPI, LangChain (LCEL), LangServe
- Хранилища: Postgres 16, Qdrant (гибридный поиск BM25 + векторы)
- LLM: DeepSeek / GigaChat (переключение в UI)
- Наблюдаемость: Langfuse self-hosted, structlog
- Frontend: React/Vite (этап 8 плана)
- Развёртывание: локально, Docker Compose

## Быстрый старт

1. Скопировать `.env.example` в `.env` и заполнить ключами LLM.
2. Поднять контур:

   ```powershell
   cd infra
   docker compose up -d --build
   ```

3. Сервисы:
   - API: http://localhost:8000 (Swagger — `/docs`, LangServe — `/tutor/playground`)
   - Qdrant UI: http://localhost:6333/dashboard
   - Langfuse UI: http://localhost:3000

## Документация

- [PLAN.md](PLAN.md) — общий план проекта
- [STARTUP_GUIDE.md](STARTUP_GUIDE.md) — стартовый пошаговый гайд
- `specs/` — SDD-артефакты (spec, plan, tasks)
- `AGENTS.md` — конвенции проекта для агентов