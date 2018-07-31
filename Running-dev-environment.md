# Running in dev environment without Docker

* Activate virtulanenv environment 
* Move to the app directory
* Execute `python3 main.py` to run the application server
* Execute `python3 scripts/collect_data.py` to run the collector and populate the db

# Running in dev environment with Docker

* Build the image file from the meteo-aviso-be directory: `docker build -t meteo-aviso-be:latest .`
* Run the container as explained in the Home page