# Auth Service

FastAPI Auth-сервис с JWT аутентификацией, PostgreSQL и Redis.

## Технологии

- **FastAPI** — веб-фреймворк
- **SQLModel** — ORM
- **PostgreSQL** — хранение пользователей и истории входов
- **Redis** — хранение недействительных токенов (blacklist)
- **JWT** — access + refresh токены
- **bcrypt** — хеширование паролей

## Структура проекта

```
auth_service/
├── app/
│   ├── api/v1/endpoints/
│   │   └── auth.py         # Все эндпоинты
│   ├── core/
│   │   ├── config.py       # Настройки из .env
│   │   ├── security.py     # JWT и bcrypt
│   │   └── dependencies.py # Dependency Injection
│   ├── db/
│   │   ├── database.py     # Подключение к PostgreSQL
│   │   └── redis_client.py # Подключение к Redis
│   ├── models/models.py    # ORM модели
│   ├── schemas/auth.py     # Pydantic схемы
│   ├── services/auth_service.py  # Бизнес-логика
│   └── main.py
├── .env.example
├── docker-compose.yml
└── requirements.txt
```

## Запуск

```bash
cp .env.example .env
docker-compose up -d
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Swagger UI: http://localhost:8000/docs

## API эндпоинты

| Метод | URL | Описание | Авторизация |
|-------|-----|----------|-------------|
| POST | `/register` | Регистрация | Нет |
| POST | `/login` | Вход, получение токенов | Нет |
| POST | `/refresh` | Обновление access токена | Нет |
| PUT | `/user/update` | Изменение email/пароля | Bearer token |
| GET | `/user/history` | История входов | Bearer token |
| POST | `/logout` | Выход, инвалидация токена | Bearer token |

## Дополнительно

Реализовано хранение недействительных токенов в Redis (задание со звёздочкой).
При logout токен добавляется в Redis blacklist с TTL до истечения срока действия.
Если Redis недоступен — сервис продолжает работу без blacklist.
