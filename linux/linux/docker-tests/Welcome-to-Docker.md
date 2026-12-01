#### 1. Проверьте Докер
```shell
docker version
```

![alt text](image-8.png)


#### 2. Подготовьте Докер

```bash
docker ps -a
docker stop $(docker ps -q)
docker rm -f $(docker ps -aq)
docker volume prune -f
docker ps -a
docker images
```

#### 3. Проверка порта 8088

У меня порт 5000(решила поменять, проверить)
Я работаю на Windows, поэтому использовал `netstat` с `findstr`. Команда ничего не вернула, значит порт свободен:

```powershell
netstat -aon | findstr :5000
```


#### 4. Запуск контейнера

Создал и запустил контейнер из образа `docker/welcome-to-docker`, пробросив порт 5000 хоста на порт 80 контейнера:

```bash
docker run -d -p 5000:80 --name welcome-to-docker docker/welcome-to-docker
docker ps
```
![alt text](image-9.png)


## 5. Открыла ссылку https://localhost:5000 в браузере. Страница приветствия работает.

![alt text](image-1.png)