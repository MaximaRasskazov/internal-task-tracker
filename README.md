<p align="center">
  <img src="docs/presentation/cover.webp" width="1120" alt="Internal Task Tracker — управление проектами и задачами команды">
</p>

<p align="center">
  <strong>Vue 3 · TypeScript &nbsp; / &nbsp; FastAPI · Python 3.13 &nbsp; / &nbsp; PostgreSQL 18</strong>
</p>

<p align="center">
  <a href="#быстрый-запуск">Быстрый запуск</a> &nbsp; · &nbsp;
  <a href="#возможности">Возможности</a> &nbsp; · &nbsp;
  <a href="#архитектура">Архитектура</a> &nbsp; · &nbsp;
  <a href="#итоговая-презентация">Презентация</a>
</p>

**Internal Task Tracker** — учебное веб-приложение для командной работы. В проекте можно создать несколько Kanban-досок, назначать задачи участникам, обсуждать правки в карточках и отслеживать прогресс по доскам.

| Kanban-доска | Аналитика проекта |
| :---: | :---: |
| <img src="docs/presentation/kanban.webp" width="540" alt="Kanban-доска проекта «Разработка продукта»"> | <img src="docs/presentation/analytics.webp" width="540" alt="Распределение задач по колонкам и показатели за выбранный период"> |

## Возможности

| Раздел | Что можно сделать |
| --- | --- |
| **Проекты и команды** | Создавать проекты и доски, управлять участниками и назначать роли. |
| **Kanban** | Переносить карточки между колонками мышью или через диалог. Искать задачи и фильтровать их по исполнителю, тегам, сроку и приоритету. |
| **Совместная работа** | Писать комментарии, просматривать историю задачи и открывать её по прямой ссылке. Изменения приходят на открытые доски через WebSocket. |
| **Аналитика** | Смотреть распределение задач по колонкам на текущий момент и первые завершения за 7 дней, 30 дней или всё время. |

## Быстрый запуск

Понадобятся Git, [uv](https://docs.astral.sh/uv/) и запущенный Docker с Compose v2.

```sh
git clone https://github.com/MaximaRasskazov/internal-task-tracker.git
cd internal-task-tracker/backend
uv sync --frozen
uv run python -m app.cli.init_env
cd ..
docker compose --profile web up --build --wait
docker compose run --rm seed
```

| Что открыть | Адрес |
| --- | --- |
| Приложение | [localhost:8080](http://localhost:8080) |
| Swagger UI | [localhost:8000/docs](http://localhost:8000/docs) |
| Готовность API и БД | [localhost:8000/api/v1/health/ready](http://localhost:8000/api/v1/health/ready) |

Для первого входа используйте `pm@example.test` и значение `DEMO_PASSWORD` из локального `.env`. Если `.env` уже был создан, убедитесь, что в `ALLOWED_ORIGINS` есть `http://localhost:8080`. Команда `docker compose --profile web down` останавливает сервисы, сохраняя данные БД.

<details>
<summary><strong>Режим разработки с Vite</strong></summary>

После создания `.env` запустите API и клиент из корня репозитория.

```sh
docker compose up --build --wait backend
docker compose run --rm seed
cd frontend
npm ci
npm run dev
```

Для этого режима нужен Node.js 24. Клиент доступен на [localhost:5173](http://localhost:5173). Запуск API без Docker, создание первого администратора и работа с демоданными описаны в [инструкции по эксплуатации](docs/operations.md).

</details>

## Архитектура

```mermaid
flowchart LR
    Vue["Vue 3 · TypeScript"] -->|REST| API["FastAPI"]
    API -->|WebSocket| Vue
    API --> Services["Права · операции · аудит"]
    Services --> DB[("PostgreSQL 18")]
```

**Права.** Сервер проверяет глобальную роль и доступ к проекту. Сессия использует HttpOnly cookie. Запросы, меняющие данные, требуют CSRF-токен.

**Согласованность.** Если два участника меняют одну задачу, сервер принимает сохранение с актуальной версией. Устаревший запрос получает `409 Conflict`. Успешная запись задачи и событие аудита сохраняются в одной транзакции.

**Данные.** Основная цепочка связей — проект, доска, колонка, задача. Миграции Alembic версионируют схему. Клиентские типы генерируются из OpenAPI.

## Проверки и документация

| Материал | Что внутри |
| --- | --- |
| [Спецификация](product_spec.md) | Требования, модель прав, контракт API и критерии приёмки. |
| [Архитектура](docs/architecture.md) · [OpenAPI](docs/api/openapi.json) | Модель данных, серверные компоненты и схемы запросов. |
| [Эксплуатация](docs/operations.md) · [Запуск фронтенда](frontend/README.md) | Запуск, конфигурация и проверки клиента. |
| [Отчёт о проверке](docs/reports/verification.md) · [Отчёт фронтенда](docs/reports/frontend.md) | Выполненные сценарии и ограничения. |
| [Workflow бэкенда](.github/workflows/backend.yml) · [Workflow фронтенда](.github/workflows/frontend.yml) | Автоматические проверки Python, TypeScript, тесты и сборка. |

## Итоговая презентация

Десять слайдов о функциях трекера, архитектуре, модели данных и результатах проверки.

**[Открыть PDF](docs/presentation/internal-task-tracker.pdf)** &nbsp; · &nbsp; **[Скачать HTML-презентацию](https://github.com/MaximaRasskazov/internal-task-tracker/raw/refs/heads/release/docs/presentation/internal-task-tracker.html)**

HTML открывается в браузере офлайн. Для показа используйте полноэкранный режим и клавиши со стрелками.

**Команда** — Максим Рассказов, Саян Исмагулов, Мария Долматова, Виталий Казаков.
