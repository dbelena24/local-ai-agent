# Локальный AI-агент

Проект локального AI-агента для работы с кодом. Инфраструктура запускается через Docker Compose, локальная языковая модель работает с помощью Ollama.

## Технологии

- Docker
- Docker Compose
- Ollama
- Qwen 3.5

## Запуск

Запустить Ollama:

```powershell
docker compose up -d
```

Загрузить модель:

```powershell
docker compose exec ollama ollama pull qwen3.5:0.8b
```

Проверить доступность API:

```powershell
Invoke-RestMethod http://localhost:11434/api/tags
```

Остановить контейнер:

```powershell
docker compose down
```

## Структура проекта

```text
local-ai-agent/
├── compose.yaml
├── README.md
└── .gitignore
```

## Статус проекта

Настроена локальная среда Ollama с запуском через Docker Compose. Разработка AI-агента продолжается.
