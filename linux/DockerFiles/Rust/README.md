# Приложение на Rust

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-rust .
```

![alt text](BuildDock.png)

## Запускаем контейнер

```shell
docker run --rm df-rust
```

![alt text](DockRun.png)

## Удаление контейнера

```shell
docker rmi df-rust
```

![alt text](Delate.png)