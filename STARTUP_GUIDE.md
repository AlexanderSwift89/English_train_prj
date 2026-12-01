# Стартовый документ: реализация «Ближайших действий» (раздел 9 PLAN.md)

> Проект: «Личный AI-преподаватель по английскому» (голосовой бот-тренажёр).
> Целевая среда: **Windows 11, PowerShell 7+**, рабочий каталог `D:\Documents\GPT\English_train_prj`.
> Документ описывает 5 действий из [PLAN.md](PLAN.md#9-ближайшие-действия-старт): пошаговые команды, содержимое создаваемых файлов, критерии проверки каждого шага.
> Результат этапа: готовый SDD-каркас (Spec Kit + DeepSeek-агент), Git-репозиторий со структурой, constitution и spec с зафиксированным MVP, локальный контур Docker (backend + Qdrant + Postgres + Langfuse) и настроенное окружение с ключами LLM.

---

## 0. Сводка и порядок выполнения

| № | Действие | Главный результат | Проверка |
|---|---|---|---|
| 1 | Установка и инициализация Spec Kit с адаптацией под DeepSeek-агента (DSH) | 10 навыков `/speckit-*` в `.dsh/skills` | `/speckit-specify` виден в Web GUI DSH |
| 2 | Git-репозиторий и структура монорепозитория | Первый коммит структуры | `git log` — 1 коммит |
| 3 | `/constitution` и `/specify` (MVP-объём) | `constitution.md`, `spec.md` в Git | Артефакты согласованы и закоммичены |
| 4 | Docker Compose + каркас FastAPI/LangServe | `docker compose up` поднимает 4 компонента | `/health` отвечает, Langfuse UI открывается |
| 5 | Ключи DeepSeek/GigaChat, `.env` | `.env` заполнен, LLM отвечают | `check_llm.py` — 2 успешных ответа |

Оценка: **2–4 рабочих дня** (см. раздел 9).

---

## 1. Предварительные требования

Проверьте/установите инструменты (PowerShell):

```powershell
# 1. Git
git --version            # если нет: winget install --id Git.Git -e --source winget

# 2. Docker Desktop (нужен для действия 4; включить WSL2)
docker --version
docker compose version   # если нет: winget install -e --id Docker.DockerDesktop

# 3. uv — менеджер Python и установщик Spec Kit
irm https://astral.sh/uv/install.ps1 | iex   # после установки перезапустить терминал
uv --version

# 4. Python 3.12
uv python install 3.12
uv python find 3.12
```

> Node.js на этом этапе не нужен (frontend — этап 8 плана).

---

## 2. Действие 1. Spec Kit + адаптация под DeepSeek-агента (DSH)

### 2.1. Установка Specify CLI

```powershell
# Установка последней версии (рекомендуется)
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

# Либо с фиксацией релиза (воспроизводимость):
# uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@vX.Y.Z

specify version        # проверка установки
specify check          # проверка окружения и обновлений
```

### 2.2. Инициализация с интеграцией DeepSeek Harness

Важно: интеграция **`dsh`** (DeepSeek Harness) добавлена в Spec Kit (PR [#4336](https://github.com/github/spec-kit/pull/4336)). Spec Kit ставит **навыки** в каталог проекта `.dsh/skills/speckit-<команда>/SKILL.md` — DSH (агент, в котором вы сейчас работаете) обнаруживает проектные навыки из `.dsh/skills` и вызывает их как `/speckit-<команда>` в Web GUI. `AGENTS.md` в корне проекта DSH подхватывает автоматически.

```powershell
cd D:\Documents\GPT\English_train_prj

# Интерактивный вариант: указать "DeepSeek Harness" в списке агентов
specify init --here --script pwsh

# Неинтерактивный вариант (если флаг поддерживается версией):
specify init --here --ai dsh --script pwsh
# В части версий флаг называется --integration:
# specify init --here --integration dsh --script pwsh
```

Что должно появиться после успешного init:

```
English_train_prj\
├─ .specify\            # память и шаблоны SDD (constitution.md, spec-template.md, plan-template.md, tasks-template.md)
│   ├─ memory\
│   ├─ templates\
│   └─ scripts\         # hook-скрипты (PowerShell)
├─ .dsh\skills\         # ← 10 навыков для DeepSeek-агента
│   ├─ speckit-constitution\SKILL.md
│   ├─ speckit-specify\SKILL.md
│   ├─ speckit-clarify\SKILL.md
│   ├─ speckit-plan\SKILL.md
│   ├─ speckit-tasks\SKILL.md
│   ├─ speckit-implement\SKILL.md
│   ├─ speckit-analyze\SKILL.md
│   ├─ speckit-checklist\SKILL.md
│   ├─ speckit-taskstoissues\SKILL.md
│   └─ speckit-update\SKILL.md
└─ AGENTS.md            # руководство для агентов (DSH загружает его нативно)
```

Проверка:

```powershell
Get-ChildItem .dsh\skills -Directory | Select-Object -ExpandProperty Name
# ожидается 10 каталогов speckit-*
```

### 2.3. Проверка работы навыков в DSH

1. Если сессия DSH открыта в каталоге проекта — наберите `/` в поле ввода Web GUI: в списке должны появиться `speckit-*` навыки.
2. Если навыков нет — **запустите новую сессию DSH из каталога проекта** (каталог навыков определяется рабочей директорией сессии), либо перезапустите DSH.
3. Команды SDD в этой сессии: `/speckit-constitution`, `/speckit-specify <описание>`, `/speckit-clarify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-implement`.

Формат вызова: `/speckit-specify голосовой преподаватель английского с RAG-памятью` — токен `/speckit-specify` активирует навык, остальной текст — аргумент.

**CLI-вариант (headless, для автоматизации):** `dsh --profile headless "/speckit-tasks"` — одноразовый запуск задачи через DeepSeek-агента.

### 2.4. Запасные варианты, если интеграции `dsh` нет в установленной версии

1. `specify update` — обновить Specify CLI до последней версии и повторить `specify init --force --here --ai dsh --script pwsh`.
2. **Ручная установка навыков** (работает всегда): после `specify init --here` без агента — скопировать шаблоны команд Spec Kit в `.dsh/skills/` в формате `speckit-<name>/SKILL.md` с обязательным YAML-frontmatter:

```markdown
---
name: speckit-specify
description: Создать или обновить спецификацию функции по заданному описанию (Spec Kit).
---
<инструкция навыка из шаблонов Spec Kit>
```

Требования DSH к навыку (из тестов интеграции Spec Kit): имя каталога — kebab-case, совпадает с `name` во frontmatter; непустой `description`; `SKILL.md` лежит ровно на один уровень глубже корня навыков.

---

## 3. Действие 2. Git-репозиторий и структура монорепозитория

### 3.1. Инициализация Git

```powershell
cd D:\Documents\GPT\English_train_prj
git init -b main
git config user.name  "Фамилия Имя"
git config user.email "student@example.com"
```

### 3.2. Файл `.gitignore` (корень проекта)

```gitignore
# Секреты и окружение
.env
*.env.local

# Python
__pycache__/
*.py[cod]
.venv/
venv/
*.egg-info/
.pytest_cache/
.mypy_cache/
.ruff_cache/

# Node (для этапа frontend)
node_modules/
dist/
.vite/

# Данные и модели
data/
models/
*.bin
*.pt

# IDE / OS
.idea/
.vscode/
Thumbs.db
.DS_Store

# Логи
logs/
*.log
```

### 3.3. Целевая структура монорепозитория

Создать каталоги:

```powershell
New-Item -ItemType Directory -Force `
  specs, docs, backend, frontend, infra, scripts | Out-Null

New-Item -ItemType Directory -Force `
  backend\app\core, backend\app\api, backend\app\llm, backend\app\rag, backend\app\agent, backend\app\voice, backend\tests | Out-Null
```

```
English_train_prj\
├─ .specify\              # SDD: память, шаблоны, hook-скрипты (Spec Kit)
├─ .dsh\skills\           # speckit-* навыки для DeepSeek-агента
├─ specs\                 # рабочие SDD-артефакты (constitution.md, spec.md, plan.md, tasks.md)
├─ docs\                  # база знаний RAG (учебные материалы; этап 4 плана)
├─ backend\               # FastAPI + LangServe + LangChain
│   ├─ app\
│   │   ├─ core\          # конфигурация, логирование
│   │   ├─ api\           # REST-маршруты
│   │   ├─ llm\           # провайдеры DeepSeek / GigaChat
│   │   ├─ rag\           # RAG-контур (этап 4–5 плана)
│   │   ├─ agent\         # агенты (этап 6 плана)
│   │   └─ voice\         # STT/TTS (этап 8 плана)
│   ├─ tests\
│   ├─ scripts\           # вспомогательные скрипты (check_llm.py и др.)
│   ├─ pyproject.toml
│   └─ Dockerfile
├─ frontend\              # React/Vite (этап 8 плана; сейчас — заглушка README.md)
├─ infra\                 # docker-compose.yml
├─ scripts\               # скрипты развёртывания (seed-скрипты)
├─ AGENTS.md              # создаётся Spec Kit; дополнить конвенциями проекта
├─ .env.example
├─ .gitignore
└─ README.md
```

### 3.4. Первый коммит

```powershell
git add .
git commit -m "init: SDD-каркас (Spec Kit + DSH), структура монорепозитория"
git log --oneline   # проверка: 1 коммит
```

> `README.md` заполнить кратко: название проекта, стек, команда `docker compose up`, ссылка на PLAN.md.

---

## 4. Действие 3. `/constitution` и `/specify` — фиксация MVP

Выполняется **в сессии DSH** (DeepSeek-агент) с навыками Speckit. Артефакты сохранить в `specs/` и закоммитить.

### 4.1. `/speckit-constitution` — принципы проекта

Текст для запуска навыка:

```
/speckit-constitution Сформулируй конституцию проекта «Личный AI-преподаватель
по английскому» на основе следующих принципов:
1. Учебный проект: весь контур разворачивается локально (Docker Compose),
   никакие данные пользователя не передаются во внешние сервисы, кроме
   официальных API LLM (DeepSeek, GigaChat).
2. Стек: Python 3.12 + LangChain; бизнес-логика — в цепочках/агентах LCEL.
3. LLM: DeepSeek и GigaChat, выбор провайдера в пользовательском интерфейсе.
4. Голос: STT и TTS — локальные модели; ответ всегда дублируется текстом.
5. Память: short-term — последние 5–7 реплик; long-term — семантический поиск
   по истории (RAG).
6. Качество педагогической обратной связи: исправления ошибок обязаны
   сопровождаться кратким объяснением правила и примером.
7. SDD-дисциплина: любые изменения фиксируются в спецификации/плане/задачах
   (Spec Kit); артефакты версионируются в Git.
8. Наблюдаемость: трассировка цепочек (Langfuse), структурные логи (structlog),
   метрики латентности этапов.
```

Проверка результата: `constitution.md` создан, принципы не противоречивы, файл закоммичен.

### 4.2. `/speckit-specify` — спецификация MVP

Текст для запуска навыка:

```
/speckit-specify Голосовой AI-преподаватель английского языка (бот-тренажёр
разговорной практики). Пользователь общается голосовыми сообщениями;
ассистент отвечает голосом и дублирует ответ текстом, исправляет ошибки,
даёт подсказки и полезные фразы. Контекст: короткая память (5–7 реплик) и
долговременная память через семантический поиск по истории (RAG). База
знаний преподавателя — локальные материалы (грамматика, словари, темы) с
гибридным поиском BM25+векторы. LLM — DeepSeek и GigaChat с переключением
в UI. Развёртывание — локальное, web-интерфейс адаптивный (ПК/планшет/мобильные).
```

**Объём MVP (зафиксировать в спецификации):**

| ID | User Story | Критерий приёмки (кратко) |
|---|---|---|
| US-1 | Текстовый диалог с преподавателем | Ответ за < 10 с; стиль преподавателя; история 5–7 реплик |
| US-2 | Выбор LLM (DeepSeek / GigaChat) | Переключение в UI без перезапуска сервиса |
| US-3 | RAG по базе знаний | Ответ использует материалы; гибридный поиск BM25+dense (RRF) |
| US-4 | Long-term память | Прошлые темы/ошибки всплывают в релевантном контексте |
| US-5 | Агент с инструментами | Инструменты: поиск по БЗ, проверка грамматики, сохранение прогресса, упражнение |
| US-6 | Подсказки и исправление ошибок | В ответе — исправление + правило + пример + фраза для практики |
| US-7 | Голосовой диалог (STT/TTS) | Голос → текст → LLM → голос; дубль текстом; локальные модели |
| US-8 | Адаптивный web-интерфейс | Корректная работа на ПК, планшете, мобильном |
| US-9 | API через LangServe | `/docs` и playground для цепочек/агентов |
| US-10 | Логирование и трассировка | Langfuse-трейсы, structlog-логи, метрики латентности |

**Вне MVP (Non-Goals, зафиксировать):** мобильное приложение; облачный деплой; авторизация/платежи; fine-tuning (отдельный этап 10 плана); стриминг в реальном времени (допустима очередь).

### 4.3. `/speckit-clarify` — вопросы для снятия неоднозначностей

Запустить `/speckit-clarify` и зафиксировать решения:
- целевой уровень пользователя (по умолчанию A2–B1);
- сколько диалогов хранится в long-term памяти и политика очистки (например, 90 дней);
- длина ответа преподавателя (по умолчанию 1–3 предложения + правки);
- поведение при недоступности одного из LLM-провайдеров (автопереключение или сообщение об ошибке).

### 4.4. Фиксация результатов

```powershell
git add specs .specify AGENTS.md
git commit -m "sd: constitution + спецификация MVP (US-1..US-10, non-goals)"
```

Критерий готовности действия 3: `constitution.md` и `spec.md` закоммичены; объём MVP (таблица US-1..US-10 + Non-Goals) явно зафиксирован; неоднозначности закрыты в `/speckit-clarify`.

---

## 5. Действие 4. Docker Compose + каркас FastAPI/LangServe

Состав локального контура: **backend** (FastAPI+LangServe), **qdrant**, **postgres** (проектная БД — для прогресса и будущего SQL-агента), **langfuse** (self-hosted v3: web + worker + clickhouse + redis + minio + отдельная postgres).

### 5.1. `infra/docker-compose.yml`

```yaml
name: english-tutor

services:
  backend:
    build:
      context: ../backend
    container_name: et-backend
    ports:
      - "8000:8000"
    env_file:
      - ../.env
    volumes:
      - ../backend/app:/app/app          # dev-режим: hot reload
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    depends_on:
      qdrant:
        condition: service_started
      postgres:
        condition: service_healthy

  qdrant:
    image: qdrant/qdrant:latest
    container_name: et-qdrant
    ports:
      - "6333:6333"                      # REST API
      - "6334:6334"                      # gRPC
    volumes:
      - qdrant_data:/qdrant/storage

  postgres:
    image: postgres:16-alpine
    container_name: et-postgres
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-tutor}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-tutor}
      POSTGRES_DB: ${POSTGRES_DB:-tutor}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-tutor} -d ${POSTGRES_DB:-tutor}"]
      interval: 5s
      timeout: 5s
      retries: 10

  # ---- Langfuse v3 (self-hosted) ----
  langfuse-postgres:
    image: postgres:16-alpine
    container_name: et-lf-postgres
    environment:
      POSTGRES_USER: ${LANGFUSE_POSTGRES_USER:-langfuse}
      POSTGRES_PASSWORD: ${LANGFUSE_POSTGRES_PASSWORD:-langfuse}
      POSTGRES_DB: ${LANGFUSE_POSTGRES_DB:-langfuse}
    volumes:
      - langfuse_pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${LANGFUSE_POSTGRES_USER:-langfuse} -d ${LANGFUSE_POSTGRES_DB:-langfuse}"]
      interval: 5s
      timeout: 5s
      retries: 10

  langfuse-clickhouse:
    image: clickhouse/clickhouse-server:24.12-alpine
    container_name: et-lf-clickhouse
    environment:
      CLICKHOUSE_USER: ${LANGFUSE_CLICKHOUSE_USER:-langfuse}
      CLICKHOUSE_PASSWORD: ${LANGFUSE_CLICKHOUSE_PASSWORD:-langfuse}
      CLICKHOUSE_DB: ${LANGFUSE_CLICKHOUSE_DB:-langfuse}
    volumes:
      - langfuse_ch_data:/var/lib/clickhouse
      - langfuse_ch_logs:/var/log/clickhouse-server
    healthcheck:
      test: ["CMD-SHELL", "wget --spider -q http://localhost:8123/ping || exit 1"]
      interval: 5s
      timeout: 5s
      retries: 10

  langfuse-redis:
    image: redis:7-alpine
    container_name: et-lf-redis
    command: ["redis-server", "--requirepass", "${LANGFUSE_REDIS_AUTH:-langfuse}"]
    healthcheck:
      test: ["CMD-SHELL", "redis-cli -a ${LANGFUSE_REDIS_AUTH:-langfuse} ping | grep PONG"]
      interval: 5s
      timeout: 5s
      retries: 10

  langfuse-minio:
    image: minio/minio:latest
    container_name: et-lf-minio
    entrypoint: sh
    command: -c 'minio server /data --console-address ":9001"'
    environment:
      MINIO_ROOT_USER: ${LANGFUSE_S3_ACCESS_KEY_ID:-langfuse}
      MINIO_ROOT_PASSWORD: ${LANGFUSE_S3_SECRET_ACCESS_KEY:-langfuse-minio}
    volumes:
      - langfuse_minio_data:/data
    healthcheck:
      test: ["CMD-SHELL", "mc ready local || exit 1"]
      interval: 5s
      timeout: 5s
      retries: 10

  langfuse-web:
    image: docker.io/langfuse/langfuse:3
    container_name: et-langfuse-web
    ports:
      - "3000:3000"
    environment: &langfuse-env
      DATABASE_URL: postgresql://${LANGFUSE_POSTGRES_USER:-langfuse}:${LANGFUSE_POSTGRES_PASSWORD:-langfuse}@langfuse-postgres:5432/${LANGFUSE_POSTGRES_DB:-langfuse}
      NEXTAUTH_URL: http://localhost:3000
      NEXTAUTH_SECRET: ${LANGFUSE_NEXTAUTH_SECRET:?задайте LANGFUSE_NEXTAUTH_SECRET в .env}
      SALT: ${LANGFUSE_SALT:?задайте LANGFUSE_SALT в .env}
      ENCRYPTION_KEY: ${LANGFUSE_ENCRYPTION_KEY:?задайте LANGFUSE_ENCRYPTION_KEY в .env}
      CLICKHOUSE_URL: http://langfuse-clickhouse:8123
      CLICKHOUSE_USER: ${LANGFUSE_CLICKHOUSE_USER:-langfuse}
      CLICKHOUSE_PASSWORD: ${LANGFUSE_CLICKHOUSE_PASSWORD:-langfuse}
      CLICKHOUSE_DB: ${LANGFUSE_CLICKHOUSE_DB:-langfuse}
      REDIS_HOST: langfuse-redis
      REDIS_PORT: 6379
      REDIS_AUTH: ${LANGFUSE_REDIS_AUTH:-langfuse}
      LANGFUSE_S3_EVENT_UPLOAD_BUCKET: langfuse-events
      LANGFUSE_S3_EVENT_UPLOAD_REGION: auto
      LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT: http://langfuse-minio:9000
      LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID: ${LANGFUSE_S3_ACCESS_KEY_ID:-langfuse}
      LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY: ${LANGFUSE_S3_SECRET_ACCESS_KEY:-langfuse-minio}
      LANGFUSE_S3_MEDIA_UPLOAD_BUCKET: langfuse-media
      LANGFUSE_S3_MEDIA_UPLOAD_REGION: auto
      LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT: http://langfuse-minio:9000
      LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID: ${LANGFUSE_S3_ACCESS_KEY_ID:-langfuse}
      LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY: ${LANGFUSE_S3_SECRET_ACCESS_KEY:-langfuse-minio}
    depends_on:
      langfuse-postgres: { condition: service_healthy }
      langfuse-clickhouse: { condition: service_healthy }
      langfuse-redis: { condition: service_healthy }
      langfuse-minio: { condition: service_healthy }

  langfuse-worker:
    image: docker.io/langfuse/langfuse-worker:3
    container_name: et-langfuse-worker
    environment: *langfuse-env
    depends_on:
      langfuse-postgres: { condition: service_healthy }
      langfuse-clickhouse: { condition: service_healthy }
      langfuse-redis: { condition: service_healthy }
      langfuse-minio: { condition: service_healthy }

volumes:
  qdrant_data:
  postgres_data:
  langfuse_pg_data:
  langfuse_ch_data:
  langfuse_ch_logs:
  langfuse_minio_data:
```

### 5.2. `backend/pyproject.toml`

```toml
[project]
name = "english-tutor-backend"
version = "0.1.0"
description = "Backend AI-преподавателя английского: FastAPI + LangServe + LangChain"
requires-python = ">=3.12"
dependencies = [
    "fastapi>=0.115",
    "uvicorn[standard]>=0.30",
    "pydantic-settings>=2.4",
    "python-dotenv>=1.0",
    "langchain>=0.3",
    "langchain-core>=0.3",
    "langchain-community>=0.3",
    "langchain-openai>=0.2",
    "langchain-deepseek>=0.1",
    "langchain-gigachat>=2.0",
    "langserve[server]>=0.3",
    "sse-starlette>=2.1",
    "langfuse>=3,<4",
    "structlog>=24.4",
    # Позже (этапы 4–8 плана):
    # "qdrant-client", "rank-bm25", "sentence-transformers",
    # "faster-whisper", "torch", "langchain-qdrant",
]

[build-system]
requires = ["setuptools>=68"]
build-backend = "setuptools.build_meta"

[tool.setuptools]
packages = ["app"]
```

### 5.3. `backend/Dockerfile`

```dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY pyproject.toml ./
COPY app ./app

RUN pip install --no-cache-dir .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 5.4. `backend/app/core/config.py`

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    # LLM: выбор провайдера (deepseek | gigachat)
    llm_provider: str = "deepseek"

    # DeepSeek
    deepseek_api_key: str = ""
    deepseek_base_url: str = "https://api.deepseek.com"
    deepseek_model: str = "deepseek-chat"

    # GigaChat (base64 "client_id:client_secret")
    gigachat_credentials: str = ""
    gigachat_model: str = "GigaChat"
    gigachat_verify_ssl: bool = False
    gigachat_scope: str = "GIGACHAT_API_PERS"


settings = Settings()
```

### 5.5. `backend/app/core/logging.py`

```python
import logging
import structlog


def setup_logging() -> None:
    logging.basicConfig(format="%(message)s", level=logging.INFO)
    structlog.configure(
        processors=[
            structlog.contextvars.merge_contextvars,
            structlog.processors.add_log_level,
            structlog.processors.TimeStamper(fmt="iso"),
            structlog.processors.StackInfoRenderer(),
            structlog.processors.format_exc_info,
            structlog.processors.JSONRenderer(),
        ],
        wrapper_class=structlog.make_filtering_bound_logger(logging.INFO),
        cache_logger_on_first_use=True,
    )
```

### 5.6. `backend/app/main.py`

```python
import time

import structlog
from fastapi import FastAPI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langserve import add_routes

from app.core.config import settings
from app.core.logging import setup_logging

setup_logging()
log = structlog.get_logger()

app = FastAPI(title="English Tutor API", version="0.1.0")


@app.get("/health")
def health() -> dict:
    log.info("health_check", llm_provider=settings.llm_provider)
    return {"status": "ok", "ts": time.time()}


def build_llm():
    """Провайдер LLM по настройке: DeepSeek или GigaChat."""
    if settings.llm_provider == "gigachat":
        from langchain_gigachat import GigaChat

        return GigaChat(
            credentials=settings.gigachat_credentials,
            verify_ssl_certs=settings.gigachat_verify_ssl,
            scope=settings.gigachat_scope,
            model=settings.gigachat_model,
        )
    from langchain_deepseek import ChatDeepSeek

    return ChatDeepSeek(
        model=settings.deepseek_model,
        api_key=settings.deepseek_api_key,
        base_url=settings.deepseek_base_url,
    )


SYSTEM_PROMPT = (
    "Ты — преподаватель английского языка. Отвечай кратко и доброжелательно, "
    "исправляй ошибки ученика с коротким объяснением."
)

prompt = ChatPromptTemplate.from_messages(
    [("system", SYSTEM_PROMPT), ("human", "{input}")]
)

# Заглушка цепочки для каркаса LangServe; далее заменяется на RAG-контур и агентов
chain = prompt | build_llm() | StrOutputParser()

add_routes(app, chain, path="/tutor", enabled_endpoints=["invoke", "batch", "stream"])


@app.get("/")
def root() -> dict:
    return {"service": "english-tutor-backend", "docs": "/docs", "langserve": "/tutor/playground"}
```

### 5.7. Запуск и проверка контура

```powershell
# 1. Сгенерировать секреты Langfuse (Python уже установлен)
python -c "import secrets,base64; print('NEXTAUTH_SECRET:', base64.b64encode(secrets.token_bytes(32)).decode())"
python -c "import secrets; print('SALT:', secrets.token_hex(16))"
python -c "import secrets; print('ENCRYPTION_KEY:', secrets.token_hex(32))"
# значения вписать в .env (действие 5)

# 2. Сборка и запуск
cd D:\Documents\GPT\English_train_prj\infra
docker compose up -d --build

# 3. Проверка
docker compose ps                      # все сервисы running/healthy
Invoke-RestMethod http://localhost:8000/health          # {"status":"ok",...}
Start-Process http://localhost:8000/docs                 # Swagger FastAPI
Start-Process http://localhost:8000/tutor/playground     # Playground LangServe
Start-Process http://localhost:6333/dashboard            # Qdrant UI
Start-Process http://localhost:3000                      # Langfuse (первый вход — регистрация)
```

Критерий готовности действия 4: `docker compose ps` показывает все сервисы; `/health` отвечает; LangServe `/tutor/playground` открывается; Langfuse UI доступен на `:3000`; Qdrant UI на `:6333/dashboard`.

> Если ресурсов машины не хватает на полный стек Langfuse v3 (6 контейнеров) — временная альтернатива: cloud-версия Langfuse (free tier) с `LANGFUSE_PUBLIC_KEY/SECRET_KEY` в `.env`, а локальный стек поднять позже.

---

## 6. Действие 5. API-ключи DeepSeek/GigaChat и `.env`

### 6.1. Получение ключей

**DeepSeek:** https://platform.deepseek.com/api_keys
1. Зарегистрироваться, пополнить баланс.
2. Создать ключ (`sk-...`), сохранить локально.
3. Проверка: `https://api.deepseek.com`; модели `deepseek-chat` (V3) и `deepseek-reasoner` (R1).

**GigaChat:** https://developers.sber.ru/studio
1. Зарегистрироваться в SmartMarket/Studio, создать проект.
2. Взять `client_id` и `client_secret` (авторизация OAuth 2.0, client credentials).
3. Сформировать credentials — base64 от `client_id:client_secret`:

```powershell
[Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("ВАШ_client_id:ВАШ_client_secret"))
```

4. Scope для физических лиц: `GIGACHAT_API_PERS`. Модели: `GigaChat`, `GigaChat-Pro`, `GigaChat-Max`.

### 6.2. `.env.example` (корень проекта; закоммитить)

```dotenv
# ===== LLM =====
# Провайдер по умолчанию: deepseek | gigachat
LLM_PROVIDER=deepseek

# DeepSeek (https://platform.deepseek.com/api_keys)
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-chat

# GigaChat (https://developers.sber.ru/studio)
# base64 от "client_id:client_secret"
GIGACHAT_CREDENTIALS=
GIGACHAT_MODEL=GigaChat
GIGACHAT_VERIFY_SSL=false
GIGACHAT_SCOPE=GIGACHAT_API_PERS

# ===== Проектная БД (Postgres) =====
POSTGRES_USER=tutor
POSTGRES_PASSWORD=tutor
POSTGRES_DB=tutor

# ===== Langfuse (self-hosted) =====
LANGFUSE_POSTGRES_USER=langfuse
LANGFUSE_POSTGRES_PASSWORD=langfuse
LANGFUSE_POSTGRES_DB=langfuse
LANGFUSE_CLICKHOUSE_USER=langfuse
LANGFUSE_CLICKHOUSE_PASSWORD=langfuse
LANGFUSE_CLICKHOUSE_DB=langfuse
LANGFUSE_REDIS_AUTH=langfuse
LANGFUSE_S3_ACCESS_KEY_ID=langfuse
LANGFUSE_S3_SECRET_ACCESS_KEY=langfuse-minio
LANGFUSE_NEXTAUTH_SECRET=
LANGFUSE_SALT=
LANGFUSE_ENCRYPTION_KEY=
```

### 6.3. Создание реального `.env`

```powershell
Copy-Item .env.example .env
# заполнить .env ключами и секретами Langfuse (из шага 5.7)
# .env добавлен в .gitignore — НИКОГДА не коммитить реальные ключи
```

### 6.4. Проверочный скрипт `backend/scripts/check_llm.py`

```python
"""Проверка доступности DeepSeek и GigaChat."""
import sys

sys.path.insert(0, ".")

from app.core.config import settings


def check_deepseek() -> None:
    from langchain_deepseek import ChatDeepSeek

    llm = ChatDeepSeek(
        model=settings.deepseek_model,
        api_key=settings.deepseek_api_key,
        base_url=settings.deepseek_base_url,
    )
    print("DeepSeek:", llm.invoke("Ответь одним словом по-английски: как дела?"))


def check_gigachat() -> None:
    from langchain_gigachat import GigaChat

    llm = GigaChat(
        credentials=settings.gigachat_credentials,
        verify_ssl_certs=settings.gigachat_verify_ssl,
        scope=settings.gigachat_scope,
        model=settings.gigachat_model,
    )
    print("GigaChat:", llm.invoke("Ответь одним словом по-английски: как дела?"))


if __name__ == "__main__":
    if settings.deepseek_api_key:
        check_deepseek()
    else:
        print("DEEPSEEK_API_KEY не задан — пропуск")
    if settings.gigachat_credentials:
        check_gigachat()
    else:
        print("GIGACHAT_CREDENTIALS не заданы — пропуск")
```

Запуск (в виртуальном окружении проекта):

```powershell
cd D:\Documents\GPT\English_train_prj\backend
uv venv && uv pip install -e .
$env:PYTHONPATH = "."
uv run python scripts/check_llm.py
```

Ожидаемый результат — два осмысленных ответа (например, `Fine` / `Хорошо`). Типичные ошибки и их причины — в разделе 8.

---

## 7. Чек-лист приёмки стартового этапа

- [ ] `specify version` работает; `specify check` без критических замечаний.
- [ ] `.dsh/skills` содержит 10 каталогов `speckit-*` с корректным frontmatter (kebab-case `name` + `description`).
- [ ] В Web GUI DSH (сессия из каталога проекта) через `/` видны навыки `speckit-*`; `/speckit-specify` отрабатывает.
- [ ] `git init` выполнен; `.gitignore` содержит `.env`, `__pycache__`, `node_modules`, модели/данные.
- [ ] Структура монорепозитория создана; первый коммит есть.
- [ ] `constitution.md` и `spec.md` готовы (DeepSeek-агент + Speckit), MVP зафиксирован (US-1..US-10, Non-Goals); результаты в Git.
- [ ] `docker compose up -d --build` поднимает backend, qdrant, postgres и стек Langfuse; `docker compose ps` — все healthy.
- [ ] `http://localhost:8000/health` → `{"status":"ok",...}`; открываются `/docs`, `/tutor/playground`, Qdrant UI, Langfuse UI.
- [ ] `.env` создан из `.env.example` и заполнен; `check_llm.py` даёт ответы от DeepSeek и GigaChat; секреты не попали в Git.

---

## 8. Типичные проблемы и решения

| Симптом | Причина | Решение |
|---|---|---|
| `specify init` не предлагает DeepSeek Harness | Старая версия Specify CLI | `specify update`; либо `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git --force` и повторный `specify init --force --here` |
| Навыки не видны в DSH | Сессия открыта не из каталога проекта / каталог навыков подхвачен при старте сессии | Открыть новую сессию DSH с рабочей директорией проекта; проверить формат `SKILL.md` (frontmatter, kebab-case) |
| `docker compose up` — порт занят | Конфликт 5432/6333/3000/8000 | `netstat -ano | findstr :5432` → сменить порт или остановить процесс |
| Langfuse не стартует (web в restart) | Секреты не заданы (`:?`) или не готовы зависимости | Задать `LANGFUSE_NEXTAUTH_SECRET/SALT/ENCRYPTION_KEY` в `.env`; дождаться healthy зависимостей; смотреть `docker compose logs langfuse-web` |
| GigaChat: 401 Unauthorized | Неверный credentials/scope | Пересобрать base64 от `client_id:client_secret`; проверить scope `GIGACHAT_API_PERS` |
| DeepSeek: 402 Insufficient Balance | Пустой баланс | Пополнить баланс на platform.deepseek.com |
| `check_llm.py`: SSL-ошибка GigaChat | Сертификаты Минцифры | `GIGACHAT_VERIFY_SSL=false` (только для локальной разработки) |

---

## 9. Оценка трудозатрат стартового этапа

| Действие | Оценка |
|---|---|
| 1. Spec Kit + адаптация под DSH | 2–3 ч |
| 2. Git и структура монорепозитория | 1–2 ч |
| 3. `/constitution` + `/specify` + `/clarify` (обсуждение с агентом) | 4–6 ч |
| 4. Docker Compose + каркас FastAPI/LangServe | 6–8 ч |
| 5. Ключи и `.env` + проверка | 1–2 ч |
| **Итого** | **14–21 ч (2–4 дня)** |

---

## 10. Источники

- Spec Kit, установка: [Spec Kit Documentation](https://github.github.io/spec-kit/), [specify-cli на PyPI](https://pypi.org/project/specify-cli/)
- Интеграция DeepSeek Harness: [PR #4336 github/spec-kit](https://github.com/github/spec-kit/pull/4336)
- Langfuse self-hosted: [Langfuse Docs — Self-hosting](https://langfuse.com/self-hosting), пример стека [docker-compose-langfuse](https://github.com/rogervinas/strands-agents-langfuse-evaluations/blob/main/docker-compose-langfuse.yml)
- DeepSeek API: [platform.deepseek.com](https://platform.deepseek.com/api_keys)
- GigaChat API: [developers.sber.ru/studio](https://developers.sber.ru/studio)
