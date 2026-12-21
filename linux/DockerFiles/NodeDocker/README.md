# Node.js (Dockerfile)

## Провреяем Dockerfile

```shell
cat Dockerfile
```

## Собиарем образ

```shell
docker build -t df-nodejs .
```

![alt text](BuildDock.png)

## Запускаем контейнер

```shell
docker run --rm df-nodejs
```

![alt text](DockRun.png)

## Удаление образа

```shell
docker rmi df-nodejs
```

![alt text](Delate.png)
