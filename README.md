# GOST Docker Proxy

Лёгкий HTTP proxy relay на базе GOST в Docker.

## Возможности

- Развёртывание через Docker Compose
- Настройка через `.env`
- Работа через upstream proxy
- Автоматический рестарт контейнера

---

## Установка Docker и Docker Compose

### Ubuntu / Debian

Обновление системы:

```bash
sudo apt update && sudo apt upgrade -y
```

Установка Docker:

```bash
curl -fsSL https://get.docker.com | sh
```

Добавление пользователя в docker группу:

```bash
sudo usermod -aG docker $USER
```

Применить группу без перелогина:

```bash
newgrp docker
```

Проверка Docker:

```bash
docker --version
docker compose version
```

---


## docker-compose.yml

```yaml
services:
  gost:
    image: pahud/gost-docker
    container_name: gost

    restart: unless-stopped

    ports:
      - "${LISTEN_PORT}:${LISTEN_PORT}"

    command:
      - gost
      - -D
      - -L=:${LISTEN_PORT}
      - -F=http://${PROXY_USER}:${PROXY_PASS}@${UPSTREAM_HOST}:${UPSTREAM_PORT}
```

---

## .env.example

```env
LISTEN_PORT=8080

PROXY_USER=your_user
PROXY_PASS=your_password

UPSTREAM_HOST=1.2.3.4
UPSTREAM_PORT=8000
```

---


## Запуск

Скопируйте пример env файла:

```bash
cp .env.example .env
```

Отредактируйте `.env` и укажите свои параметры.

Запуск контейнера:

```bash
docker compose up -d
```

---

## Проверка логов

```bash
docker logs -f gost
```

---

## Проверка прокси

```bash
curl --proxy http://127.0.0.1:8080 https://ifconfig.me
```

---

## Остановка

```bash
docker compose down
```

---

## Схема работы

```text
Клиент
  ↓
Ваш сервер :8080
  ↓
Контейнер GOST
  ↓
Upstream Proxy
  ↓
Интернет
```

---


## License

MIT
