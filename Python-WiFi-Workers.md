# Table of Contents

1. [Introduction](#introduction)
2. [List of workers](#workers)
3. [Using the workers](#dev)

# <a name="introduction"/> Introduction

This section describes a set of Wi-Fi specific workers bundled with the controller. We remind the reader that a worker is a 5G-EmPOWER service that is not bound to a specific project.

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

The `wifichannelstats` worker tracks the time spent by each WTP in transmission, reception, energy detection, and idle mode.

**Parameters**

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
every | The control loop period (in ms). | False | 2000 | Int
