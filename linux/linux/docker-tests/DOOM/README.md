### 1. Запуск контейнера

```shell
docker run --rm -d --name doom -p 6901:6901 \
  --shm-size=512m \
  -e VNC_PW=local-lab-password \
  kasmweb/doom:1.19.0
docker ps
```

![alt text](StartDoom.png)

### 2. Заходим через браузер

Веб-интерфейс доступен по адресу https://localhost:6901/.

Ник: kasm_user
Пароль: local-lab-password

![alt text](Doom.png)

### 3. Заканчиваем

```shell
docker stop doom
```

![alt text](StopDoom.png)