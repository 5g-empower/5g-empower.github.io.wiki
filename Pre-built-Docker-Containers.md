We release a set of pre-built Docker containers on Docker Hub.

The following containers are available:

* [empower-runtime](runtime): ([DockerHub](https://hub.docker.com/r/winlab/empower-runtime))

## <a name="runtime"/> empower-runtime

You can use the following Docker Compose file to run the controller and all its dependencies:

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

For the configuration of the controller you can refer to [this](Configuring-up-the-Controller) page.
