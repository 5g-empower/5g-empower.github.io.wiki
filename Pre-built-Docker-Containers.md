We release a set of pre-built Docker containers trought Docker Hub.

The following containers are available:

* [empower-runtime](#runtime) ([DockerHub](https://cloud.docker.com/u/winlab/repository/docker/winlab/empower-runtime))

This guide assumes that you have Docker installed and correctly configured on your machine.

## <a name="runtime"/> empower-runtime

Before starting the containers you must create the directories to be mounted as volumes:

```bash
mkdir -p ~/Docker/mongodb
mkdir -p ~/Docker/influxdb
mkdir -p ~/Docker/grafana
```

You can start the `empower-runtime` and all its dependencies with the following commands:

```bash
docker run -d --net host -v ~/Docker/mongodb:/data/db mongo
docker run -d --net host -v ~/Docker/influxdb:/var/lib/influxdb influxdb
docker run -d --net host --user 1000:1000 -v ~/Docker/grafana:/var/lib/grafana grafana/grafana
docker run -d --net host winlab/empower-runtime
```

The commands above will start the `empower-runtime` together with some dependencies. We are also starting `grafana` in that it is a useful tool to visualize the time series stored in `influxdb`.

For the configuration of the controller you can refer to [this](Configuring-up-the-Controller) page.



