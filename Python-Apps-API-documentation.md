# Table of Contents  
1. [Writing a Hello, World! App](#apps)  
2. [Starting the app](#start)
3. [Stopping the app](#stop)

<a name="apps"/>

## Writing a Hello, World! App

Apps are Python modules running on top of the 5G-EmPOWER controller. Apps can be loaded using the controller REST interface, the Web GUI, or using the CLI.

A 5G-EmPOWER App typically consists of a single Python class and of a _launch_ method. The listing below shows a simple EmPOWER App which periodically prints the "Hello! World." message.

```python
from empower.core.app import EApp

class HelloWorld(EApp):
    def loop(self):
        print("Hello! World.")

def launch(service_id, project_id, every=2000):
    return HelloWorld(service_id=service_id,
                      project_id=project_id,
                      every=every)
```

The _launch_ method must return an instance of _EApp_ and must at least specify the _service_id_ and the _project_id_ parameters. These two parameters must be passed by name. An _every_ parameter can also be used in order to specify how often (in ms) the _loop_ method must be called. 

Create a folder named _helloworld2_ under the _empower-runtime/apps_ directory. Inside create two files: ```__init__.py``` and ```helloworld2.py```. Leave the first file empty and copy the previous script inside the second file.

<a name="start"/>

## Starting the app

You can now start the 5G-EmPOWER controller:

```shell
$ ./empower-runtime.py
```

On a separate shell go to the same directory where your downloaded the 5G-EmPOWER controller and run:

```shell
$ ./empower-ctl.py -n list-projects
```

This should produce an output like this (scroll left to see the entire output):

```shell
id 52313ecb-9d00-4b7d-b873-b55d3d9ada26 desc "5G-EmPOWER Wi-Fi Network" Wi-Fi {EmPOWER, unique, (0, 80)}
````

Please notice that we assume that you already created a project following the instructions your can find [here](Setting-up-the-Controller). 

You can list the applications that can be loaded with the following command:

```shell
$ ./empower-ctl.py -n list-apps-catalog 52313ecb-9d00-4b7d-b873-b55d3d9ada26
```

The output should be something like this:

```shell
name empower.apps.events.events
  desc: App to test events.
  params:
name empower.apps.helloworld.helloworld
  desc: Hello, World!.
  params:
    every: The control loop period (in ms). Default: 5000. Type: int. Mandatory: False.
name empower.apps.lvapbincounter.lvapbincounter
  desc: LVAP Bin Counter App.
  params:
    every: The control loop period (in ms). Default: 5000. Type: int. Mandatory: False.
    sta: The LVAP to monitor (EtherAddress). Type: EtherAddress. Mandatory: True.
name empower.apps.wifimobilitymanager.wifimobilitymanager
  desc: A simple Wi-Fi mobility manager.
  params:
    every: The control loop period (in ms). Default: 5000. Type: int. Mandatory: False.
```

You can load the Hello World application with the following command:

```shell
$ ./empower-ctl.py load-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld.helloworld
```

If everything went fine you should see the following output:

```shell
Application 52313ecb-9d00-4b7d-b873-b55d3d9ada26 is running, location: /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/1ecf2979-b286-4f9d-a792-288ea183fce6
```

While in the controller shell you should start seeing something like this:

```shell
...
Hello! World.
Hello! World.
Hello! World.
...
```

<a name="stop"/>

## Stopping the app

You can unload an application with the following command:

```shell
$ ./empower-ctl.py unload-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  1ecf2979-b286-4f9d-a792-288ea183fce6
```