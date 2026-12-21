# Консольное приложение на C++ и FTXUI

## Проверяем Dockerfile

```shell
cat Dockerfile
```

![alt text](CheckDock.png)

## Собираем образ

```shell
docker build -t df-ftxui .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-ftxui
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-ftxui
```

![alt text](Delate.png)