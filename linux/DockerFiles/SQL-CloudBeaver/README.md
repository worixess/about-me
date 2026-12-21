# PostgreSQL + CloudBeaver (Dockerfile)

## Проверка Dockerfile

```shell
cat Dockerfile
```

## Запускаем контейнеры

```shell
docker compose up -d
```

![alt text](Compose.png)

## Проверка

```shell
docker compose ps
```

![alt text](Checking.png)

## Веб-интерфейс в браузере

```shell
http://localhost:8978
```

![alt text](Site.png)

## Удаление контейнеров и образов

```shell
docker compose down -v
```

![alt text](Delate.png)