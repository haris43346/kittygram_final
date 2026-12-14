# Kittygram

Kittygram — веб-приложение для публикации фотографий котов. Пользователи могут регистрироваться, добавлять фотографии и достижения питомцев, просматривать записи и редактировать свои публикации. Цель проекта — запуск приложения в контейнерах и автоматизация проверок, сборки и развёртывания.

## Технологии

- Python, Django, Django REST Framework и Gunicorn для API.
- React для пользовательского интерфейса.
- PostgreSQL для данных и Nginx для доступа к приложению, статике и медиа.
- Docker Compose для запуска сервисов и GitHub Actions для CI/CD.

Данные PostgreSQL сохраняются в томе `pg_data`, загруженные изображения — в `media`, статика фронтенда и админки — в `static`.

## Локальный запуск

Скопируйте `.env.example` в `.env` и задайте свои `SECRET_KEY` и `POSTGRES_PASSWORD`. Случайное значение можно получить командой `python3 -c 'import secrets; print(secrets.token_hex(32))'`. Используйте два разных значения.

```bash
cp .env.example .env
```

После заполнения `.env` запустите проект.

```bash
docker compose up -d --build --wait
docker compose exec backend python manage.py createsuperuser
```

Сайт доступен по адресу [http://localhost:9000](http://localhost:9000), а панель администратора по адресу [http://localhost:9000/admin/](http://localhost:9000/admin/). При первом запуске контейнер `backend` применяет миграции и собирает статику Django, а `frontend` копирует сборку React в общий том и завершается.

## GitHub Actions

Пуш в любую ветку запускает Ruff и тесты Django и React. После успешных тестов на пуше в `main` workflow публикует образы `kittygram_backend`, `kittygram_frontend` и `kittygram_gateway` в Docker Hub с тегами `latest` и SHA коммита. После публикации и успешного деплоя, если он включён, workflow отправляет сообщение в Telegram.

В форке `kittygram_final` добавьте следующие секреты в **Settings → Secrets and variables → Actions**. Репозитории трёх образов на Docker Hub должны быть публичными для автопроверки Практикума.

| Секрет | Значение |
| --- | --- |
| `DOCKERHUB_USERNAME` | Логин Docker Hub |
| `DOCKERHUB_TOKEN` | Токен Docker Hub с правом записи |
| `TELEGRAM_BOT_TOKEN` | Токен бота Telegram |
| `TELEGRAM_CHAT_ID` | ID чата, в котором бот может отправлять сообщения |

Если вы правите `.github/workflows/main.yml`, синхронизируйте его с копией в корне командой `cp .github/workflows/main.yml kittygram_workflow.yml`.

## Развёртывание рядом с Taski

На сервере нужен Docker Compose v2. Для SSH-пользователя создайте `~/kittygram` и положите туда `.env` на основе `.env.example`. Заполните `DOCKERHUB_USERNAME`, `SECRET_KEY`, `POSTGRES_PASSWORD` и `ALLOWED_HOSTS`. Для `ALLOWED_HOSTS` укажите доменное имя Kittygram без `https://`.

Во внешнем Nginx используйте отдельный HTTPS-сайт для Kittygram и направьте его на порт `9000`. Сохраните действующий HTTPS-сайт Taski на том же сервере. Ниже фрагмент для блока `server` домена Kittygram, где уже настроен TLS.

```nginx
client_max_body_size 20m;

location / {
    proxy_pass http://127.0.0.1:9000;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Для автоматического обновления добавьте секреты `SSH_HOST`, `SSH_USER`, `SSH_PRIVATE_KEY` и `SSH_KNOWN_HOSTS`. В `SSH_KNOWN_HOSTS` сохраните проверенную запись ключа сервера. Установите переменную `DEPLOY_ENABLED` в `true`. Если SSH работает на другом порту, укажите его в переменной `KITTYGRAM_SSH_PORT`. Workflow скопирует production Compose в `~/kittygram` и запустит образы опубликованного коммита. Если используете нестандартный `KITTYGRAM_PORT`, укажите тот же порт во внешнем Nginx.

Для ручного запуска загрузите `docker-compose.production.yml` в `~/kittygram` и выполните в этом каталоге `docker compose -p kittygram -f docker-compose.production.yml up -d --pull always --wait`.

## Проверка Практикума

Скопируйте `tests.yml.example` в `tests.yml` и укажите свой логин GitHub, логин Docker Hub и действующие HTTPS-адреса Kittygram и Taski. Оба адреса должны вести на один сервер. `SECRET_KEY=kittygram-local-check pytest` из корня проекта проверит файлы, доступность сайтов и публичных образов. Зависимости для запуска тестов перечислены в `backend/requirements.txt`.
