# Table of Contents  
1. [Introduction](#introduction)  
2. [Starting workers using the CLI](#start)
3. [Stopping workers using the CLI](#stop)
3. [List of workers](#workers)

# <a name="introduction"/> Introduction

A worker is a 5G-EmPOWER service that is not bound to a specific project.

## <a name="start"/> Starting worker

You can load worker with the following command:

```shell
$ ./empower-ctl.py load-worker empower.workers.wifichannelstats.wifichannelstats
```

This assumes that the 5G-EmPOWER controller is running. Notice how workers can be loaded only by the `root` user.

If everything went fine you should see the following output:

```shell
worker id b79f90d7-ef03-4811-bb54-a5552f9e2c05 status RUNNING
  name: empower.workers.wifichannelstats.wifichannelstats
  params:
    every: 2000
    service_id: b79f90d7-ef03-4811-bb54-a5552f9e2c05
    project_id: 3a4fc897-c548-4e07-ad6d-ffc23bbe27c7
```

You can list the workers that can be loaded:

```shell
$ ./empower-ctl.py -n \
  list-workers-catalog 52313ecb-9d00-4b7d-b873-b55d3d9ada26
```

The output should be something like this:

```shell
name empower.workers.wifichannelqualitymap.wifichannelqualitymap
  desc: WiFi Channel Quality Map Worker.
  params:
    every: The control loop period (in ms). Default: 5000. Type: int. Mandatory: False.
name empower.workers.wifichannelstats.wifichannelstats
  desc: WiFi Channel Statistics Worker.
  params:
    every: The control loop period (in ms). Default: 5000. Type: int. Mandatory: False.
```

Likewise, you can list the workers that are currently running with:

```shell
$ ./empower-ctl.py -n list-workers
```

The output should be something like this:

```shell
worker id b79f90d7-ef03-4811-bb54-a5552f9e2c05 status RUNNING
  name: empower.workers.wifichannelstats.wifichannelstats
  params:
    every: 2000
    service_id: b79f90d7-ef03-4811-bb54-a5552f9e2c05
    project_id: 3a4fc897-c548-4e07-ad6d-ffc23bbe27c7
```

## <a name="stop"/> Stopping workers

You can unload worker with the following command:

```shell
$ ./empower-ctl.py unload-worker b79f90d7-ef03-4811-bb54-a5552f9e2c05
```

If everything went fine you should see the following output:

```shell
worker id b79f90d7-ef03-4811-bb54-a5552f9e2c05 status STOPPED
```

# <a name="workers"/> List of workers

The following table lists the 5G-EmPOWER Wi-Fi workers.

Primitive|Description
------------ | ------------
[***wifichannelqualitymap***](#ChannelQualityMap) | Build an RSSI Map of the environment.
[***wifichannelstats***](#ChannelStats) | Tracks the time spend by WiFI interface in TX, RX, ED, and Idle mode.

## <a name="ChannelQualityMap"/> Channel Quality Map

The `wifichannelqualitymap` worker builds an RSSI map of the environment. The map distinguishes between stations and access points. For each device, several RSSI measurements are reported.

**Parameters**

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
every | The control loop period (in ms). | False | 2000 | Int

## <a name="ChannelStats"/> Channel Stats

The `wifichannelstats` tracks the time spent by each WTP in transmission, reception, energy detection, and idle mode.

**Parameters**

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
every | The control loop period (in ms). | False | 2000 | Int
