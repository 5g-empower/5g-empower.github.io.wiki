# Introduction

This document describes the 5G-EmPOWER IBN interface placed on top of the 
Ryu OpenFlow controller, that enables 5G-EmPOWER controller to operate on OpenFlow SDN networks. The communication between the Empower Controller and Ryu is based on websockets.

# Architecture

In the 5G-EmPOWER ecosystem, the IBN interface is consumed by the 5G-EmPOWER Controller. The IBN provides networking functionalities with a high degree of abstraction, hiding the complexity of the underlying networks. This goal is achieved by introducing these three concepts:

* Endpoint
* Virtual Port
* Virtual Link

An Endpoint is a host / termination point in the network. An Endpoint that has one or more  Virtual Ports, where each Virtual Port represents one physical port.

A Virtual Port contains some information about the corresponding physical port, in particular, the most relevant ones are:
* The OpenFlow datapath id to which the port is attached
* The port number on that datapath id

The Endpoints with their Virtual Ports can be used for declaring Virtual Links, where each of them is composed by:
* Source Endpoint
* Source Virtual Port (from the same source Endpoint)
* Destination Endpoint
* Destination Virtual Port (from the same destination Endpoint)

Additionally, the following parameters can be specified:
* OpenFlow match, for selecting the traffic that has to be forwarded through the Virtual Link
* Actions, in case the Virtual Link has to perform some actions on the traffic packets
* Priority, for specifying different priorities among Virtual Links

No additional data is required, since the Virtual Ports already have all
the necessary information for creating a Physical Link.

The image below shows two Virtual Links deployed on an OpenFlow network, and
their respective Physical Links.

![IBN ARCHITECTURE](https://github.com/5g-empower/5g-empower.github.io/blob/master/img/IBN.png)

In order to facilitate the Endpoints and Virtual Links declaration, the IBN sends to the 5G-EmPOWER Controller
the network topology, that is composed by:
* Datapaths (switches)
* Links
* Hosts

# Run Ryu with the 5G-EmPOWER IBN

The IBN has been developed as a Ryu app that can be launched from the command line:

``` shell 
empower-ryu/bin/ryu-manager --observe-links ryu/app/intent.py --config-file <config file>
```

The app configuration file contains the ip address and the port of the 5G-EmPOWER Controller.

```
[DEFAULT]
empower_ip = <ip address>
empower_port = <port>
```

In case no configuration is provided, the app is run with the default values (127.0.0.1 - 4444)
