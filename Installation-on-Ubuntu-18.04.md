# Instructions for setting up GRAPLEr

The steps below explain the process of setting up GRAPLE in its minimal configuration

**Recommended Operating System version:** Ubuntu 18.04 Server LTS

**Recommended setup:**
+ One machine for [central manager](#central-manager-node) (handles matchmaking and negotiation)
+ One machine for [submit node](#submit-node) running Graple Web Service
+ At least one machine for [worker node](#worker-node)

**Note:** DO NOT use root user to set up GRAPLE. Use a regular user with sudo access instead. Otherwise, the set up won't work without several additional tweaks.

## Central Manager Node

Please perform update and dist-upgrade to install the latest distribution before proceeding.

### Recommended Installations
Install the following with apt:
+ python

### Installing IPOP
_IPOP is necessary if the worker nodes do not share the same network_
+ Download the latest release from Github
+ Extract and modify sample GroupVPN configuration
    - Set the following in CFx: xmpp_username, xmpp_password, xmpp_host
    - Set ip4 in BaseTopologyManager. See default values below:
        - 172.31.0.200 for submit node
        - 172.31.0.100 for central manager
        - 172.31.1.x for workers
+ Make IPOP run at startup by adding the following systemd scripts
    ```
    sudo vim /etc/systemd/system/ipopTincan.service
    ```
    ```
    [Unit]
    Description=IPOP Tincan service
    After=network.target

    [Service]
    ExecStart=/home/grapleadmin/ipopbin/ipop-tincan

    [Install]
    WantedBy=multi-user.target
    ```
    ```
    sudo vim /etc/systemd/system/ipopController.service
    ```
    ```
    [Unit]
    Description=IPOP controller service
    After=ipopTincan.service

    [Service]
    WorkingDirectory=/home/grapleadmin/ipopbin
    ExecStart=/usr/bin/python -m controller.Controller -c config/gvpn-config.json

    [Install]
    WantedBy=multi-user.target
    ```

+ Enable and start the services
    ```
    sudo systemctl enable ipopTincan ipopController
    sudo systemctl start ipopTincan ipopController
    ```

### Installing Condor
+ Download the current stable release from [htcondor website](http://research.cs.wisc.edu/htcondor/downloads/)
+ Run the following commands: (see NOTE below)

    ```
    sudo dpkg -i package.deb
    sudo apt -f install
    sudo dpkg -i package.deb
    sudo cp condor_config.local /etc/condor
    sudo systemctl start condor
    ```

NOTE: Copy the appropriate condor_config.local file for each machine

## Worker Node

__Follow the instructions for central manager first and then continue from below__

### Installing R

Run the following commands:
```
sudo sh -c 'echo "deb http://cran.rstudio.com/bin/linux/ubuntu xenial/" >> /etc/apt/sources.list'
gpg --keyserver keyserver.ubuntu.com --recv-key E084DAB9
gpg -a --export E084DAB9 | sudo apt-key add -
sudo apt update
sudo apt install r-base
```

### Installing glmtools
+ Download [glmtools binary](https://github.com/GRAPLE/GWS/blob/master/wiki_attach/worker/glm.tgz?raw=true)
+ Run the following commands:

	```
	sudo tar -xzf glm.tgz -C /
	```

### Installing GLMr

Install the following with apt:
+ libnetcdf-dev
+ python-pandas

Run the following R command in superuser mode:
```
remotes::install_github('usgs-r/glmtools')
devtools::install_github("GLEON/GLMr")
install.packages("rjson")
```

## Submit Node
__Follow the instructions for central manager first and then continue from below__

### Installing support software

Install the following with apt:
+ parallel
+ pigz

### Installing python dependencies

+ [mongodb-org](https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04)

Install the following with apt:
+ python-numpy
+ python-pandas
+ rabbitmq-server
+ python-pip

Install the following with pip:
+ Flask
+ Celery
+ pymongo

### Setting up GEMT
Download GEMT repository and create two folders named 'Experiments' and 'Results'. Create and setup the Filters directory as necessary.

The end result should look like this:
```
grapleService/
├── Experiments
├── Filters
│   ├── CCC_ALH_1May2016.R
│   ├── CCC_ALH_7May2016.json
│   ├── CCC_ALH_7May2016.R
│   ├── Extract_temp_OXY_oxy.R
│   └── ExtractVariables.R
├── GRAPLE_SCRIPTS
│   ├── ConsolidateResults.py
│   ├── CreateWorkingFolders.py
│   ├── Graple.py
│   └── SubmitGrapleBatch.py
└── Results
```

The GWS code can be placed elsewhere.

The absolute path of grapleService folder should be set as base_working_path in [gwsconfig.py](https://github.com/GRAPLE/GWS/blob/master/gwsconfig.py)
Set up the other parameters as necessary.


### Starting and stopping the service

The application should be running at <IP address>:5000 by default.
It should now be possible to use the application from [GRAPLEr](https://github.com/GRAPLE/GRAPLEr)

For best results, it is recommended to spawn multiple processes using uWSGI and Nginx.

### Installing and running uWSGI and Nginx

Install the following with apt:
+ nginx

**Note: ** GRAPLE works fine out of the box with nginx 1.14.0 configurations at `/etc/nginx/nginx.conf`. In newer versions, the configuration has been changed, causing problems for running GRAPLE. Newer versions with nginx 1.14.0 configurations work fine, though.

Install the following with pip:
+ uwsgi

Create a configuration file gws.ini (uWSGI configuration file for GWS) with the following content:
```
(in directory where gws.py is stored)$ vim gws.ini
```
```
[uwsgi]

module = gws
callable = app

# http-socket = :8000 # enable to run without nginx
master = true
processes = 5

socket = gws.sock
chmod-socket = 660
vacuum = true

die-on-term = true
```


Create a new file (server block configuration) for Nginx and with the following content:

NOTE: Replace x with your server IP or name.
```
sudo vim /etc/nginx/sites-available/gws.conf
```
```
server {
    listen 80;
    server_name xxx.xxx.xxx.xxx;
    client_max_body_size 200M;
    proxy_max_temp_file_size 0;
    uwsgi_max_temp_file_size 4096M;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/home/grapleadmin/GWS/gws.sock;
    }
}
```
For production server with SSL support use the following code instead:
```
server {
    listen 80;
    server_name graple.acis.ufl.edu;
    return 302 https://$server_name$request_uri;
}

server {
    client_max_body_size 2000M;
    proxy_max_temp_file_size 0;
    uwsgi_max_temp_file_size 0;

    listen 443 ssl http2 default_server;
    listen [::]:443 ssl http2 default_server;

    include snippets/graple-ssl-cert.conf;
    include snippets/ssl-params.conf;

    location / {
        include uwsgi_params;
        uwsgi_pass unix:/home/grapleadmin/GWS/gws.sock;
        add_header Accept-Ranges bytes;
        max_ranges 10;
    }
}
```

If you want to Use SSL, [Create a Self-Signed SSL Certificate for Nginx](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-18-04).

Link the new configuration to enable it:
```
sudo ln -s /etc/nginx/sites-available/gws.conf /etc/nginx/sites-enabled/
```

Restart Nginx by executing `sudo systemctl restart nginx.service`

Create systemd scripts for uWSGI, Celery and EMS with the following content:
```
sudo vim /etc/systemd/system/gwsUwsgi.service
```
```
[Unit]
Description=uWSGI instance to serve gws
After=network.target

[Service]
User=grapleadmin
Group=www-data
WorkingDirectory=/home/grapleadmin/GWS
ExecStart=/home/grapleadmin/.local/bin/uwsgi --ini gws.ini

[Install]
WantedBy=multi-user.target
```


```
sudo vim /etc/systemd/system/gwsCelery.service
```
```
[Unit]
Description=Celery workers to serve gws
After=network.target

[Service]
User=grapleadmin
WorkingDirectory=/home/grapleadmin/GWS
ExecStart=/home/grapleadmin/.local/bin/celery -A gws.celeryob worker --loglevel=info

[Install]
WantedBy=multi-user.target
```


```
sudo vim /etc/systemd/system/ems.service
```
```
[Unit]
Description=Experiment management service to support GWS
After=network.target

[Service]
User=grapleadmin
WorkingDirectory=/home/grapleadmin/GWS
ExecStart=/usr/bin/python ems.py
TimeoutStopSec=300

[Install]
WantedBy=multi-user.target
```

Enable and start the services:
```
sudo systemctl enable gwsCelery.service gwsUwsgi.service ems.service
sudo systemctl start gwsCelery.service gwsUwsgi.service ems.service
```