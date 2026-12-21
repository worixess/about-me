# Java (Dockerfile)

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-java .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-java
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-java
```

![alt text](Delate.png)