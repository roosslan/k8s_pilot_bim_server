## Introduction

This is yamls for an ASCON Pilot Server application.

## Pilot BIM Server

You could deploy Pilot Server + Pilot BIM Server

## Деплой

pilot-server_26.13.0.62219.zip -> https://pilot.ascon.ru/release \
./Ascon.Pilot.Daemon --admin ./settings.xml admin admin \
затем \
./Ascon.Pilot.Daemon ./settings.xml

docker volume create postgres_data \
compose.yaml - временный контейнер postgresql для миграции с файловой системы (после переноса файловых данных можно удалить) \
db_postgres.sql \
Подключаем файловую БД в pilot_admin

Переезд в БД: ./PostgresMigration ./settings.xml "Host=10.10.0.50:5432; Username=pilotuser; Include Error Detail=true; Password=pilotuserpass; DataBase=postgres" "myredis:6379, password=redispass" configurationdb admin admin

manager node: docker swarm init --advertise-addr "10.10.0.50" \
и join на воркерах. \
docker network create --driver overlay --attachable pilot-net \
cd manager-node-services && docker stack deploy -c docker-compose.yml pilot

