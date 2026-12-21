# Dockerfile. Qt6 / C++ приложение

## Проверяем Dockerfile

```shell
cat Dockerfile
```

## Собираем образ

```shell
docker build -t qt6-app .
```

![alt text](DockBuild.png)

## Запускаем контейнер с пробросом X11

```shell
docker run -it --rm -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix:rw qt6-app
```

![alt text](DockRun.png)

![alt text](DockRun2.png)

## Удаление образа

```shell
docker rmi qt6-app
```

![alt text](Delate.png)