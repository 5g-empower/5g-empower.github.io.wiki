# Table of Contents

1. [Introduction](#introduction)
2. [Writing a Hello, World! App](#apps)
3. [Starting the app](#start)
4. [Adding parameters to the app](#params)

## <a name="introduction"/> Introduction

All sub-components of the 5G-EmPOWER controller are written as services. A 5G-EmPOWER service typically consists of a single Python class and a `launch` method. Within the 5G-EmPOWER terminology, two types of services can exist: apps and workers.

Apps are services bound to a certain project. Conversely, workers are services that are not bound to any project. You can think of workers as system daemons performing a certain task in the background and apps as general-purpose applications executed by a certain user of a system.

All services are non–blocking and, as such, once launched immediately return control to the calling process. 

Services support callbacks allowing programmers to be notified when certain events occur.

Most services are executed periodically with the period set by the `every` parameter (in ms). Specifying `every = −1` will result in the service being scheduled only once.

## <a name="apps"/> Writing a Hello, World! App

The listing below shows a simple EmPOWER App which periodically prints the "Hello! World." message.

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

```bash
$ ./empower-ctl.py load-app \
  --project_id=52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  --name=empower.apps.helloworld2.helloworld2
```

This assumes that the 5G-EmPOWER controller is running and that a project with id `52313ecb-9d00-4b7d-b873-b55d3d9ada26` has already been created.

By default, the `empower-ctl.py` CLI will try to run the command as root, prompting the user for the password. If you want to execute the command as a normal user you can specify the username using the parameter `-n`:

```bash
$ ./empower-ctl.py -n foo load-app \
  --project_id=52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  --name=empower.apps.helloworld2.helloworld2
```

In both cases, the output should be something like this:

```bash
app id 5ee18d75-ae18-41dd-b8a2-1fc9cc5fdc6d status RUNNING
  name: empower.apps.helloworld.helloworld
  params:
    every: 2000
    message: None
    project_id: 52313ecb-9d00-4b7d-b873-b55d3d9ada26
    service_id: 1ecf2979-b286-4f9d-a792-288ea183fce6
```

In the controller shell you should start seeing the following output:

```bash
...
Hello! World.
Hello! World.
Hello! World.
...
```

## <a name="params"/> Adding parameters to the app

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

```bash
$ ./empower-ctl.py -n foo load-app \
  --project_id=52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  --name=empower.apps.helloworld2.helloworld2 \
  --message=Bob
```

This should produce an output like this:

```bash
...
Hello! Bob.
Hello! Bob.
Hello! Bob.
...
```

Apps parameters can also be modified at run time with

```bash
$ ./empower-ctl.py -n foo set-app-param \
  --project_id=52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  --app_id=5ee18d75-ae18-41dd-b8a2-1fc9cc5fdc6d \
  --message=Bob
```

This should produce an output like this:

```shell
...
Hello! Alice.
Hello! Alice.
Hello! Alice.
...
```