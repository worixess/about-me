# Приложение на PHP

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-php .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-php
```

![alt text](DockRun.png)

## Удаление контейнера

```shell
docker rmi df-php
```

![alt text](Delate.png)