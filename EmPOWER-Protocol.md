# Introduction

This document provide an index which can be used to access/browse the protocol documentation. Protocol documentation is stored together with the protocol sources in the repository [empower-enb-proto](https://github.com/5g-empower/empower-enb-proto). Such documentation is not aimed to provide a generic view of the protocol behavior, but rather describes in full details messages exchanged between the two element of the communication, ofter addressed as "controller" and "agent".

The documentation is evolving together with the protocol, and before reaching a stable implementation is possible to go through some (possibly disruptive) changes. Every change committed to the protocol will still be aligned with the documentation that is possible to find in the repository.

## Documentation index for version 1

* [Generic introduction to the protocol format](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/protocols.txt)
* [Standard interactions between Controller and Agent](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/lifecycle.txt)
* [Master header](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/header.txt) of the protocol; this is that part of the messages which is ALWAYS present in every message.
* [Event headers](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/events.txt); these are the first classification of the events happening, and describe the nature of the event.
* [Hello message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/hello.txt); this message is used for agent presentation to the controller. The additional task it has is to keep-alive the communication and agent presence in the network.
* [eNB capabilities message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/enbcap.txthttps://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/enbcap.txt); this message describes the capabilities of an eNB.
* [Cell capabilities message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/cellcap.txt); this message describe the capabilities of a single Cell.
* [UE report message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/uerep.txt); this message provides valuable information about UE identity and status.
* [UE measurement message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/uemeas.txt); this message carries measurement and statistics relative to an UE.
* [Cell measurement message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/cellmeas.txt); this message carries measurement and statistics relative to a single Cell.
* [Handover message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/handover.txt); this message carries information to request/describe the handover operation of an UE.
* [RAN slicing message](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/RAN.txt); this message provides useful information and operations that can be performed on the RAN slicing mechanism.
* [TLV tokens](https://github.com/5g-empower/empower-enb-proto/blob/master/documentation/v1/tlv.txt); TLV approach is being used extensively in the protocol. This file provides documentation that describe token by token.

