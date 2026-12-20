# Fecho

Запуск Fecho одним Docker Compose стеком.

![Веб-плеер](https://raw.githubusercontent.com/fecho-project/fecho-backend/main/docs/screenshots/web-music.png)
![Android-приложение](https://raw.githubusercontent.com/fecho-project/fecho-android/main/docs/screenshots/screenshots.jpg)

## Компоненты

| Репозиторий | Назначение | В интернет |
|---|---|---|
| [fecho-backend](https://github.com/fecho-project/fecho-backend) | Сервер (API, БД, сокеты) + веб-плеер | Да (через HTTPS-прокси) |
| [fecho-world](https://github.com/fecho-project/fecho-world) | Поиск во внешних источниках (опционально) | Нет (только для бэкенда) |
| [fecho-android](https://github.com/fecho-project/fecho-android) | Android-клиент (опционально) | Ходит в `fecho-backend` |

## Запуск

1. Скопировать конфиг:
   ```bash
   cp .env.example .env
   ```
2. Заполнить в `.env` ключи (`APP_KEY`, `DB_PASSWORD`, `REVERB_APP_KEY`, `REVERB_APP_SECRET`):
   ```bash
   echo "APP_KEY=base64:$(openssl rand -base64 32)"
   echo "DB_PASSWORD=$(openssl rand -hex 16)"
   echo "REVERB_APP_KEY=$(openssl rand -hex 16)"
   echo "REVERB_APP_SECRET=$(openssl rand -hex 16)"
   ```
3. Если нужен поиск треков (`fecho-world`), раскомментировать в `.env`:
   ```ini
   COMPOSE_PROFILES=world
   WORLD_URL=http://world:8000
   WORLD_API_KEY=<ключ>
   ```
4. Поднять стек и создать админа:
   ```bash
   docker compose up -d --build
   docker compose exec backend php artisan user:create admin --admin
   ```
5. Открыть `http://localhost:8080`.

## Reverse Proxy

Внутри контейнера `backend` уже работает свой nginx (отдаёт аудио через `X-Accel-Redirect` и проксирует сокеты `/app/` на `reverb`).

Если ставите перед Docker внешний прокси для HTTPS и домена (Nginx, Caddy, Nginx Proxy Manager, Traefik), направьте его на `http://<host>:8080`, укажите домен в `APP_URL` и включите:
- **WebSockets** (`/app/`) - для живых обновлений в вебе;
- **лимит тела запроса от 210 МБ** (`client_max_body_size 210m`) - иначе внешний Nginx отрежет загрузку аудио с ошибкой `413`;
- **`proxy_buffering off`** - чтобы аудио-поток уходил сразу, без буферизации.

Если прокси в отдельной Docker-сети (`proxy`), подключайте оверрайд и направляйте на `http://fecho:80`:
```bash
docker compose -f docker-compose.yml -f docker-compose.proxy.yml up -d
```

## Обновление

БД (`fecho_db`) и медиа (`fecho_media` / `MEDIA_DIR`) при обновлении не затрагиваются, миграции идут при старте:
```bash
docker compose build --no-cache && docker compose up -d
```

## Бэкап и восстановление

Бэкапить и восстанавливать нужно обе части вместе - базу данных и медиафайлы (`storage/app/private`), иначе в базе будут записи без аудио и обложек.

```bash
# Бэкап БД и медиа
docker compose exec -T db pg_dump -U fecho --clean --if-exists --no-owner fecho | gzip > fecho-db.sql.gz
docker compose exec -T backend tar czf - -C /var/www/html/storage/app/private . > fecho-media.tar.gz

# Восстановление (на запущенном стеке)
gunzip -c fecho-db.sql.gz | docker compose exec -T db psql -U fecho -d fecho
docker compose exec -T backend sh -c "tar xzf - -C /var/www/html/storage/app/private && chown -R www-data:www-data /var/www/html/storage/app/private" < fecho-media.tar.gz
```

Если в `.env` указан `MEDIA_DIR`, папку с медиа можно копировать и восстанавливать напрямую на диске без `tar`.
