# Smart Support

Инструмент для операторов поддержки, который объединяет поиск по базе FAQ, автоклассификацию обращений и аналитику качества в едином веб-интерфейсе.

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.10%2B-blue" alt="Python"></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-ready-00cc99" alt="FastAPI"></a>
  <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/License-MIT-lightgrey" alt="License"></a>
  <a href="#тестирование"><img src="https://img.shields.io/badge/Build-passing-brightgreen" alt="Build"></a>
</p>

## Содержание
- [Обзор](#обзор)
- [Возможности](#возможности)
- [Стек технологий](#стек-технологий)
- [Установка](#установка)
- [Использование](#использование)
- [Настройка](#настройка)
- [Скриншоты](#скриншоты)
- [Структура проекта](#структура-проекта)
- [План развития](#план-развития)
- [Как внести вклад](#как-внести-вклад)
- [Тестирование](#тестирование)
- [FAQ](#faq)
- [Лицензия](#лицензия)
- [Контакты](#контакты)

## Обзор
Smart Support помогает операторам находить готовые ответы, автоматически классифицировать обращения и отслеживать качество работы. Бэкенд реализован на FastAPI, фронтенд — статический, с минималистичной логикой на JavaScript, а данные и метрики хранятся в SQLite.

## Возможности
- 🔍 **Поиск по базе знаний** — семантический подбор до трёх релевантных ответов с порогом качества.
- 🧠 **Автоклассификация** — определение категории и подкатегории обращения с опцией подтверждения оператором.
- ✍️ **Готовые шаблоны** — перенос текста ответа в форму, орфографическая проверка и отправка в чат.
- 📊 **Аналитика** — витрина `/analyst` с ключевыми метриками точности и обзорами по команде.
- 📥 **Обратная связь** — сбор голосов по классификации и шаблонам, фиксация отзывов клиентов.
- 🔄 **Управление индексом** — пересборка FAQ индекса локально или через REST-эндпоинт.

## Стек технологий
- **Backend:** Python 3.10+, FastAPI, pydantic, httpx
- **Frontend:** HTML/CSS/JS без фреймворков
- **Данные:** SQLite, Excel для выгрузки FAQ
- **Инфраструктура:** Docker, docker-compose, Makefile utilities

## Установка
1. Клонируйте репозиторий и создайте виртуальное окружение:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Linux/macOS
   .venv\\Scripts\\activate     # Windows

   pip install -r requirements.txt
   ```
2. Скопируйте `.env.example` → `.env` и заполните значения ключей (см. [Настройка](#настройка)).
3. Запустите дев-сервисы локально:
   ```bash
   python dev.py
   ```
   По умолчанию поднимутся:
   - API: http://127.0.0.1:8000
   - Операторская панель: http://127.0.0.1:3000/index_clean.html
   - Альтернативный статический сервер: http://127.0.0.1:3001/
   - Аналитика: http://127.0.0.1:3000/analyst/

### Docker
1. Скопируйте `.env.example` → `.env` и задайте переменные.
2. Соберите и запустите контейнеры:
   ```bash
   docker compose up --build
   ```
3. После запуска:
   - API: http://localhost:8000
   - Операторская панель: http://localhost:3000
   - Статический сервер: http://localhost:3001

Остановка и очистка: `docker compose down`. SQLite-файлы лежат в `data/` и сохраняются между рестартами.

## Использование
### Поиск ответов
```bash
curl -X POST http://localhost:8000/api/search \
  -H "Content-Type: application/json" \
  -d '{"query": "Как сменить пароль?"}'
```

### Классификация обращения
```bash
curl -X POST http://localhost:8000/api/classify \
  -H "Content-Type: application/json" \
  -d '{"text": "Не могу войти в аккаунт"}'
```

### Пересборка индекса FAQ
```bash
curl -X POST http://localhost:8000/api/index/rebuild \
  -H "X-Admin-Token: <ADMIN_TOKEN>"
```

## Настройка
Основные переменные окружения из `.env`:
```env
SCIBOX_API_KEY=your_api_key
SCIBOX_BASE_URL=https://api.scibox.ai/v1
FAQ_PATH=/absolute/path/to/faq.xlsx   # путь к Excel c базой ответов (опционально)
ADMIN_TOKEN=change_me                  # токен для защищённых эндпоинтов
```

## Скриншоты
| Операторская панель | Аналитика |
| --- | --- |
| ![Screenshot](https://placehold.co/600x350?text=Operator+UI) | ![Screenshot](https://placehold.co/600x350?text=Analyst+Dashboard) |

## Структура проекта
```
frontend/            — одностраничный интерфейс операторов и страница аналитики
backend/             — FastAPI-приложение, обработчики, модели, доступ к данным
data/                — SQLite-файлы (история событий, чат, метрики)
tests/               — интеграционные проверки API
dev.py, Makefile     — утилиты для локального запуска
```

## План развития
- [ ] CI/CD workflow для сборки и проверки
- [ ] Документация OpenAPI и автогенерация SDK
- [ ] Расширенные дашборды с фильтрами по командам
- [ ] Интеграция с внешними чатами (Slack/Telegram)
- [ ] A/B-тесты для шаблонов ответов

## Как внести вклад
1. Форкните репозиторий и создайте ветку: `git checkout -b feature/my-feature`.
2. Соблюдайте стиль кода: `make fmt` перед коммитом.
3. Пишите тесты: `make test`.
4. Создайте pull request с описанием изменений и скриншотами (если фронтенд).

## Тестирование
- Локально: `make test`
- Форматирование: `make fmt`

## FAQ
- **Как обновить FAQ без рестарта?** Используйте `POST /api/index/rebuild` (нужен `X-Admin-Token`).
- **Можно ли хранить данные не в SQLite?** TODO: Добавить поддержку внешних БД.
- **Есть ли деплой?** TODO: Добавить инструкции по развертыванию в облаке.

## Лицензия
Проект распространяется под лицензией MIT. Полный текст смотрите в файле `LICENSE` (TODO: добавить файл при необходимости).

## Контакты
📧 Email: support-team@example.com  
💬 Issues: [GitHub Issues](https://github.com/your-org/smart-support/issues)
