# Table of Contents
1. [List of containers](#containers)
2. [WiFi Reference Setup](#wifi)

## <a name="containers"/> List of containers

We release the following set of Docker containers on Docker Hub:

* empower-runtime: ([DockerHub](https://hub.docker.com/r/winlab/empower-runtime))

## <a name="wifi"/> WiFi Reference Setup

If you are running setup similar to [this](Reference-Network-setup#wtps) you can use the following Docker Compose file to run the controller and all its dependencies:

```yaml

version: "3.7"

services:

  runtime:
    network_mode: host
    image: winlab/empower-runtime
    depends_on:
      - mongo
      - influxdb
      - grafana

  influxdb:
    network_mode: host
    image: influxdb
    volumes:
      - ~/Docker/influxdb:/var/lib/influxdb

  mongo:
    network_mode: host
    image: mongo
    volumes:
      - ~/Docker/mongodb:/data/db

  grafana:
    network_mode: host
    image: grafana/grafana
    volumes:
      - ~/Docker/grafana:/var/lib/grafana
    depends_on:
      - influxdb
```

For the configuration of the controller, you can refer to [this](Configuring-up-the-Controller) page. Likewise, for the configuration of the WTP you can refer to [this](Setting-up-the-WTP) page.