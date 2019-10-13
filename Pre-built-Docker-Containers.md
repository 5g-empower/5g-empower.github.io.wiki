We release a set of pre-built Docker containers trought Docker Hub.

The following containers are available:

* [empower-runtime](#runtime) ([DockerHub](https://cloud.docker.com/u/winlab/repository/docker/winlab/empower-runtime))

This guide assumes that you have Docker installed and correctly configured on your machine.

## <a name="runtime"/> empower-runtime

You can start the `empower-runtime` and all its dependencies with the following commands:

```bash
docker run -d -p 27017:27017 --name=mongo -v ~/Docker/mongodb:/data/db mongo

docker run -d -p 8086:8086 --name=influxdb -v ~/Docker/influxdb:/var/lib/influxdb \
influxdb

docker run -d -p 3000:3000 --name=grafana --user 1000:1000 \
-v ~/Docker/grafana:/var/lib/grafana grafana/grafana

sleep 2

docker run -d -p 8888:888 -p 5533:5533 -p 4433:4433 --name=runtime \
winlab/empower-runtime
```

The commands above will start the `empower-runtime` together with some dependencies. We are also starting `grafana` in that it is a useful tool to visualize the time series stored in `influxdb`.