# RITA Docker Installation
#### Note: RITA requires docker-ce 17.06 or greater.
RITA requires access to Bro IDS log files as well as a configuration file.
In order to provide RITA with access to these files, use a docker bind mount.
RITA expects the configuration file to be mounted inside the container at `/root/.rita/config.yaml`
Once the configuration file has been loaded, RITA will then look for log files in the location specified.
Be sure to mount your log files in this location.
Finally, RITA needs access to a MongoDB server.

### Docker Compose
The easiest way to use RITA with Docker is docker-compose.
The following docker-compose file creates a MongoDB container and mounts the needed files into a RITA container.
```
version: '3'
volumes:
  db:
services:
  db:
    image: mongo
    restart: unless-stopped
    volumes:
      - db:/data/db
  rita:
    image: ocmdev/rita
    volumes:
     - ${BRO_LOGS:-./logs}:/logs/:ro
     - ./rita-docker.yaml:/root/.rita/config.yaml:ro
    links:
      - db
```

Edit rita-docker.yaml so that RITA accesses MongoDB at `db:27017` and RITA looks for logs at `/logs`.

In order to run RITA use the following commands:
```
export BRO_LOGS="path/to/bro/logs"
docker-compose run rita import
docker-compose run rita analyze
docker-compose run rita show-beacons -H -d A_DATABASE_NAME
```


