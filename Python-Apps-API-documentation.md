# Table of Contents  
1. [Writing a Hello, World! App](#apps)  
2. [Starting the app using the CLI](#start)
3. [Stopping the app using the CLI](#stop)
4. [Adding parameter to the app](#params)
5. [Using the app REST interface](#rest)

## <a name="apps"/> Writing a Hello, World! App

Apps are Python modules running on top of the 5G-EmPOWER controller. Apps can be loaded using the controller REST interface, the Web GUI, or using the CLI.

A 5G-EmPOWER App typically consists of a single Python class and a `launch` method. The listing below shows a simple EmPOWER App which periodically prints the "Hello! World." message.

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

The _launch_ method must return an instance of `EApp` and must at least specify the `service_id` and the `project_id` parameters. These two parameters must be passed by name. An `every` parameter can also be used to specify how often (in ms) the `loop` method must be called. 

Create a folder named _helloworld2_ under the _empower-runtime/apps_ directory. Inside create two files: `__init__.py` and `helloworld2.py`. Leave the first file empty and copy the previous script inside the second file.

## <a name="start"/> Starting the app

You can load an app with the following command:

```shell
$ ./empower-ctl.py load-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld2.helloworld2
```

This assumes that the 5G-EmPOWER controller is running and that a project with id `52313ecb-9d00-4b7d-b873-b55d3d9ada26` has already been created. 

By default, the `empower-ctl.py` CLI will try to run the command as root, prompting the user for the password. If you want to execute the command as a normal user you can specify the username using the parameter `-n`:

```shell
$ ./empower-ctl.py -n foo load-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld2.helloworld2
```

If everything went fine you should see the following output:

```shell
app id 1ecf2979-b286-4f9d-a792-288ea183fce6 status RUNNING 
  name: empower.apps.helloworld.helloworld
  params:
    every: 2000
    message: None
    project_id: 52313ecb-9d00-4b7d-b873-b55d3d9ada26
    service_id: 1ecf2979-b286-4f9d-a792-288ea183fce6
```

In the controller shell you should start seeing the following output:

```shell
...
Hello! World.
Hello! World.
Hello! World.
...
```

You can list the apps that can be loaded in each project with:

```shell
$ ./empower-ctl.py -n \
  list-apps-catalog 52313ecb-9d00-4b7d-b873-b55d3d9ada26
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

Likewise, you can list the apps that are currently running with:

```shell
$ ./empower-ctl.py -n \
  list-apps-catalog 52313ecb-9d00-4b7d-b873-b55d3d9ada26
```

The output should be something like this:

```shell
app id edf7639e-60c3-4f39-9e00-242147105600 status RUNNING
  name: empower.apps.helloworld.helloworld
  params:
    every: 2000
    message: World!
    project_id: 52313ecb-9d00-4b7d-b873-b55d3d9ada26
    service_id: edf7639e-60c3-4f39-9e00-242147105600
```

## <a name="stop"/> Stopping the app

You can unload an app with the following command:

```shell
$ ./empower-ctl.py unload-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  1ecf2979-b286-4f9d-a792-288ea183fce6
```

If everything went fine you should see the following output:

```shell
app id 1ecf2979-b286-4f9d-a792-288ea183fce6 status STOPPED
```

## <a name="params"/> App parameters

Apps can have additional configuration parameters. For example, let's assume that we want to personalize the hello message. In order to do so we need to modify the app in the following way:

```python
from empower.core.app import EApp

class HelloWorld(EApp):

    @property
    def message(self):
        return self.params["message"]

    @message.setter
    def message(self, value):
        self.params["message"] = value

    def loop(self):
        print("Hello! %s." % self.message)

def launch(service_id, project_id, every=2000):
    return HelloWorld(service_id=service_id,
                      project_id=project_id,
                      message="World",
                      every=every)
```

Notice how we added a parameter called `message` to the app. The default value of this parameter is "World". However, we can change the message at run time by launching the app in the following way:

```shell
$ ./empower-ctl.py -n foo load-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld2.helloworld2 --message=Bob
```

This should produce an output like this:

```shell
...
Hello! Bob.
Hello! Bob.
Hello! Bob.
...
```

Apps parameters can also be modified at run time with

```shell
$ ./empower-ctl.py -n foo set-app-param 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld2.helloworld2 --message=Alice
```
This should produce an output like this:

```shell
...
Hello! Alice.
Hello! Alice.
Hello! Alice.
...
```

## <a name="rest"/> Using the App REST interface

Each app registers a REST URL. For example, if you open the following URL using a browser:

```shell
http://localhost:8888/api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps
```

you will get an output like this

```json
[
    {
        "name": "empower.apps.helloworld.helloworld",
        "params": {
            "every": 2000,
            "message": "World!",
            "project_id": "52313ecb-9d00-4b7d-b873-b55d3d9ada26",
            "service_id": "edf7639e-60c3-4f39-9e00-242147105600"
        }
    }
]
```