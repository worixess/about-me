# Flask + Python мини-проектик

## Проверка Dockerfile

```shell
cat Dockerfile
```

![alt text](CheckDock.png)

## Собираем обрвз

```shell
docker build -t df-flask .
```

![alt text](MadeDock.png)

## Запускаем контейнер

```shell
docker run -d --name df-flask -p 5000:5000 df-flask
```

![alt text](StartRun.png)

## Проверяем состояние

```shell
docker ps --filter name=df-flask
```

![alt text](CheckStatus.png)

## Открываем образ в браузере

```shell
Ссылка: http://localhost:5000
```

![alt text](OpenHost.png)

## Удаление контейнера и образа

```shell
docker rm -f df-flask && docker rmi df-flask
```

![alt text](DockDelate.png)
