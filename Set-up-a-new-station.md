# Set up a new station

We'll go though doing a “hypot” station in the “hypot” experiment…

## Create a station config file

-   ssh sam@samwebgpvm05 (or wherever stations live now)
-   Create a directory for the new station logs at
    /home/sam/logs/station_hypot  
    @ mkdir logs/station_hypot @
-   cd config
-   Copy an existing station configuration YAML file  
    @ cp station_icarus.yaml station_hypot.yaml @
-   (Optional) If needed, specific file_schema_mapping.json and
    location_map files may be provided (use one of the other experiments
    as a basis), otherwise specify the generalized versions in the
    config file.

## Map the station in the Nginx config

-   Add a location directive to /home/sam/config/nginx/nginx.conf that
    configures the reverse proxying
        location /sam/sbn/stations/sbn/ {
            proxy_pass http://sbn/;
        }

<!-- -->

-   Add an entry to /home/sam/config/nginx/sam_servers.conf that routes
    incoming Nginx traffic to the Unix socket the uWSGI station
    application listens on
        upstream sbn {
        server unix:/var/tmp/station_sbn.sock;
        }

### Add the station to the supervisord configuration

-   Add an entry to /home/sam/config/supervisor.conf which specifies how
    to start the station

<!-- -->

    [program:station_sbn]
    command = /home/sam/bin/samstationng /home/sam/venv/sam_station_venv /home/sam/config/%(program_name)s.yaml
    autorestart = true
    stdout_logfile = /home/sam/logs/%(program_name)s/stdouterr.log
    redirect_stderr = true

-   Instruct Supervisor to reread its configuration
-   Supervisor is controlled by the Python virtual environment at
    /home/sam/venv/supervisor_venv
        source /home/sam/venv/supervisor_venv/bin/activate
        supervisorctl update

## Configure the station in the SAM database

Currently there are no client commands to modify station settings, and
disk and group changes require a restart to take effect. So the station
set up requires using curl directly.

Add the station to the database:

    $ curl --data-urlencode "name=hypot" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations

Add disks to station:

    $ curl --data-urlencode "node=dcache" --data-urlencode "mountpoint=enstore:/pnfs/hypot" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations/name/hypot/disks
    $ curl --data-urlencode "node=dcache" --data-urlencode "mountpoint=virtual:dcache:/pnfs/hypot/scratch" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations/name/hypot/disks
    $ curl --data-urlencode "node=dcache" --data-urlencode "mountpoint=virtual:dcache:/pnfs/hypot/persistent" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations/name/hypot/disks
    $ curl --data-urlencode "node=hypotdata" --data-urlencode "mountpoint=virtual:hypotdata:/hypot/data" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations/name/hypot/disks

… and to SAM:

    $ samweb -e hypot add-data-disk enstore:/pnfs/hypot
    $ samweb -e hypot add-data-disk dcache:/pnfs/hypot/persistent
    $ samweb -e hypot add-data-disk dcache:/pnfs/hypot/scratch
    $ samweb -e hypot add-data-disk hypotdata:/hypot/data
    $ samweb -e hypot list-data-disks

  
and a group:

    $ samweb -e hypot add-value groups hypot
    $ curl --data-urlencode "group=hypot" -k --cert /tmp/x509up_u$(id -u) https://samweb.fnal.gov:8483/sam/hypot/api/stations/name/hypot/groups
