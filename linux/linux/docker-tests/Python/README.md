### 1. Подготовка контейнера

```shell
docker ps -a
docker container prune -f
docker volume prune -f
docker ps -a
docker images
```

![alt text](Containers.png)

### 2. Создание проекта

```shell
mkdir my_python_script && cd my_python_script
echo "print('Hello from Python in Docker')" > script.py
cat > info.py << 'EOF'
import platform
import sys

print("Python:", sys.version.split()[0])
print("System:", platform.system(), platform.release())
print("Host:", platform.node())
print("Sum 1..100 =", sum(range(1, 101)))
EOF
ls -l
cat script.py
```

![alt text](projects.png)

### 3. Запуск скрипта

```shell
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
docker run --rm -v "$(pwd)":/app python:alpine python /app/info.py
docker ps -a
docker images python
```

![alt text](Scripts.png)

### 4. Удаление образа

```shell
docker rmi python:alpine
docker images
ls
```

![alt text](Delete.png)