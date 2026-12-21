# Псевдографическое приложение на C++ и FTXUI (Wow)

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-ftxui-wow .
```

![alt text](Build.png)

## Запускаем контейнер

```shell
docker run --rm df-ftxui-wow
```

![alt text](WowFTXUI.png)

## Удаление образа

```shell
docker rmi df-ftxui-wow
```

![alt text](Delate.png)