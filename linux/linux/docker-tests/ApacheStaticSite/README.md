### 1. Подготовка контейнера

```shell
docker ps -a
docker container prune -f
docker volume prune -f
docker ps -a
docker images
```

![alt text](Begin.png)

### 2. Проверка порта

```shell
ss -tuln | grep :8081
```

![alt text](CheckPort.png)

### 3. Создание папки для работы

```shell
cd ~ && mkdir my-detishe && cd my-detishe && touch index.html
echo '<h1>Hello Docker!</h1>' > index.html
cat index.html
```

Чтобы на странице нормально отображался русский язык, добавил в начало файла тег <meta charset="UTF-8">:

```shell
sed -i '1i <meta charset="UTF-8">' index.html
cat index.html
ls -la
```

![alt text](MyDetishe.png)

### 4. Запускаем Apache c монтирванием папки

```shell
docker run -d \
  --name my-apache-site \
  -p 8081:80 \
  -v $(pwd):/usr/local/apache2/htdocs \
  httpd:alpine
docker ps
```

![alt text](ApacheMont.png)

Открываем http://localhost:8081 в браузере, Apache отдаёт нам файл:

![alt text](HelloApache.png)




