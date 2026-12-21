# Qt5 / C++ (Dockerfile)

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-qt5 .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-qt5
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-qt5
```

![alt text](Delate.png)