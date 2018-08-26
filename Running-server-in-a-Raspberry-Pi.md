## # New images
For this architecture, doesn't work the official Python and Postgres docker images. Images to be used:
* resin/raspberrypi3-python for Python
* tobi312/rpi-postgresql
Lot of problems to build them from the Raspberry. To avoid it, it's possible to pull them in another machine, and then copy the images, like this (same commands fro the python image):
* `docker pull tobi312/rpi-postgresql`
* `docker save -o ./rpipostgres.tar tobi312/rpi-postgresql`
* Copy tar file to the Raspberry
* `docker load -i rpipostgresql.tar`

## # Installing the Postgresql Database