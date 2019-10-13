# Table of Contents
1. [Hardware Requirements](#requiredhardware)
2. [Software Requirements](#requiredpackages)
3. [Running the Controller](#runningcontroller)
4. [Configuring the Controller](#configuration)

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

The controller depends on MongoDB to store its configuration and on InfluxDB to store time series. This guide assumes that you have Docker installed and configured in your system.

Before starting the two containers it is strongly recommended to create some directories that can be mounted as volumes in the containers:

```bash
mkdir -p ~/Docker/mongodb_data
mkdir -p ~/Docker/influxdb_data
```

You can install and run both MongoDB and InfluxDB by running:

```bash
docker run -d -p 27017:27017 -v ~/Docker/mongodb_data:/data/db mongo
docker run -d -p 8086:8086 -v ~/Docker/influxdb_data:/var/lib/influxdb influxdb
```

This will download and run MongoDB and InfluxDB as daemons. The commands above will also expose the default ports of the two services to the host and will mount the specified directories as volumes inside the containers. This last operation is needed to ensure persistency.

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

## <a name="configuration"/> Configuring the Controller

The controller web interface can be reached at: http://127.0.0.1:8888/

![5G-EmPOWER Web GUI](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerMainPage.png)

The first time the controller is initialized, three accounts are automatically created:

| Username | Password | Type          |
|----------|----------|---------------|
| root     | root     | Administrator |
| foo      | foo      | User          |
| bar      | bar      | User          |

The first account has administrator privileges, while the other two are user accounts.

### Adding the WTPs/VBSes

Log in as root and click on the Device menu entry and then on WTPs or VBSes.

![Adding a WTP Main Menu](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerWTPsMainPage.png)

Click on the (+) icon and specify the MAC address of the device that is authorized to connect to this controller. Notice how you can also add a human-readable description of the device, e.g. "First Floor, Meeting Room"

![Adding a WTP](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerAddNewWTP.png)

After all devices have been added and if the controller is reachable by the devices on the IP address specified in their configuration files then you should see an output like this in the controller terminal:

```bash
2019-08-24 20:54:11,829 - empower.services.ranmanager.lvapp.lvappmanager - INFO - Incoming connection from ('192.168.1.9', 40898)
2019-08-24 20:54:11,833 - empower.core.wtp - INFO - Device 00:0D:B9:30:3E:18 mode disconnected->connected
2019-08-24 20:54:11,837 - empower.core.wtp - INFO - Device 00:0D:B9:30:3E:18 mode connected->online
```

The same procedure applies also for adding VBSes.

The device identifiers are the following

- WTPs: the MAC address of the OpenVSwitch bridge (br-ovs).
- VBSes: the eNodeB id represented as a MAC address, for example, if the eNodeB id is 0xe21 then its MAC address representation will be 00:00:00:00:0E:21.

### Creating a new project

The 5G-EmPOWER Controller can run multiple virtual networks on top of the same physical infrastructure. Each virtual network is called `Project` in 5G-EmPOWER terminology.

Projects can be created and deleted only by administrators.

Log in as root and click on the Admin menu entry and then on Projects.

![List of virtual projects](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerTenantsMainPage.png)

Click on the (+) icon and specify a human-readable description of this project and select the owner of this project from the drop-down list. In the Wi-Fi properties section specify the SSID and the BSSID type set to "Unique". Then click on the button "Save".

![Create a new Project](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerAddNewTenant.png)

Notice how from this form you can also specify a PLMN id. This is necessary if you plan to use LTE features of the platform. Otherwise, this field can be left empty. If specified the PLMN id must be the same as the one specified in the EPC configuration.

### Access control (only for Wi-Fi networks)

The open-source version of 5G-EmPOWER does not support WPA authentication, so you must specify the list of MAC addresses that can connect to each of the projects (by default nobody can associate). To do so click on the "ACL" tab of the project and specify the clients MAC addresses that are allowed to use the network.

![Access control](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerAddACL.png)

At this point, any of the clients that are allowed to use the network should see the new SSID and should be able to associate to it and to reach the public Internet (if the wireless APs have a backhaul that is connected to the Internet).

Notice how the ACL for a specific project can also be modified later by the Project owner.