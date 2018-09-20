We're using several base images to build the final meteo-aviso-be image.

## x86 images (for Azure)
* Use _dockerfiles/Dockerfile_meteoaviso_base_ to build a base image with the MeteoAviso dependencies: `docker build -t egaillera/meteo-aviso-base -f Dockerfile_meteoaviso_base .`

## arm images (for Raspberry Pi)