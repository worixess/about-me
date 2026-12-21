# Консольное приложение на C++

## Проверяем Dockerfile

```shell
cat Dockerfile
```

![alt text](CheckDock.png)

## Собираем образ

```shell
docker build -t df-cpp .
```

![alt text](MadeDock.png)

## Запустим контейнер

```shell
docker run --rm df-cpp
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-cpp
```

![alt text](DockDelate.png)