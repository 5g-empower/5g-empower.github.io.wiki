# Table of Contents
1. [Introduction](#introduction)
2. [Hypervisor](#hypervisor)
3. [Listing slices using the CLI](#list)
4. [Creating a new slice using the CLI](#create)
5. [Modifying a slice using the CLI](#modify)
6. [Removing a slice using the CLI](#delete)

## <a name="introduction"/> Introduction

5G-EmPOWER WTPs build upon a programmable hypervisor. The hypervisor controls the lifecycle of the slices and is responsible for their creation, monitoring, and management.

The high-level architecture of the hypervisor is shown in the figure below. Each AP can support a variable number of slices. Conversely, each slice can handle several Wi-Fi clients.

![5G-EmPOWER Wi-Fi Hypervisor](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/WiFiSlicing.png)

Each slice is identified by the tuple (SSID, Slice ID). The SSID is the name of the Wi-Fi network, while the Slice ID is an identifier used to distinguish between different traffic types. For reasons of backward compatibility, we use the IP DSCP field as Slice ID.

Network slices are instantiated by the 5G-EmPOWER controller. Frames reaching the WTP is classified according to its L2 destination (which identifies the SSID) address and the IP DSCP field (which maps to the Slice ID).

The null Slice ID is known as _default slice_ and is always available at all WTPs. Traffic with an unknown DSCP value and broadcast/multicast traffic is dispatched to the `default slice`.

## <a name="hypervisor"/> Hypervisor

Slices are characterized by a set of parameters that determine the treatment given to the traffic in each slice. Such parameters include:

* A-MSDU Aggregation (bool): Identifies if the slice should perform traffic aggregation (only A-MSDU traffic is supported).

* Quantum (int). The airtime (in ms) assigned in each slice.

* Station Scheduler. The type of scheduler to be used _within_ a given slice. As of now Round Robin (RR), Deficit Round Robin (DRR), and Airtime Deficit Weighted Round Robin (ADWRR).

The RR and the DRR are well know scheduling policies, will then describe only the ADWRR. In each round, the slices are assigned a fraction of airtime according to their quantum. This is done because the cost of transmitting a frame depends on its length and the channel conditions of the receiver. For example, a receiver placed far from the AP may utilize more resources due to the use of less efficient MCSes and/or more frame retransmissions.

The hypervisor leverages the rate selection statistics of the APs to estimate the required airtime. The algorithm used for this matter is not relevant as long as it includes for each client the link delivery probability for each MCS. In this case, we rely on the Minstrel algorithm.

More details about the ADWRR scheduler can be found here

    Estefanıa Coronado, Roberto Riggio, Jose Villalon, and Antonio Garrido, 
    "Lasagna: Programming Abstractions for End–to–End Slicing in Software-Defined WLANs", 
    in Proc. of IEEE WoWMoM 2018, Chania, Greece.

## <a name="list"/> Listing slices using the CLI

The list of the currently defined slices can be obtained with the following command (make sure to replace the project id with the one in your deployment):

```bash
./empower-ctl.py list-wifi-slices 52313ecb-9d00-4b7d-b873-b55d3d9ada26
```

This should produce an output similar to the following:

```bash
project id 52313ecb-9d00-4b7d-b873-b55d3d9ada26 SSID EmPOWER
Slice ID: 0
    amsdu_aggregation: False
    quantum: 12000
    sta_scheduler: 0
```

## <a name="create"/> Creating/updating a slice using the CLI

A new slice can be created with the following command:

```bash
./empower-ctl.py upsert-wifi-slice 52313ecb-9d00-4b7d-b873-b55d3d9ada26 80
```

In this case, the second parameter is the slice id (an integer between 1 and 255). This should produce an output similar to the following:

```bash
project id 52313ecb-9d00-4b7d-b873-b55d3d9ada26 SSID EmPOWER
Slice ID: 80
    amsdu_aggregation: False
    quantum: 12000
    sta_scheduler: 0
```

If the slice does not exist, then it will be created, otherwise, the slice parameters will be updated:

```bash
./empower-ctl.py upsert-wifi-slice 52313ecb-9d00-4b7d-b873-b55d3d9ada26 80 --quantum=5000
```

This will produce:

```bash
project id 52313ecb-9d00-4b7d-b873-b55d3d9ada26 SSID EmPOWER
Slice ID: 80
    amsdu_aggregation: False
    quantum: 5000
    sta_scheduler: 0
```

## <a name="delete"/> Removing a slice using the CLI

You can delete a slice with the following command:

```bash
./empower-ctl.py delete-wifi-slice 52313ecb-9d00-4b7d-b873-b55d3d9ada26 80 
```

Which will produce the following output:

```bash
slice id 80 status DELETED
```

