#### 1. Ищем в докере Nginx

```shell
docker search nginx
```

#### 2. Запускаем

```shell
docker run
```

![alt text](image-3.png)


#### 3. Проверяем images

```shell
dcker images
```

![alt text](image-4.png)


#### 4. Открыла контейнер через порт 81

![alt text](image-5.png)


#### 5. Статус образа

```shell
docker ps -a
```

![alt text](image-6.png)


#### 6. Смотрим, что у нас там в nginx

```shell
docker inspect nginx
```

![alt text](image-7.png)


