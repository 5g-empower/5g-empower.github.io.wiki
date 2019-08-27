# Table of Contents  
1. [Writing a Hello, World! App](#apps)  
2. [Starting the app using the CLI](#start)
3. [Stopping the app using the CLI](#stop)

<a name="apps"/>

## Writing a Hello, World! App

Apps are Python modules running on top of the 5G-EmPOWER controller. `Apps` can be loaded using the controller REST interface, the Web GUI, or using the CLI.

A 5G-EmPOWER App typically consists of a single Python class and of a ```launch``` method. The listing below shows a simple EmPOWER App which periodically prints the "Hello! World." message.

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

The _launch_ method must return an instance of _EApp_ and must at least specify the ```service_id``` and the ```project_id``` parameters. These two parameters must be passed by name. A ```every``` parameter can also be used in order to specify how often (in ms) the ```loop``` method must be called. 

Create a folder named _helloworld2_ under the _empower-runtime/apps_ directory. Inside create two files: ```__init__.py``` and ```helloworld2.py```. Leave the first file empty and copy the previous script inside the second file.

<a name="start"/>

## Starting the app

You can load an application with the following command:

```shell
$ ./empower-ctl.py load-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  empower.apps.helloworld2.helloworld2
```

This assumes that the 5G-EmPOWER controller is running and that a project with id ```52313ecb-9d00-4b7d-b873-b55d3d9ada26``` has already been created. 

By default, the _empower-ctl_ CLI will try to run the command as root, prompting the user for the password. If you want to execute the command as a normal user you can specify the username using the parameter _-n_:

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

<a name="stop"/>

## Stopping the app

You can unload an application with the following command:

```shell
$ ./empower-ctl.py unload-app 52313ecb-9d00-4b7d-b873-b55d3d9ada26 \
  1ecf2979-b286-4f9d-a792-288ea183fce6
```

If everything went fine you should see the following output:

```shell
app id 1ecf2979-b286-4f9d-a792-288ea183fce6 status STOPPED
```