# Table of Contents
1. [Hardware Requirements](#requiredhardware)
2. [Software Requirements](#requiredpackages)
3. [Software Dependencies](#dependencies)
4. [Running the Controller](#runningcontroller)

## <a name="requiredhardware"/> Hardware Requirements

One PC running a recent Linux distribution. There are no particular hardware requirements. Any reasonably recent laptop/desktop should be able to run the controller.

The reference operating system for this guide is Ubuntu Server 19.10.

## <a name="requiredpackages"/> Software Requirements

The controller requires **Python 3.7**.

The following commands will update the package repository and install some dependencies:

```bash
sudo apt-get install python3-pip
```

We recommend to use pip to install the python dependencies:

```bash
sudo pip3 install tornado construct pymodm influxdb
```
## <a name="dependencies"/> Software Dependencies

The controller depends on MongoDB to store its configuration and on InfluxDB to store network monitoring information. Moreover, if you want to visualize the various network monitoring information stored in InfluxDB you may want also to install Grafana.

You can install those dependencies any way you like and the controller will try by default to reach them on localhost on their default ports. However, the easiest way to install and run them is by using [Docker](https://www.docker.com/). This guide assumes that you have Docker installed and configured in your system.

Before starting the containers you must create the directories to be mounted as volumes:

```bash
mkdir -p ~/Docker/mongodb
mkdir -p ~/Docker/influxdb
mkdir -p ~/Docker/grafana
```

You can install and ru MongoDB, InfluxDB, and Grafana with the following commands:

```bash
docker run -d --restart always -p 27017:27017 --name=mongo -v ~/Docker/mongodb:/data/db mongo
docker run -d --restart always -p 8086:8086 --name=influxdb -v ~/Docker/influxdb:/var/lib/influxdb influxdb
docker run -d --restart always -p 3000:3000 --name=grafana --user 1000:1000 -v ~/Docker/grafana:/var/lib/grafana grafana/grafana
```

This will download and run MongoDB, InfluxDB, and Grafana as daemons. The commands above will also expose the default ports of the two services to the host and will mount the specified directories as volumes inside the containers. This last operation is needed to ensure persistency.

## <a name="runningcontroller"/> Running the Controller

Clone the `empower-runtime` repository:

```
git clone https://github.com/5g-empower/empower-runtime.git
```

This will create a directory named `empower-runtime` which from now on will be referred to as `$TOPDIR`. By default, the controller looks for its configuration files in `/etc/empower/`. The repository you just cloned already contains some basic configuration files, you just need to create a symbolic link to the `conf` directory in `etc`:

```bash
sudo ln -sf $TOPDIR/conf/ /etc/empower
```

Make sure to replace $TOPDIR with the **full path** to the directory where you cloned the `empower-runtime` repository.

Change to the controller directory:

```
cd empower-runtime
```

and start the controller:

```bash
./empower-runtime.py
```

5G-EmPOWER uses MongoDB as the persistence layer. If you followed the instructions above you will have an instance of MongoDB running on your machine.

By default the 5G-EmPOWER controller will try to connect to the URL `mongodb://localhost:27017/empower`. If you want to use a different URL and/or login credentials you can do so by using the `--mongodb_uri` option:

```bash
./empower-runtime.py managers.persistencymanager.persistencymanager \
    --uri="mongodb://localhost:27017/empower"
```

5G-EmPOWER uses InfluxDB to store time series. If you followed the instructions above you will have an instance of InfluxDB running on your machine.

By default, the 5G-EmPOWER controller will try to reach InfluxDB on `localhost` port `8086` using as `root/password` as username and password respectively. The default name for the database to be created will be `empower`. If you want to use different parameters you can do so using one or more of the following options:

```bash
./empower-runtime.py managers.timeseriesmanager.timeseriesmanager \
    --host="localhost" --port=8086 --username="root" --password="password" \
    --database="empower"
```

If all the python dependencies are satisfied you should the following output:

```bash
2019-10-12 17:25:50,192 - root - INFO - Importing module: empower.managers.persistencymanager.persistencymanager
2019-10-12 17:25:50,413 - root - INFO - Importing module: empower.managers.envmanager.envmanager
2019-10-12 17:25:50,595 - root - INFO - Importing module: empower.managers.apimanager.apimanager
2019-10-12 17:25:50,595 - root - INFO - Importing module: empower.managers.accountsmanager.accountsmanager
2019-10-12 17:25:50,596 - root - INFO - Importing module: empower.managers.projectsmanager.projectsmanager
2019-10-12 17:25:50,606 - root - INFO - Importing module: empower.managers.ranmanager.lvapp.lvappmanager
2019-10-12 17:25:50,616 - root - INFO - Importing module: empower.managers.ranmanager.vbsp.vbspmanager
2019-10-12 17:25:50,620 - root - INFO - Importing module: empower.managers.timeseriesmanager.timeseriesmanager
2019-10-12 17:25:50,860 - root - INFO - Registering service: empower.managers.persistencymanager.persistencymanager
2019-10-12 17:25:50,860 - root - INFO - Registering service: empower.managers.envmanager.envmanager
2019-10-12 17:25:50,860 - root - INFO - Registering service: empower.managers.apimanager.apimanager
2019-10-12 17:25:50,865 - root - INFO - Registering service: empower.managers.accountsmanager.accountsmanager
2019-10-12 17:25:50,866 - root - INFO - Registering service: empower.managers.projectsmanager.projectsmanager
2019-10-12 17:25:50,866 - root - INFO - Registering service: empower.managers.ranmanager.lvapp.lvappmanager
2019-10-12 17:25:50,866 - root - INFO - Registering service: empower.managers.ranmanager.vbsp.vbspmanager
2019-10-12 17:25:50,866 - root - INFO - Registering service: empower.managers.timeseriesmanager.timeseriesmanager
2019-10-12 17:25:50,867 - root - INFO - Starting service: empower.managers.persistencymanager.persistencymanager
2019-10-12 17:25:50,869 - empower.managers.persistencymanager.persistencymanager - INFO - Connected to MongoDB: mongodb://localhost:27017/empower
2019-10-12 17:25:50,869 - root - INFO - Starting service: empower.managers.envmanager.envmanager
2019-10-12 17:25:50,870 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/?
2019-10-12 17:25:50,870 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/([a-zA-Z0-9-]*)/?
2019-10-12 17:25:50,871 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?
2019-10-12 17:25:50,872 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/catalog/?
2019-10-12 17:25:50,872 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/env/?
2019-10-12 17:25:50,894 - root - INFO - Starting service: empower.managers.apimanager.apimanager
2019-10-12 17:25:50,894 - empower.managers.apimanager.apimanager - INFO - Registering URL: /
2019-10-12 17:25:50,894 - empower.managers.apimanager.apimanager - INFO - Registering URL: /index.html
2019-10-12 17:25:50,895 - empower.managers.apimanager.apimanager - INFO - Registering URL: /auth/login
2019-10-12 17:25:50,895 - empower.managers.apimanager.apimanager - INFO - Registering URL: /auth/logout
2019-10-12 17:25:50,895 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/doc/?
2019-10-12 17:25:50,897 - empower.managers.apimanager.apimanager - INFO - Listening on port 8888
2019-10-12 17:25:50,897 - root - INFO - Starting service: empower.managers.accountsmanager.accountsmanager
2019-10-12 17:25:50,897 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/accounts/?
2019-10-12 17:25:50,897 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/accounts/([a-zA-Z0-9:.]*)/?
2019-10-12 17:25:50,900 - root - INFO - Starting service: empower.managers.projectsmanager.projectsmanager
2019-10-12 17:25:50,900 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/catalog/?
2019-10-12 17:25:50,901 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/?
2019-10-12 17:25:50,901 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/?
2019-10-12 17:25:50,902 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?
2019-10-12 17:25:50,903 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/?
2019-10-12 17:25:50,903 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/?
2019-10-12 17:25:50,903 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_acl/?
2019-10-12 17:25:50,904 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_acl/([a-zA-Z0-9:]*)/?
2019-10-12 17:25:50,905 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/?
2019-10-12 17:25:50,905 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/([0-9]*)/?
2019-10-12 17:25:50,906 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/?
2019-10-12 17:25:50,906 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/([0-9]*)/?
2019-10-12 17:25:50,906 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/?
2019-10-12 17:25:50,907 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/([a-zA-Z0-9:]*)/?
2019-10-12 17:25:50,915 - root - INFO - Starting service: empower.managers.ranmanager.lvapp.lvappmanager
2019-10-12 17:25:50,915 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/lvaps/?
2019-10-12 17:25:50,915 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/lvaps/([a-zA-Z0-9:]*)/?
2019-10-12 17:25:50,916 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/wtps/?
2019-10-12 17:25:50,916 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/wtps/([a-zA-Z0-9:]*)/?
2019-10-12 17:25:50,922 - empower.managers.ranmanager.lvapp.lvappmanager - INFO - Listening on port 4433
2019-10-12 17:25:50,922 - root - INFO - Starting service: empower.managers.ranmanager.vbsp.vbspmanager
2019-10-12 17:25:50,922 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/vbses/?
2019-10-12 17:25:50,923 - empower.managers.apimanager.apimanager - INFO - Registering URL: /api/v1/vbses/([a-zA-Z0-9:]*)/?
2019-10-12 17:25:50,926 - empower.managers.ranmanager.vbsp.vbspmanager - INFO - Listening on port 5533
2019-10-12 17:25:50,926 - root - INFO - Starting service: empower.managers.timeseriesmanager.timeseriesmanager
2019-10-12 17:25:50,940 - empower.managers.timeseriesmanager.timeseriesmanager - INFO - Connected to InfluxDB database empower
...
```

If some packages are missing you should install them using either the Python package manager (pip) or your distribution package manager. 
