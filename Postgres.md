To connect to Postgres database: `docker run -it --rm --link meteo-aviso-postgres:postgres postgres psql -h postgres -U meteo` (Use `docker run -it --rm --link meteo-aviso-postgres:postgres tobi312/rpi-postgresql psql -h postgres -U meteo` in a rpi environment). 

If the container is already running, user: `docker exec -it meteo-aviso-postgres psql -U meteo`

Commands:
* Use \l to list databases
* Use \c meteo to connect to database
* Use \d to list tables
* Use \q to quit

To re-create the database:
* Connect to the database container: `docker exec -it meteo-aviso-postgres /bin/bash`
* Log in as postgres user: `su - postgres`
* Connect to the database: `psql` or `psql -U meteo`
* Delete the database: `drop database meteo;`
* Create again the database: `create database meteo;`
* Grant privileges to user meteo: `grant all privileges on database meteo to meteo;`
* If it's not already running, run manually the meteo-aviso-be container: `docker run -p 9090:9090 -p 9091:9091 --name meteo-aviso-be --link meteo-aviso-postgres:postgres -d meteo-aviso-be`
* Run a bash shell in the running container: `docker exec -it meteo-aviso-be /bin/bash`
* Run `python3 scripts/create_db.py`