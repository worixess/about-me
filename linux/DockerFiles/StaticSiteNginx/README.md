# Статическиий сайт на веб-версии Nginx


## Проверяем Dockerfile

```shell
cat Dockerfile
```

![alt text](CheckDock.png)

## Собираем образ

```shell
docker build -t df-my-site .
```

![alt text](BuildDock.png)

## Запускаем контейнер

```shell
docker run -d --name df-my-site -p 8091:80 df-my-site
```

![alt text](Madesite.png)

## Проверяем состояние контейнера

```shell
docker ps --filter name=df-my-site
```

## Проверяем сай через браузер или curl

```shell
curl -sI http://localhost:8091/ | head -n 5
```

![alt text](StaticSite.png)

## Удаление контейнера и образа

```shell
docker rm -f df-my-site && docker rmi df-my-site
```

![alt text](RemoveDock.png)