### 1. Загрузка образа

```shell
docker pull alt:sisyphus
```

```shell
docker images
```

![alt text](Obraz.png)


### 2. Запуск контейнера

```shell
docker run -it --rm --name alt alt:sisyphus /bin/bash
```

### 3. Изучаем систему

```shell
uname -a
pwd
ls -la
```

![alt text](system.png)


```shell
cat /etc/os-release
```

![alt text](cat.png)

