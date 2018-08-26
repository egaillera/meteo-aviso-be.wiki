## New images
For this architecture, doesn't work the official Python and Postgres docker images. Images to be used:
* resin/raspberrypi3-python for Python
* tobi312/rpi-postgresql
Lot of problems to build them from the Raspberry. To avoid it, it's possible to pull them in another machine, and then copy the images, like this (same commands fro the python image):
* `docker pull tobi312/rpi-postgresql`
* `docker save -o ./rpipostgres.tar tobi312/rpi-postgresql`
* Copy tar file to the Raspberry
* `docker load -i rpipostgresql.tar`

## Installing the Postgresql Database
Once installed the Postgresql image:
* Create the stopped container with the data: `docker run --name pgdata tobi312/rpi-postgresql echo "data only"`
* Setup the PostgreSQL service with systemd. Here is the systemd service file in /etc/systemd/system/docker-meteoaviso_db.service:

```
[Unit]
Description=Meteoaviso Postgres container
Requires=docker.service
After=docker.service

[Service]
Restart=always
ExecStart=/usr/bin/docker run --rm --name meteo-aviso-postgres -e POSTGRES_USER=meteo -e POSTGRES_PASSWORD=<password> -e POSTGRE
S_DB=meteo --volumes-from pgdata tobi312/rpi-postgresql
ExecStop=/usr/bin/docker stop -t 2 meteo-aviso-postgres
ExecStopPost=/usr/bin/docker rm -f meteo-aviso-postgres

[Install]
WantedBy=default.target
```
* Once is up&running, connect to the metro-aviso-postgres container to create the database as explained in [Connection to Postgres](Postgres)