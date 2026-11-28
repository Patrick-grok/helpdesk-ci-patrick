# Helpdesk CI

Айгунов Магомед Магомедсайгидович, группа 3Р1.

Helpdesk API — сервис заявок технической поддержки. Срок реакции: low — 480 мин, medium — 240, high — 60, critical — 15. Заявки хранятся в PostgreSQL.

## Запуск

```
docker compose up -d --build --wait
curl -f http://localhost:3000/health
docker compose down
```

Опубликованный образ:

```
export APP_IMAGE="ghcr.io/patrick-grok/helpdesk-ci-patrick:baed7e5c027806a2dbd4ed592756d642d2c9bdb9"
docker compose pull app
docker compose up -d --no-build --wait
```

## CI / Delivery / Deployment

CI — lint и тесты с PostgreSQL на каждый PR и push в main/develop. Delivery — после слияния в main образ публикуется в GHCR. Deployment не автоматический: образ запускается вручную по SHA.

## Ссылки

- PR feature/pipeline: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/1
- PR feature/critical-priority: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/2
- PR release/1.0.0 → main: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/3
- PR release/1.0.0 → develop: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/4
- Красный запуск: https://github.com/Patrick-grok/helpdesk-ci-patrick/actions/runs/46153453783
- Зелёный запуск: https://github.com/Patrick-grok/helpdesk-ci-patrick/actions/runs/46153739559
- Пакет GHCR: https://github.com/Patrick-grok/helpdesk-ci-patrick/pkgs/container/helpdesk-ci-patrick
- SHA выпуска 1.0.0: `baed7e5c027806a2dbd4ed592756d642d2c9bdb9`
