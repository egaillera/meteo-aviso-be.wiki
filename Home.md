Welcome to the meteo-aviso-be wiki!

To create meteo-aviso-be image: `docker build -t meteo-aviso-be:latest github.com/egaillera/meteo-aviso-be`

To run different containers

* MeteoAviso database: `docker run --name meteo-aviso-postgres -e POSTGRES_USER=meteo -e POSTGRES_PASSWORD=<password> -e POSTGRES_DB=meteo -d postgres`

* MeteoAviso backend: `docker run -p 9090:9090 -p 9091:9091 --name meteo-aviso-be --link meteo-aviso-postgres:postgres -d meteo-aviso-be`

* MeteoAviso data collector: `docker run -e "ENV=COLLECTOR" --name meteo-aviso-collector --link meteo-aviso-postgres:postgres -d meteo-aviso-be`

To open ports in the Azure environment:
* Go to the Virtual Machine
* Go to Endpoints menu
* Add or change the endpoint

### [Connection to Postgres](Postgres)