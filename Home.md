# Welcome to the 5G-EmPOWER wiki!

**Please use the sidebar on the right to navigate through this WIKI.**

5G-EmPOWER is an open Mobile Network Operating System. Its flexible architecture and the high-level programming APIs allow for fast prototyping of novel services and applications.

The 5G-EmPOWER Mobile Network Operating System consists of the following components:

* empower-runtime, the Python-based 5G-EmPOWER controller. This allows to program Wi-Fi AP, LTE eNBs, and CPPs by writing network apps using either the [REST](https://github.com/5g-empower/5g-empower.github.io/wiki/REST-API-documentation) interface or the [Python](https://github.com/5g-empower/5g-empower.github.io/wiki/Python-API-documentation) SDK.
* empower-lvap-agent, the 5G-EmPOWER Wi-Fi agent. This is an implementation of a Wi-Fi AP supporting the [OpenEmpower](https://github.com/5g-empower/5g-empower.github.io/wiki/EmPOWER-Protocol) protocol.
* empower-lvnf-agent, the 5G-EmPOWER LVNF agent. This allows to implement the Click Packet Processors ([CPPs](https://github.com/5g-empower/5g-empower.github.io/wiki/Terminology#cpp)).
* empower-enb-agent, the 5G-EmPOWER LTE agent library. 
* empower-enb-proto, the [OpenEmpower](https://github.com/5g-empower/5g-empower.github.io/wiki/EmPOWER-Protocol) LTE protocol library.
* empower-srsLTE, a branch of srsLTE with the 5G-EmPOWER eNB agent.
* empower-lede-packages, the 5G-EmPOWER LVAP agent package for LEDE 17.01.
* empower-lede, a branch of LEDE 17.01 including some patches and the empower-lede-packages feed.
* empower-ryu, a branch of the Ryu controller with the 5G-EmPOWER [Intent-based Networking](https://github.com/5g-empower/5g-empower.github.io/wiki/EmPOWER-IBN) Interface.
* empower-manager, the 5G-EmPOWER Command Line Interface.
* empower-config, the configuration files for the Wi-Fi WTPs.
* empower-ctrl-discover, a command line utility for retrieving the control advertisement frames
* empower-simple-xmlrpc, a demo XML-RPC application using the EmPOWER REST API.

5G-EmPOWER is being developed by the Wireless and Networked Systems ([WiN](http://create-net.fbk.eu/win)) research unit at [CREATE-NET](http://create-net.fbk.eu/).