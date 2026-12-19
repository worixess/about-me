# Локальный сервер моделей

Цель: изучить Ollama в рамках практики контейнеризации.

## Подготовка

```bash
docker --version
docker pull ollama/ollama:latest
```
![alt text](PullOllama.png)


## Проверка

```bash
docker run -d --name lab-ollama -p 127.0.0.1:11434:11434 ollama/ollama:latest
docker ps --filter name=lab-ollama
```
![alt text](LabOllama.png)


curl http://localhost:11434/api/tags; загрузка моделей не требуется.

## Очистка

```bash
docker rm -f lab-ollama
```