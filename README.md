# Helpdesk CI

Учебный сервис регистрации заявок в техническую поддержку. Дисциплина 3253.ДЕВ.F.26О DevOps, КТ 3.

**Выполнил:** Айгунов Магомед Магомедсайгидович, группа 3Р1.

## Назначение IT-сервиса

Helpdesk API принимает заявки службы поддержки (VPN, рабочие станции, доступ к сервисам) и рассчитывает срок реакции по регламенту: low — 480 минут, medium — 240, high — 60, critical — 15. Заявки хранятся в PostgreSQL.

Моя IT-проблема для проверки стенда: **«Printer in room 305 does not print»** (приоритет high, срок реакции 60 минут). Задача от IT-службы: недоступность корпоративного сервиса («Git server unavailable») должна получать приоритет critical со сроком реакции 15 минут.

## Инструменты

Node.js 22 (не ниже 22.13), npm, Git, Docker Desktop с интеграцией Ubuntu/WSL либо Docker Desktop для macOS. Команды выполняются в Bash.

## Проверки

```
npm ci
npm run lint
npm test
docker compose -f compose.test.yaml up -d --wait
DB_NAME=helpdesk_test DB_PORT=55432 npm run test:integration
docker compose -f compose.test.yaml down
```

Интеграционные тесты обращаются к настоящей отдельной БД helpdesk_test. Рабочая база helpdesk не затрагивается.

## Локальный запуск

```
docker compose up -d --build --wait
docker compose ps
curl -f http://localhost:3000/health
curl -f -H "Content-Type: application/json" -d '{"title":"Printer in room 305 does not print","priority":"high"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
```

Том helpdesk_data сохраняется. Не используйте down -v. Учебный пароль local_training_only предназначен только для локального стенда и одноразовой БД CI.

## Запуск опубликованного образа из GHCR

```
export APP_IMAGE="ghcr.io/patrick-grok/helpdesk-ci-patrick:baed7e5c027806a2dbd4ed592756d642d2c9bdb9"
docker compose pull app
docker compose up -d --no-build --wait
docker compose images
curl -f http://localhost:3000/health
curl -f -H "Content-Type: application/json" -d '{"title":"Git server unavailable","priority":"critical"}' http://localhost:3000/tickets
curl -f http://localhost:3000/tickets
docker compose down
unset APP_IMAGE
```

## Pipeline

Файл: `.github/workflows/ci-cd.yml` (workflow «Helpdesk CI-CD»). Запускается на push и pull_request в main и develop.

| Job | Зависит от | Что делает |
|---|---|---|
| lint | — | ESLint |
| test | lint | Jest: 8 unit-тестов SLA и 4 интеграционных теста API + SQL с сервисом PostgreSQL (DB_HOST=localhost, порт 5432) |
| build-and-push | test | Только при push в main: сборка Docker-образа и публикация в GHCR с тегами `полный SHA` и `latest` через GITHUB_TOKEN |

Ветки main и develop защищены: слияние только через Pull Request, обязательны проверки lint и test, ветка должна быть актуальной, обход правил администратором запрещён.

**CI, Delivery и Deployment.** CI — каждое изменение автоматически проверяется (lint, unit, API/SQL) до слияния. Continuous Delivery — после слияния в main автоматически собирается и публикуется готовый к запуску образ в GHCR. Continuous Deployment в этой работе нет: образ не разворачивается в production автоматически, его запуск выполняется вручную в локальном стенде по SHA-тегу.

## Ссылки на сдачу

- Репозиторий: https://github.com/Patrick-grok/helpdesk-ci-patrick
- PR feature/pipeline → develop: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/1
- PR feature/critical-priority → develop: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/2
- PR release/1.0.0 → main: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/3
- PR release/1.0.0 → develop: https://github.com/Patrick-grok/helpdesk-ci-patrick/pull/4
- Красный запуск (тест critical до исправления, Unknown priority): https://github.com/Patrick-grok/helpdesk-ci-patrick/actions/runs/46153453783
- Зелёный повторный запуск того же PR (8 unit, 4 integration): https://github.com/Patrick-grok/helpdesk-ci-patrick/actions/runs/46153739559
- Пакет GHCR: https://github.com/Patrick-grok/helpdesk-ci-patrick/pkgs/container/helpdesk-ci-patrick
- Образ: `ghcr.io/patrick-grok/helpdesk-ci-patrick`
- Полный SHA выпуска 1.0.0: `baed7e5c027806a2dbd4ed592756d642d2c9bdb9` (коммит main, на который указывает git-тег v1.0.0). Образ: `ghcr.io/patrick-grok/helpdesk-ci-patrick:baed7e5c027806a2dbd4ed592756d642d2c9bdb9`. Git-тег v1.0.0 и тег образа SHA — разные метки.
