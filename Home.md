Welcome to the meteo-aviso-be wiki!

To create meteo-aviso-be image: `docker build -t meteo-aviso-be:latest github.com/egaillera/meteo-aviso-be`

To run different containers

* Data container to only hold data (check https://blog.danivovich.com/2015/06/29/running-postgres-in-docker/): `docker run --name pgdata postgres echo "data only"`

* MeteoAviso database (**remove -d for systemd service files**): `docker run --rm --name meteo-aviso-postgres -e POSTGRES_USER=meteo -e POSTGRES_PASSWORD=<password> -e POSTGRES_DB=meteo --volumes-from pgdata -d postgres`

* MeteoAviso backend (**remove -d for systemd service files**): `docker run -p 9090:9090 -p 9091:9091 --name meteo-aviso-be --link meteo-aviso-postgres:postgres -d meteo-aviso-be`

* MeteoAviso data collector (**remove -d for systemd service files**): `docker run -e "ENV=COLLECTOR" --name meteo-aviso-collector --link meteo-aviso-postgres:postgres -d meteo-aviso-be`. Optionally, add `-e "METEOCLIMATIC=True"` in case loading of Meteoclimatic stations is needed

To open ports in the Azure environment:
* Go to the Virtual Machine
* Go to Endpoints menu
* Add or change the endpoint

To run collector interactively:
* Run `docker run -it --link meteo-aviso-postgres:postgres meteo-aviso-be /bin/bash`
* Execute `export ENV=COLLECTOR`
* Run `../start.sh` from the app directory

To test connection:

`curl meteoaviso.cloudapp.net:9090`

### [Connection to Postgres](Postgres)