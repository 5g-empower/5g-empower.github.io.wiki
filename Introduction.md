# Table of Contents
1. [Introduction](#introduction)
2. [System Architecture](#arch)
3. [OpenEmpower Protocol](#openempower)
4. [Wireless Termination Points](#wtp)
5. [Virtual Base Stations](#vbs)

## <a name="introduction"/> Introduction

This section introduces some basic terminology about 5G-EmPOWER. 

* [Network Setup](Network-setup), describes the basic network setups that can be used with 5G-EmPOWER.
* [Setting up the WTP](Setting-up-the-WTP), explains how to build a WTP (which is a Wi-Fi access point).
* [Setting up the VBS](Setting-up-the-VBS), explains how to build a VBS (which is an LTE eNodeB).
* [Setting up the Controller](Setting-up-the-EmPOWER-Runtime), explains how to install and configure the 5G-EmPOWER Controller.
* [Command-Line-Interface](Command-Line-Interface), explains how to use the 5G-EmPOWER Command Line Interface).

For more information about the Wi-Fi API, you can check [here](Python-WiFi-API), if you want more information about the LTE API you can check [here](Python-WiFi-API).

## <a name="arch"/> System Architecture

The figure below sketches the 5G-EmPOWER system architecture. 

![5G-EmPOWER Architecture](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/empower_arch.png)

Here follow some of the main features of the 5G-EmPOWER Controller:

**Soft State.** All the state is kept within the network in a distributed fashion and is synchronized when WTPs and VBSes connect to the 5G-EmPOWER Controller. As a result, the 5G-EmPOWER Controller can be hot-swapped with another instance without affecting the active clients. Moreover, the network itself can still function at its last known state even if the 5G-EmPOWER Controller becomes unavailable.

**Modular Architecture.** Except for the logging subsystem, every other task supported by the 5G-EmPOWER Controller is implemented as a plugin (i.e., a Python module) that can be loaded at runtime. 

**Slicing.** Multiple logical virtual networks, or slices, can be instantiated on top of the same physical infrastructure. A slice is a virtual network with its radio resources. Applications are instantiated in one or more virtual networks and can only affect the state of the wireless clients associated with that network.

<a name="openempower"/>

## OpenEmpower protocol

To connect to the 5G-EmPOWER controller, WTPs and VBSes must implement the vendor-neutral OpenEmpower. The actual implementation of the OpenEmpower protocol is data-path-dependent. More information about the protocol can be found here:

    Estefania Coronado, Shah Nawaz Khan, and Roberto Riggio, "5G-EmPOWER: A 
    Software-Defined Networking Platform for 5G Radio Access Networks", in 
    IEEE Transactions on Network and Service Management, vol. 16, no. 2, pp. 
    715-728, June 2019.

<a name="wtp"/>

## Wireless Termination Points (WTPs)

The WTPs are the physical devices handling the low-level communication with the clients. WTPs are essentially Wi-Fi Access Points running the 5G-EmPOWER LVAP Agent.

The picture below shows one of the WiFi WTPs used in our testbed. The WTP is based on [PCEngines Alix 2D2](http://www.pcengines.ch/alix2d2.htm) processing board and is equipped with two Mikrotic R52Hn interfaces (Atheros 802.11n with 2x2 MIMO).

![PCEngines Alix 2D WTP](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/wtp_alix_2d.jpg)

<a name="vbs"/>

## Virtual Base Stations (VBSes)

The VBSes are LTE eNodeBs with support for the 5G-EmPOWER eNB agent. The VBSes in our laboratory are build using [srsLTE](https://www.srslte.com/). As SDR we are using Ettus B210 and Ettus B210 mini.

![Ettus B210 mini-based VBS](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/vbs_nuc_b210mini.jpeg)