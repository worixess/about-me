# PostgreSQL + pgAdmin (Dockerfile)

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Запускаем контейнеры

```shell
docker build -t df-pgadmin .
```

![alt text](DockBuild.png)

## Проверка

```shell
docker compose ps
```

![alt text](Compose.png)


## Веб-интерфейс в браузере

```shell
http://localhost:5050
```

![alt text](Site.png)

## Удаление контейнеров и образов

```shell
docker compose down -v
```

![alt text](Delate.png)