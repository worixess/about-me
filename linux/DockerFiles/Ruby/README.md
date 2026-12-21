# Приложение на Ruby

## Проверяем Dockerfile

```shell
car Dockerfile
```

## Собираем образ

```shell
docker build -t df-ruby .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-ruby
```

![alt text](DockRun.png)

## Удаление кониейнера

```shell
docker rmi df-ruby
```

![alt text](Delate.png)