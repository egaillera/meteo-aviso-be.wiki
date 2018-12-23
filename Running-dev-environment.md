# Running in dev environment without Docker

* Activate virtulanenv environment 
* Move to the app directory
* Execute `python3 main.py` to run the application server
* Execute `python3 scripts/collect_data.py` to run the collector and populate the db

# Running in dev environment with Docker

* Change the `server_name` in the `meteonginx` configuration file to localhost
* Build the image file from the meteo-aviso-be directory: `docker build -t meteo-aviso-be:latest .`
* Run the container as explained in the [[Home page|Home]]

# Running in dev environment with uWSGI
Instead of using the start.sh script, run it manually: `uwsgi --http 0.0.0.0:9090 --wsgi-file /Users/egi/work/VirtualEnvs/meteo-aviso-be/app/main.py --callable app --stats 0.0.0.0:9091 -H /Users/egi/work/VirtualEnvs/meteo-aviso-be`