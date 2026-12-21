# PostgreSQL + Adminer (Dockerfile)

## Проверяем Dockerfile

```shell
cat Dockerfile
```
![alt text](CheckDock.png)

## Запускаем контейнеры

```shell
docker compose up -d
```

![alt text](DockCompose.png)

## Проверка

```shell
docker compose ps
```

![alt text](Compose.png)

## Веб-интерфейс в браузере

```shell
http://localhost:8081
```

![alt text](Site.png)

## Удаление кнтейнера и образа

```shell
docker compose down -v
```

![alt text](Delate.png)