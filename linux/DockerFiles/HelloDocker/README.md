# Привет, Docker!


Собираем образ на базе Alpine. При запуске контейнер печатает сообщение и завершается.

## Сборка и запуск

Команды выполняются из папки этой работы, в терминале WSL.

```bash
docker build -t df-hello-world 
```
![alt text](DockerBuild.png)

## Запуск контейнера

```bash
docker run --rm df-hello-world
```

![alt text](DockerRun.png)

## Удаление образа

```bash
docker rmi df-hello-world
```

![alt text](DockerDelate.png)