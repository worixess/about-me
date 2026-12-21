# Приложение на TypeScript

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-typescript .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-typescript
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-typescript
```

![alt text](Delate.png)