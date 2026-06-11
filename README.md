# SponsorBlock Proxy

Локальный reverse proxy для [SponsorBlock API](https://sponsor.ajay.app/) на базе NGINX и Docker Compose.

Проксирует запросы на официальный сервер `https://sponsor.ajay.app` — удобно для расширения браузера, локальной разработки или обхода сетевых ограничений.

## Возможности

- Проксирование всего API SponsorBlock (`/api/*` и остальные пути)
- Проброс CORS-заголовков от upstream
- Настраиваемый порт через `.env`
- Healthcheck на `/health`
- Минимальная конфигурация — один контейнер NGINX

## Требования

Один из вариантов:

- [Docker](https://docs.docker.com/get-docker/) + [Docker Compose](https://docs.docker.com/compose/)
- [Podman](https://podman.io/) + `podman-compose` или встроенный `podman compose`

## Быстрый старт

```bash
git clone https://github.com/jf17/SponsorBlock-poxy
cd SponsorBlock-poxy

# опционально: скопировать и изменить порт
cp .env.example .env
```

### Docker

```bash
docker compose up -d
```

### Podman

Установка на Ubuntu/Debian:

```bash
sudo apt install podman podman-compose
```

Запуск:

```bash
podman-compose up -d
```

Или через встроенный compose-плагин Podman (если установлен):

```bash
podman compose up -d
```

> В `docker-compose.yml` используется полное имя образа `docker.io/library/nginx:alpine` — это нужно для Podman, который по умолчанию не резолвит короткие имена вроде `nginx:alpine`.

Прокси будет доступен по адресу **http://localhost:8080**.

### Проверка

```bash
# healthcheck
curl http://localhost:8080/health
# → ok

# запрос к API (404 — нормально, если у видео нет сегментов)
curl "http://localhost:8080/api/skipSegments?videoID=dQw4w9WgXcQ"
```

## Настройка

Скопируйте `.env.example` в `.env` и при необходимости измените порт:

```env
PORT=8080
```

| Переменная | По умолчанию | Описание              |
|------------|--------------|-----------------------|
| `PORT`     | `8080`       | Порт на хосте         |

## Использование с расширением SponsorBlock

В настройках расширения укажите адрес прокси вместо официального сервера:

```
http://localhost:8080
```

Если прокси запущен на другой машине в сети:

```
http://<ip-адрес>:8080
```

## Остановка

```bash
# Docker
docker compose down

# Podman
podman-compose down
# или: podman compose down
```

## Структура проекта

```
.
├── docker-compose.yml
├── .env.example
├── nginx/
│   └── conf.d/
│       └── default.conf   # конфигурация reverse proxy
└── README.md
```

## Как это работает

```
Клиент → NGINX (localhost:8080) → https://sponsor.ajay.app
```

NGINX принимает HTTP-запросы локально и перенаправляет их на официальный сервер SponsorBlock по HTTPS. Заголовок `Host` устанавливается в `sponsor.ajay.app`, чтобы upstream корректно обрабатывал запросы.

## Лицензия

[Apache License 2.0](LICENSE)
