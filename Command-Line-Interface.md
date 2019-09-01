# Table of Contents
1. [Basics](#basics)
2. [Commands](#commands)
3. [List Devices](#devices)
4. [List Projects](#projects)

## <a name="basics"/> Basics

The 5G-EmPOWER controller comes with a Command Line Interface (CLI). The tool named `empower-ctl.py` can be found in the same directory where you cloned the controller.

Running the command without parameters will print the help:

```bash
$ ./empower-ctl.py
usage: ./empower-ctl.py [options] command [command_args]

optional arguments:
  -h, --help            show this help message and exit
  -r HOST, --host HOST  REST server address; default='127.0.0.1'
  -p PORT, --port PORT  REST server port; default=8888
  -u USER, --user USER  EmPOWER admin user; default='root'
  -n, --no-passwd       Run without password; default false
  -f PASSWDFILE, --passwd-file PASSWDFILE
                        Password file; default=none
  -t TRANSPORT, --transport TRANSPORT
                        The transport (http/https); default='http'

Available commands are:
   delete-lte-slice              Delete a LTE slice
   delete-wifi-slice             Delete a Wi-Fi slice
   list-apps                     List active apps.
   list-apps-catalog             List available apps.
   list-lte-slices               List LTE slices.
   list-projects                 List projects.
   list-vbses                    List VBSes.
   list-wifi-slices              List Wi-Fi slices.
   list-workers                  List active workers.
   list-workers-catalog          List available workers.
   list-wtps                     List WTPs.
   load-app                      Load an application
   load-worker                   Load a worker
   set-app-params                Set application parameter
   set-worker-params             Set worker parameter
   unload-all-apps               Unload all applications
   unload-all-workers            Unload all workers
   unload-app                    Unload an application
   unload-worker                 Unload a worker
   upsert-lte-slice              Create/Update a LTE slice
   upsert-wifi-slice             Create/Update a Wi-Fi slice

See './empower-ctl.py help <command>' for more info.
```

The CLI used the controller REST interface to execute the commands. By the default, the CLI tries to connect to `localhost:8888`. You can change this using the `--host` and `--port` options:

```bash
$ ./empower-ctl.py  --host=127.0.0.1 --port=8888
```

By default, the CLI tries to execute the commands as `root` prompting the user for the password. You can specify another user using the `--user`. You can also prevent the CLI to prompt for the password using the `--no-passwd` options. This last option can be used if you know that the command will not require write rights.
 
## <a name="commands"/> Commands

Each of the various commands supported by the CLI has its help. For example, the `list-wtps` does not have any additional parameter:

```bash
$ ./empower-ctl.py help list-wtps
usage: empower-ctl.py list-wtps

List WTPs.

optional arguments:
  -h, --help  show this help message and exit
``` 

Conversely, the `list-apps` command requires the user to specify the project id:

```bash
$ ./empower-ctl.py help list-apps
usage: empower-ctl.py list-apps <project_id>

List active apps.

optional arguments:
  -h, --help  show this help message and exit
``` 

## <a name="devices"/> List Devices

You can list the currently registered devices with `list-wtps` command:

```bash
$ ./empower-ctl.py -n list-wtps
addr 00:0D:B9:2F:56:64 desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:56:58 desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:56:5C desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:56:B4 desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:55:CC desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:63:78 desc "PC Engines ALIX 2D"
addr 00:0D:B9:30:3E:04 desc "PC Engines ALIX 2D"
addr 00:0D:B9:30:3E:18 desc "PC Engines ALIX 2D" seq 106658 ip 1 ifaces {(36, HT20), (6, HT20)}
addr 00:0D:B9:2F:56:BC desc "PC Engines ALIX 2D"
addr 00:0D:B9:2F:56:48 desc "PC Engines ALIX 2D"
addr 60:E3:27:B8:35:A5 desc "Netgear WNDR 4300"
addr C0:A0:BB:ED:84:81 desc "D-Link DIR505"
addr C0:A0:BB:ED:86:77 desc "D-Link DIR505"
```

## <a name="projects"/> List Projects

You can list the currently defined projects with `list-projects` command:

```bash
$ ./empower-ctl.py -n list-projects
project_id 52313ecb-9d00-4b7d-b873-b55d3d9ada26
  desc: 5G-EmPOWER Wi-Fi Network
  wi-fi properties
    ssid: EmPOWER
    bssid Type: unique
project_id 52313ecb-9d00-4b7d-b873-b55d3d9ada36
  desc: 5G-EmPOWER Wi-Fi Network (Shared)
  wi-fi properties
    ssid: SharedEmPOWER
    bssid Type: shared
```
