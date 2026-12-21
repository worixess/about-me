# Простое приложение на Python

## ## Проверяем Dockerfile

```shell
cat Dockerfile
```

![alt text](CheckDock.png)

## Собираем образ

```shell
docker build -t python-lab .
docker run --rm python-lab
```

![alt text](BuildDock.png)

## Запускаем контейнер

```shell
docker run --rm python-lab
```

![alt text](PythonRun.png)

## Удаление образа

```shell
docker rmi python-lab
```

![alt text](PythonDelate.png)