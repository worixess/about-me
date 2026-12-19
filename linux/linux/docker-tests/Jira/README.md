# Система управления задачами

Цель: изучить Jira в рамках практики контейнеризации.

## Подготовка

```bash
docker --version
docker pull atlassian/jira-software:latest
```
![alt text](JiraDw.png)


## Проверка

```bash
docker run -d --name lab-jira -p 127.0.0.1:8086:8080 atlassian/jira-software:latest
docker ps --filter name=lab-jira
```
![alt text](LabJira.png)


Откройте интерфейс настройки; потребуется лицензия и достаточная память.

## Очистка

```bash
docker rm -f lab-jira
```