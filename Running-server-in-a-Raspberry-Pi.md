## New images
For this architecture, doesn't work the official Python and Postgres docker images. For Postgresql, there is one image that works: **tobi312/rpi-postgresql**

### Installing Docker

#### Removing previous installation
In case Docker was installed before, we can uninstall it by:

* Find out what is the package `dpkg -l | grep -i docker`
* For example for docker.io: 

`sudo apt-get purge -y docker.io`

`sudo apt-get autoremove -y --purge docker.io`

`sudo apt-get autoclean`

* Remove images, containers, volumes: `sudo rm -rf /var/lib/docker`
* Remove docker from apparmor.d:`sudo rm /etc/apparmor.d/docker`
* Remove docker group: `sudo groupdel docker`

#### Installing Docker
* Just one command: `curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh`

#### Installing docker-compose
* Install required packages:

`apt update`

`apt install -y python python-pip`

* Install docker-compose from pip: `pip install docker-compose`

### Creating images manually

But we need to build another one for the Flask server, using an ubuntu base image:
* Use arm32v7/ubuntu as base image: `docker pull arm32v7/ubuntu`
* Run the container: `docker run --name rpi-python3 -it arm32v7/ubuntu:latest /bin/bash`
* Update the installer: `apt-get update`
* Install python3: `apt-get install python3`
* Install pip3: `apt-get install python3-pip`
* Create symbolic links: _python3 --> python_ and _pip3 --> pip_
* Install vim: apt-get install vim
* Install dev environment for Postgresql: `apt-get install libpq-dev`
* Install scipy: `apt-get install python3-scipy`
* Install uwsgi: `apt-get install uwsgi`
* Install uwsgi plugins: `apt-get install uwsgi-plugin-python3`
* Exit the container and commit the changes: `docker commit -m "Added another rpi Python server" -a "E. Garcia" rpi-python3 egaillera/rpi-python3:latest`
* Log in the docker hub: `docker login`
* Push the image to the hub: `docker push egaillera/rpi-python3`

This can be built using the dockerfile _Dockerfile_rpi_python3_ as well (see [[Docker Images|Base Docker Images]])

I had lot of problems to download (`docker pull`) the base images to the Raspberry. A workaround
is to pull them in another machine and then copy the images to the Raspberry, like this (same commands will work for the python image):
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
* Once is up&running, connect to the meteo-aviso-postgres container to create the database as explained in [Connection to Postgres](Postgres)

## Running the web server
* Download the repo to the Raspberry: `git clone https://github.com/egaillera/meteo-aviso-be`
* Remove for the requirements file uwsgi, scipy, numpy
* The start of uWSGI in the start.sh script should be modified: `uwsgi --plugin /usr/lib/uwsgi/plugins/http_plugin.so --plugin /usr/lib/uwsgi/plugins/python3_plugin.so --http 0.0.0.0:9090 --wsgi-file /home/meteo/meteo-aviso-be/app/main.py --callable app --stats 0.0.0.0:9091`
* Change first line of Docker file to `FROM egaillera/rpi-python3`before building the image
* Build the meteo-aviso-be image: `docker build -t meteo-aviso-be:latest .`