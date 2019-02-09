### Login to Azure
Got to https://portal.azure.com to login with your Microsoft account

### Start the virtual machine
* Go the Virtual Machines menu in the left pane
* Select the _meteoaviso_ virtual machine
* Clic in the ˙˙˙ on the right of the row and select _start_

### SSH access to virtual machine
`ssh -l meteo -i ~/.ssh/id_rsa_meteo_azure meteoaviso.cloudapp.net `

### Using docker-compose
* Change `docker-compose.yaml` to version 2. Environment doesn't support version 3`
* Copy manually the `meteonginx.conf` file. `docker cp meteonginx.conf meteo-aviso-nginx:/etc/nginx/conf.d/.`