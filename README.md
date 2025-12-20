# Smart Support

Инструмент для операторов поддержки, который объединяет поиск по базе FAQ, автоклассификацию обращений и аналитику качества в едином веб-интерфейсе.

**Хакатон:** Хакатон Т1 в Минске   
**Репозиторий:** https://github.com/Qward1/T1  

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-blue" alt="Python"></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-ready-00cc99" alt="FastAPI"></a>
  <a href="https://www.docker.com/"><img src="https://img.shields.io/badge/Docker-Compose-2496ED" alt="Docker"></a>
  <a href="https://www.sqlite.org/"><img src="https://img.shields.io/badge/SQLite-3-003B57" alt="SQLite"></a>
  <img src="https://img.shields.io/badge/Frontend-HTML%2FCSS%2FJS-orange" alt="Frontend">
  <a href="#лицензия"><img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License"></a>
</p>

---

## Содержание
- [Обзор](#обзор)
- [Возможности](#возможности)
- [Стек технологий](#стек-технологий)
- [Установка и запуск](#установка-и-запуск)
  - [Локально](#локально)
  - [Docker](#docker)
- [Использование](#использование)
- [Настройка](#настройка)
- [Команда проекта](#команда-проекта)
- [Архитектура](#архитектура)
- [Структура проекта](#структура-проекта)
- [Демонстрация работы](#демонстрация-работы)
- [Финальный текст-заключение](#финальный-текст-заключение)
- [План развития](#план-развития)
- [Тестирование](#тестирование)
- [FAQ](#faq)
- [Лицензия](#лицензия)

---

## Обзор
Smart Support помогает операторам находить готовые ответы, автоматически классифицировать обращения и отслеживать качество работы.
Бэкенд реализован на FastAPI, фронтенд — статический (минималистичная логика на JavaScript), а данные и метрики хранятся в SQLite.

---

## Возможности
- 🔍 **Поиск по базе знаний** — семантический подбор до трёх релевантных ответов с порогом качества.
- 🧠 **Автоклассификация** — определение категории и подкатегории обращения с опцией подтверждения оператором.
- ✍️ **Готовые шаблоны** — перенос текста ответа в форму, орфографическая проверка и отправка в чат.
- 📊 **Аналитика** — витрина `/analyst` с ключевыми метриками точности и обзорами по команде.
- 📥 **Обратная связь** — сбор голосов по классификации и шаблонам, фиксация отзывов клиентов.
- 🔄 **Управление индексом** — пересборка FAQ-индекса локально или через REST-эндпоинт.

---

## Технологии и инструменты

### Backend
- **Python 3.10+**
- **FastAPI** (REST API)
- **Pydantic** (валидация моделей)
- **HTTPX** (HTTP-клиент для внешних запросов)

### Frontend
- **HTML5 / CSS3 / Vanilla JavaScript** (статический интерфейс без фреймворков)

### Данные и хранение
- **SQLite** (хранение истории/метрик/событий)
- **Excel (.xlsx)** (источник базы FAQ)

### Инфраструктура и DevTools
- **Docker + Docker Compose** (контейнеризация и запуск)
- **Makefile** (утилиты разработки)
- **Nginx** (опционально, для проксирования/деплоя — `deploy/nginx`)

### Внешние сервисы
- **SCIBOX API** (используется для поиска/классификации, если настроен ключ)


### Backend / API
- **FastAPI** `0.110.0`
- **Uvicorn** `0.29.0` (ASGI server)
- **Hypercorn** `0.16.0` 
- **Pydantic** `2.6.4`
- **pydantic-settings** `2.2.1`
- **SQLAlchemy** `2.0.36`
- **HTTPX** `0.27.0`

### Data / Processing
- **NumPy** `1.26.4`
- **Pandas** `2.2.1`
- **openpyxl** `3.1.5` 
- **simplemma** `0.8.1`

### External / AI
- **OpenAI SDK** `1.14.3` 

### Testing & Quality
- **pytest** `8.1.1`
- **pytest-asyncio** `0.23.5`
- **ruff** `0.3.4`
- **black** `24.3.0`

### Infrastructure
- **Docker / Docker Compose** 
- **Nginx** 


---

## Установка и запуск

### Требования
- Python 3.10+
- (Опционально) Docker + Docker Compose


### 1) Клонирование
~~~bash
git clone https://github.com/Qward1/T1.git
cd T1
~~~

### Локально
1) Создайте виртуальное окружение и установите зависимости:
~~~bash
python -m venv .venv

# Linux/macOS
source .venv/bin/activate

# Windows
.venv\Scripts\activate

pip install -r requirements.txt
~~~

2) Скопируйте `.env.example` → `.env` и заполните значения (см. [Настройка](#настройка)).

3) Запустите дев-сервисы локально:
~~~bash
python dev.py
~~~

По умолчанию поднимутся:
- API: http://127.0.0.1:8000
- Операторская панель: http://127.0.0.1:3000/index_clean.html
- Альтернативный статический сервер: http://127.0.0.1:3001/
- Аналитика: http://127.0.0.1:3000/analyst/

### Docker
1) Скопируйте `.env.example` → `.env` и заполните значения.

2) Соберите и запустите контейнеры:
~~~bash
docker compose up --build
~~~

После запуска:
- API: http://localhost:8000
- Операторская панель: http://localhost:3000
- Статический сервер: http://localhost:3001

Остановка и очистка:
~~~bash
docker compose down
~~~

SQLite-файлы лежат в `data/` и сохраняются между рестартами.

---

## Использование

### Поиск ответов
~~~bash
curl -X POST http://localhost:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "Как сменить пароль?"}'
~~~

### Классификация обращения
~~~bash
curl -X POST http://localhost:8000/api/classify \
  -H "Content-Type: application/json" \
  -d '{"text": "Не могу войти в аккаунт"}'
~~~

### Пересборка индекса FAQ
~~~bash
curl -X POST http://localhost:8000/api/index/rebuild \
  -H "X-Admin-Token: <ADMIN_TOKEN>"
~~~

---

## Настройка
Основные переменные окружения из `.env`:
~~~env
SCIBOX_API_KEY=your_api_key
SCIBOX_BASE_URL=https://api.scibox.ai/v1
FAQ_PATH=/absolute/path/to/faq.xlsx   # путь к Excel c базой ответов (опционально)
ADMIN_TOKEN=change_me                  # токен для защищённых эндпоинтов
~~~

---

## Команда проекта


| Участник | Роль | Вклад | Профиль |
|---|---|---|---|
| Дёмин Владислав | Backend, БД | Настройка сохранения и вызовов БД, разработка Backend, работа с API | https://github.com/Qward1 |
| Ромашкин Дмитрий | Backend, DS | Проработка основного функционала и архитектуры, промт-инжиниринг, работа с моделями | https://github.com/Geshka-D |
| Морозов Данил | Frontend, Дизайн | Разработка Frontend, продумывание и реализация интерфейса | https://github.com/4danm0 |

---

## Архитектура

Кратко:
- **Frontend (static)**: операторская панель + аналитика.
- **Backend (FastAPI)**: поиск/классификация/управление индексом.
- **Storage**: SQLite (`data/`).
- **External API**: SCIBOX (если используется для поиска/классификации).

Диаграмма (Mermaid):
~~~mermaid
flowchart LR
  U[Оператор/Аналитик (браузер)] --> FE[Frontend (static)]
  FE -->|HTTP JSON| API[FastAPI Backend]
  API --> DB[(SQLite /data)]
  API --> IDX[FAQ Index / Rebuild]
  API --> EXT[External API (SCIBOX)]
~~~

---

## Структура проекта
~~~text
frontend/            — одностраничный интерфейс операторов и страница аналитики
backend/             — FastAPI-приложение, обработчики, модели, доступ к данным
data/                — SQLite-файлы (история событий, чат, метрики)
tests/               — интеграционные проверки API
dev.py, Makefile     — утилиты для локального запуска
Dockerfile
docker-compose.yml
~~~

---

## Демонстрация работы

### Скриншоты

| Операторская панель | Аналитика |
| --- | --- |
| ![Операторская панель](https://github.com/user-attachments/assets/3587017c-94c4-45a5-8309-5e5dd37defda)
 | ![Аналитика]<img width="1839" height="924" alt="image" src="https://github.com/user-attachments/assets/41a9385c-f726-46ac-8ec1-f9fa166f2f51" /><img width="1775" height="924" alt="image" src="https://github.com/user-attachments/assets/28e33bc0-b6b4-4db8-9a06-4487efa3ca99" />
|

| Пользовательская панель |
| --- |
| ![Пользовательская панель](https://github.com/user-attachments/assets/a9525164-d9d6-4798-8aa3-3a01091d97d9)
|

### Демо (если есть)
- https://disk.yandex.ru/i/w5etHwmIw02v3g - видео работы
- https://drive.google.com/file/d/1bbyEQM_fU422N_zi1pW6FJ2zC8ZorhF7/view?usp=sharing - Презентация

---

## Финальный текст-заключение

**Почему проект важен:** Smart Support сокращает время ответа оператора за счёт быстрого поиска по базе знаний и уменьшает ручной труд благодаря автоклассификации и шаблонам. Аналитика позволяет контролировать качество и находить точки для улучшения.

**Чем отличается от аналогов:** проект объединяет в одном интерфейсе поиск, классификацию, шаблоны и метрики — оператору не нужно переключаться между разрозненными инструментами.

---

## План развития
- [ ] CI/CD workflow для сборки и проверки
- [ ] Документация OpenAPI и автогенерация SDK
- [ ] Расширенные дашборды с фильтрами по командам/категориям/времени
- [ ] Интеграции с внешними чатами (Slack/Telegram)
- [ ] A/B-тесты для шаблонов ответов

---

## Тестирование
- Локально: `make test`
- Форматирование: `make fmt`

---

## FAQ
- **Как обновить FAQ без рестарта?** Используйте `POST /api/index/rebuild` (нужен `X-Admin-Token`).
- **Можно ли хранить данные не в SQLite?** TODO: Добавить поддержку внешних БД.
- **Есть ли деплой?** TODO: Добавить инструкции по развертыванию в облаке.

---

## Лицензия
Проект распространяется под лицензией **MIT**. Полный текст — в файле `LICENSE`.

---

