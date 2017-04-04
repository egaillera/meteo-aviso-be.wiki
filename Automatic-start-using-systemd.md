To start/stop meteo-aviso-be services:

* Data collector: `sudo systemctl [start|stop] docker-meteoaviso_cl`
* Web server: `sudo systemctl [start|stop] docker-meteoaviso_be`

Example of a service configuration file in _/etc/systemd/system:_

`[Unit]`

`Description=Redis container`

`Requires=docker.service`

`After=docker.service`


`[Service]`

`Restart=always`

`ExecStart=/usr/bin/docker start -a redis_server`

`ExecStop=/usr/bin/docker stop -t 2 redis_server`


`[Install]`

`WantedBy=default.target`


If you intend to use this as a system service, put the above contents in a file in the `/etc/systemd/system directory, e.g. /etc/systemd/system/docker-redis_server.service`.
If you need to pass options to the redis container (such as --env), then you’ll need to use docker run rather than docker start. This will create a new container every time the service is started, which will be stopped and removed when the service is stopped. Make sure you don’t use “-d” for “detached mode”. The command run from “ExecStart” needs to run in the foreground.

`[Service]`

`...`

`ExecStart=/usr/bin/docker run --env foo=bar --name redis_server redis`

`ExecStop=/usr/bin/docker stop -t 2 redis_server`

`ExecStopPost=/usr/bin/docker rm -f redis_server`

`...`

To start using the service, reload systemd and start the service:
`systemctl daemon-reload`

`systemctl start docker-redis_server.service`


To enable the service at system startup, execute:

`systemctl enable docker-redis_server.service`