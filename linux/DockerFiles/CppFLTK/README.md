# Оконное приложение на C++ и FLTK

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t df-fltk .
```

![alt text](DockBuild.png)

## Запускаем контейнер

```shell
docker run --rm df-fltk
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-fltk
```

![alt text](Delate.png)