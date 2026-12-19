# Хранилище ключей

Цель: изучить Redis в рамках практики контейнеризации.

## Подготовка

```bash
docker --version
docker pull redis:7-alpine
```
![alt text](PullRedis.png)


## Проверка

```bash
docker run -d --name lab-redis redis:7-alpine
docker ps --filter name=lab-redis
```
![alt text](LabRedis.png)


docker exec lab-redis redis-cli ping

## Очистка

```bash
docker rm -f lab-redis
```
