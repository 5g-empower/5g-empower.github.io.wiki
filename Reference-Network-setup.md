# Table of Contents

1. [Introduction](#introduction)
2. [Wi-Fi Reference Network](#wtps)
3. [LTE Reference Network](#vbses)

## <a name="introduction"/> Introduction

All the network setups described in this section have a few common elements, namely one legacy switch, and one Router. The router is assumed to run DHCP/DNS servers and to perform NAT.

A simple home router can easily be used for this task. Likewise, the switch can be a consumer switch with at least 4 Ethernet ports (many home routers often have an integrated switch).

It is recommended that all nodes in your 5G-EmPOWER managed network (Controller, WTPs, and VBSes) are in the same sub-network. It is recommended to use a static IP address for the Controller node or to reserve one IP address for the Controller node on the DHCP server.

## <a name="wtps"/> Wi-Fi Reference Network

The figure below sketches a very simple network setup consisting of two WTPs. In this setup, the WTPs and the Wi-Fi clients will receive their IP addresses from the DHCP server. Instructions about how to configure the WTPs can be found [here](Setting-up-the-WTP).

![Simple Network Setup with just WTPs](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/SimpleNetwork.png)

## <a name="vbses"/> LTE Reference Network

The figure below sketches a network setup consisting of one VBS. The VBS consists of one laptop running the srsLTE stack, one laptop running the nextEPC core network, and one USRP B210 Software Defined Radio. Instructions about how to configure the VBS can be found [here](Setting-up-the-VBS).

![Simple Network Setup with just one VBS](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/SimpleNetworkVBS.png)
