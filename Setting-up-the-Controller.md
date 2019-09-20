# Table of Contents
1. [Hardware Requirements](#requiredhardware)
2. [Software Requirements](#requiredpackages)
3. [Running Controller](#runningcontroller)
4. [Configuration Process](#configuration)

## <a name="requiredhardware"/> Hardware Requirements

One PC running a recent Linux distribution. There are no particular hardware requirements. Any reasonably recent laptop/desktop should be able to run the controller.

The reference operating system for this guide is Ubuntu 18.04.

## <a name="requiredpackages"/> Software Requirements

The controller requires **Python 3.7**.

The following commands will update the package repository and install some dependencies:

```bash
sudo add-apt-repository universe
sudo apt-get update
sudo apt-get install python3-pip git mongodb
```

We recommend to use pip to install the python dependencies:

```bash
sudo pip3 install tornado construct
```

## <a name="runningcontroller"/> Running the Controller

Clone the 5G-EmPOWER Runtime repository:

```
git clone https://github.com/5g-empower/empower-runtime.git
```

This will create a directory named `empower-runtime` which from now on will be referred to as `$TOPDIR`. By default, the controller looks for its configuration files in `/etc/empower/`. The repository you just cloned already contains some basic configuration files, you just need to create a symbolic link to the `conf` directory in `etc`:

```bash
sudo ln -sf $TOPDIR/conf/ /etc/empower
```

Make sure to replace $TOPDIR with the **full path** to the directory where you cloned the 5G-EmPOWER runtime.

Change to the controller directory:

```
cd empower-runtime
```

and start the controller:

```bash
./empower-runtime.py
```

5G-EmPOWER uses MongoDB as the persistence layer. If you followed the instructions above you will have an instance of MongoDB running on your machine.

By default the 5G-EmPOWER controller will try to the URL `mongodb://localhost:27017/empower`. If you want to use a different URL and/or login credintials you can do so by using the `--mongodb_uri` option:

```bash
./empower-runtime.py --mongodb_uri="mongodb+srv://127.0.0.1:27001/empower"
```

If all the python dependencies are satisfied you should the following output:

```bash
2019-08-24 20:44:37,410 - root - INFO - Connecting to MongoDB: mongodb+srv://127.0.0.1:27001/empower
2019-08-24 20:44:37,610 - root - INFO - Importing module: empower.services.confmanager.confmanager
2019-08-24 20:44:37,737 - root - INFO - Importing module: empower.services.apimanager.apimanager
2019-08-24 20:44:37,737 - root - INFO - Importing module: empower.services.accountsmanager.accountsmanager
2019-08-24 20:44:37,742 - root - INFO - Importing module: empower.services.projectsmanager.projectsmanager
2019-08-24 20:44:37,761 - root - INFO - Importing module: empower.services.ranmanager.lvapp.lvappmanager
2019-08-24 20:44:37,836 - root - INFO - Importing module: empower.services.ranmanager.vbsp.vbspmanager
2019-08-24 20:44:37,841 - root - INFO - Registering service: empower.services.confmanager.confmanager
2019-08-24 20:44:37,841 - root - INFO - Registering service: empower.services.apimanager.apimanager
2019-08-24 20:44:37,846 - root - INFO - Registering service: empower.services.accountsmanager.accountsmanager
2019-08-24 20:44:37,846 - root - INFO - Registering service: empower.services.projectsmanager.projectsmanager
2019-08-24 20:44:37,846 - root - INFO - Registering service: empower.services.ranmanager.lvapp.lvappmanager
2019-08-24 20:44:37,848 - root - INFO - Registering service: empower.services.ranmanager.vbsp.vbspmanager
2019-08-24 20:44:37,848 - root - INFO - Starting service: empower.services.confmanager.confmanager
2019-08-24 20:44:37,848 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/?
2019-08-24 20:44:37,849 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/([a-zA-Z0-9-]*)/?
2019-08-24 20:44:37,849 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/workers/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?
2019-08-24 20:44:37,850 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/catalog/?
2019-08-24 20:44:37,850 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/doc/?
2019-08-24 20:44:38,210 - root - INFO - Starting service: empower.services.apimanager.apimanager
2019-08-24 20:44:38,210 - empower.services.apimanager.apimanager - INFO - Registering URL: /
2019-08-24 20:44:38,210 - empower.services.apimanager.apimanager - INFO - Registering URL: /index.html
2019-08-24 20:44:38,211 - empower.services.apimanager.apimanager - INFO - Registering URL: /auth/login
2019-08-24 20:44:38,211 - empower.services.apimanager.apimanager - INFO - Registering URL: /auth/logout
2019-08-24 20:44:38,212 - empower.services.apimanager.apimanager - INFO - APIManager: listening on port 8888
2019-08-24 20:44:38,212 - root - INFO - Starting service: empower.services.accountsmanager.accountsmanager
2019-08-24 20:44:38,212 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/accounts/?
2019-08-24 20:44:38,212 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/accounts/([a-zA-Z0-9:.]*)/?
2019-08-24 20:44:38,246 - root - INFO - Starting service: empower.services.projectsmanager.projectsmanager
2019-08-24 20:44:38,246 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/?
2019-08-24 20:44:38,247 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/?
2019-08-24 20:44:38,247 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?
2019-08-24 20:44:38,248 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/?
2019-08-24 20:44:38,249 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/([0-9]*)/?
2019-08-24 20:44:38,249 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/?
2019-08-24 20:44:38,249 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/([0-9]*)/?
2019-08-24 20:44:38,250 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/?
2019-08-24 20:44:38,250 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/?
2019-08-24 20:44:38,252 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/?
2019-08-24 20:44:38,253 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/([a-zA-Z0-9:]*)/?
2019-08-24 20:44:38,253 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/projects/([a-zA-Z0-9-]*)/catalog/?
2019-08-24 20:44:38,379 - root - INFO - Starting service: empower.services.ranmanager.lvapp.lvappmanager
2019-08-24 20:44:38,379 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/lvaps/?
2019-08-24 20:44:38,380 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/lvaps/([a-zA-Z0-9:]*)/?
2019-08-24 20:44:38,380 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/wtps/?
2019-08-24 20:44:38,381 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/wtps/([a-zA-Z0-9:]*)/?
2019-08-24 20:44:38,418 - empower.services.ranmanager.lvapp.lvappmanager - INFO - LVAPPManager: listening on port 4433
2019-08-24 20:44:38,418 - root - INFO - Starting service: empower.services.ranmanager.vbsp.vbspmanager
2019-08-24 20:44:38,419 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/vbses/?
2019-08-24 20:44:38,419 - empower.services.apimanager.apimanager - INFO - Registering URL: /api/v1/vbses/([a-zA-Z0-9:]*)/?
2019-08-24 20:44:38,453 - empower.services.ranmanager.vbsp.vbspmanager - INFO - VBSPManager: listening on port 5533
...
```

If some packages are missing you should install them using either the Python package manager (pip) or your distribution package manager. Make sure to install the Python3 version of the missing package.

The controller web interface can be reached at: http://127.0.0.1:8888/

![5G-EmPOWER Web GUI](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerMainPage.png)

## <a name="configuration"/> Configuration Process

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

Notice how from this form you can also specify a PLMN id. This is necessary if you plan to use LTE features of the platform. Otherwise, this field can be left empty. If specified the PLMN id must be the same of the one specified in the EPC configuration.

### Access control

The open-source version of 5G-EmPOWER does not support WPA authentication, so you must specify the list of MAC address that can connect to any of slices defined in the controller (by default nobody can associate). To do so click on the "ACL" tab of the project and specify the clients MAC addresses that are allowed to use the network.

![Access control](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/ControllerAddACL.png)

At this point, any of the clients that are allowed to use the network should see the new SSID and should be able to associate to it and to reach the public Internet (if the wireless APs have a backhaul that is connected to the Internet).

Notice how the ACL for a specific project can also be modified later by the Project owner.