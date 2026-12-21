# Приложение на C# (.NET) с публикацией

## Проверим Dockerfile

```shell
cat Dockerfiles
```

![alt text](CheckDock.png)

## Соберём образ

```shell
docker build -t df-dotnet .
```

![alt text](MadeDock.png)

## Запускаем образ и контейнер

```shell
docker run --rm df-dotnet
```

![alt text](DockRun.png)

## Удаление образа и контейнераа

```shell
docker rmi df-dotnet
```

![alt text](DockDelate.png)