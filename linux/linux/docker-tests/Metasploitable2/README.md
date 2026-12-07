### 1. Подготовка контейнера

```shell
docker ps -a
docker container prune -f
docker volume prune -f
docker ps -a
docker images
```

![alt text](Containers.png)

### 2. Проверка порта

```shell
ss -tuln | grep ':8086'
```

![alt text](CheckPort.png)


### 3. Загружаем образ

```shell
docker pull tleemcjr/metasploitable2
docker images
```

![alt text](Obraz.png)

### 4. Запуск контейнера

```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

![alt text](Zapusk.png)

## Информация о системе

```shell
whoami
cat /etc/lsb-release
uname -a
```

![alt text](Info.png)

## Какие сервисы запущены

```shell
netstat -tlnp
ls /var/www
```

![alt text](CheckServ.png)


### 5. Веб-интерфейс

```shell
exit
docker run -dit --name metasploitable2-web \
  -p 127.0.0.1:8086:80 \
  tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
docker ps -a
```

![alt text](Veb.png)

Открываем http://localhost:8086 в браузере. Появилась главная страница Metasploitable2 со ссылками на TWiki, phpMyAdmin, Mutillidae, DVWA и WebDAV:

![alt text](LocalHost.png)


## Мониторим

```shell
docker stats --no-stream
docker logs metasploitable2-web | tail -n 25
```

![alt text](Monitorim.png)


### 6. Удаляем контейнеры и образ

```shell
docker stop metasploitable2-web
docker rm metasploitable2 metasploitable2-web
docker rmi tleemcjr/metasploitable2
docker ps -a
docker images
```

![alt text](Delete.png)