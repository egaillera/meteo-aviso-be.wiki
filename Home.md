Welcome to the meteo-aviso-be wiki!

To create meteo-aviso-be image: `docker build -t meteo-aviso-be:latest .`

To run MeteoAviso database: `docker run --name meteo-aviso-postgres -e POSTGRES_USER=meteo -e POSTGRES_PASSWORD=<password> -e POSTGRES_DB=meteo -d postgres`

To run MeteoAviso backend: `docker run -p 5000:5000 --name meteo-aviso-be --link meteo-aviso-postgres:postgres -d meteo-aviso-be`

To connect to Postgres database: `docker run -it --rm --link meteo-aviso-postgres:postgres postgres psql -h postgres -U meteo`
* Use \l to list databases
* Use \c meteo to connect to database
* Use \d to list tables