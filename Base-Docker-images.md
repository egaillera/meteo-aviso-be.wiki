We're using several base images to build the final _meteo-aviso-be_ image.

## x86 images (for Azure)
* Use the _dockerfiles/Dockerfile_meteoaviso_base_ to build a base image with the MeteoAviso dependencies: `docker build -t egaillera/meteo-aviso-base -f dockerfiles/Dockerfile_meteoaviso_base .` from the _meteo-aviso-be_ folder
* Use the _egaillera/meteo-aviso-base_ image as a base to build the final one via Dockerfile: `docker build -t meteo-aviso-be:latest -f Dockerfile .` from the _meteo-aviso-be_ folder

## arm images (for Raspberry Pi)
* Use the _dockerfiles/Dockerfile_rpi_python3_ to build a base image with the Python3 environment: `docker build -t egaillera/rpi-python3 -f Dockerfile_rpi_python3 .`
* Once the _rpi_python3_ image exists, use the _dockerfiles/Dockerfile_meteoaviso_base_rpi_ to build another image on top of the first one with the MeteoAviso dependencies: `docker build -t egaillera/meteo-aviso-base-rpi -f dockerfiles/Dockerfile_meteoaviso_base_rpi .`
* Use the _egaillera/meteo-aviso-base-rpi_ image as a base to build the final one via Dockerfile.rpi: `docker build -t meteo-aviso-be:latest -f Dockerfile.rpi .` from the _meteo-aviso-be_ folder