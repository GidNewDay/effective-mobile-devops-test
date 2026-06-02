# Effective Mobile Test Task — DevOps

Простое веб-приложение, развёрнутое в Docker-контейнерах с nginx в качестве reverse proxy.

## 🏗 Архитектура проекта

```text
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│      Хост       │       │    nginx-proxy  │       │     backend     │
│    (Порт 80)    │──────▶│    (Порт 80)    │──────▶│   (Порт 8080)   │
└─────────────────┘       └─────────────────┘       └─────────────────┘
         │                         │                         │
         └─────────────────────────┼─────────────────────────┘
                                   │
                         Docker Сеть: app_network
```


**Поток запроса:**
1. Пользователь делает `curl http://localhost` (порт 80 на хосте)
2. Nginx (контейнер) принимает запрос и проксирует его на `http://backend:8080`
3. Backend (Node.js) отвечает текстом `"Hello from Effective Mobile!"`
4. Nginx возвращает ответ пользователю

> ⚠️ Backend **не доступен напрямую** с хоста — только через nginx внутри Docker-сети.

## 🚀 Как запустить

### Требования
- Docker ≥ 20.10
- Docker Compose V2 (команда `docker compose`)

### Запуск
```bash
# Собрать и запустить контейнеры в фоновом режиме
docker compose up -d --build

# Просмотреть логи (опционально)
docker compose logs -f

# Основной тест — должен вернуть приветствие
curl http://localhost
# Ожидаемый ответ: Hello from Effective Mobile!

# Проверка изоляции — порт 8080 не должен быть доступен с хоста
curl http://localhost:8080
# Ожидаемый результат: Connection refused
```

# 📁 Структура проекта
```text
.
├── backend/
│   ├── Dockerfile      # Сборка backend-образа
│   └── app.js          # Node.js HTTP-сервер
├── nginx/
│   └── nginx.conf      # Конфигурация reverse proxy
├── docker-compose.yml  # Оркестрация сервисов
├── .gitignore          # Исключения для Git
└── README.md           # Этот файл
```
# Пересобрать образы без кэша
docker compose build --no-cache

# Удалить контейнеры и тома
docker compose down -v

# Проверить конфигурацию nginx (без запуска)
docker compose run --rm nginx nginx -t