# Pascal (Dockerfile)

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-pascal .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-pascal
```

![alt text](DockRun.png)

## Удаление контейнера

```shell
docker rmi df-pascal
```

![alt text](Delate.png)