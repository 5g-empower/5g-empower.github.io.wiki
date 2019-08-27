# Table of Contents  
1. [Overview](#overview)  
2. [Wireless Termination Points](#wtp)
3. [Light Virtual Access Point Abstraction](#lvap)
4. [Resource Blocks](#rbs)
5. [Events](#events)
6. [Primitives](#primitives)

# <a name="overview"/>Overview

In this section we introduce some fundamental 5G-EmPOWER concepts like `WTPs`, `LVAPs`, `Resource Blocks`, and `events`. Finally, we also list some apps that are bundled with the controller and that leverage on the 5G-EmPOWER SBi. These apps can be used in standalone mode as well as in conjunction with other apps.

<a name="wtp"/>

# Wireless Termination Points

WTPs are Wi-Fi APs connected to an instance of the 5G-EmPOWER controller.

The list of WTPs available to the apps can be accessed using the `wtps` property. The following app prints to screen the list of available WTPs:

```python
from empower.core.app import EApp

class TestApp(EApp):
    def loop(self):
        for wtp in self.wtps.values():
            print(wtp)

def launch(service_id, project_id, every=2000):
    return TestApp(service_id=service_id, project_id=project_id, every=every)
```

The app should produce the following output on the controller shell: 

```shell
...
00:0D:B9:30:3E:04
00:0D:B9:30:3E:18 at 192.168.1.9:38756 last_seen 138382
...
```

In this case there are two WTPs available, one connected and the other disconnected.

# <a name="lvap"/> Light Virtual Access Point Abstraction

The LVAP abstraction provides a high–level interface for wireless clients state management. A client attempting to join the network, will trigger the creation of a new LVAP. An LVAP is a per–client virtual access point which simplifies network management and introduces seamless mobility support, i.e., the LVAP abstraction captures the complexities of the IEEE 802.11 protocol stack such as handling of client associations, authentication, and handovers. 

More specifically, every newly received probe request frame from a client at a WTP is forwarded to the controller which may trigger the generation of a probe response frame through the creation of an LVAP at the requesting WTP. The LVAP will thus become a potential candidate AP for the client to perform an association. 

Similarly each WTP will host as many LVAPs as the number of wireless clients that are currently under its control. Such LVAP has a BSSID that is specific to the newly associated client. Removing a LVAP from a WTP and instantiating it on another WTP effectively results in a handover.

The list of LVAPs available to the app can be accessed using the `lvaps` property. The following app prints to screen the list of LVAPs in the project:

```python
from empower.core.app import EApp

class Test(EApp):
    def loop(self):
        for lvap in self.lvaps.values():
            print(lvap)

def launch(service_id, project_id, every=2000):
    return Test(service_id=service_id, project_id=project_id, every=every)
```

The app should produce the following output on the controller shell: 

```shell
...
addr 60:F4:45:D0:3B:FC bssid 52:31:3E:D0:3B:FC ssid EmPOWER networks 
[ (EtherAddress('52:31:3E:D0:3B:FC'), SSID('EmPOWER')) ] assoc_id 8 ASSOC AUTH
...
...
```

In this case there is a single Wi-Fi client with MAC address `60:F4:45:D0:3B:FC` attached to the LVAP `52:31:3E:D0:3B:FC` and associated to the SSID `EmPOWER`.

Handovers can be performed by assigning a new value to the `wtp` property of an LVAP object. For example, the following app assign all LVAPs in the network to a random WTP. Notice how, the list of available WTPs is filtered in order to consider only WTPs that are in the `online` state, i.e. WTPs that are actually connected and that can host an LVAP.

```python 
import random

from empower.core.app import EApp

class TestApp(EApp):
    def loop(self):
        for lvap in self.lvaps.values():
            connected = [wtp for wtp in self.wtps.values() if wtp.is_online()]
            lvap.wtp = random.choice(connected)

def launch(service_id, project_id, every=2000):
    return TestApp(service_id=service_id, project_id=project_id, every=every)
```

This app is of course just meant to be an example. A proper handover app should take into consideration also parameters like channel quaility and/or load.

# <a name="rbs"/> Resource Block Abstraction

The _Resource Block_ is essentially a Wi-Fi interface at a given WTP. A Resource Block_ is identified by three things: the WTP at which the block is available, the channel on which the block is operating, and the type of channel. At the moment there can be two types of channels: Legacy (11b/g/a), and HT20 (11n with 20 MHz channel).

Each WTP instance has a `blocks` property which contains the list of resource blocks (i.e. Wi-Fi Channels) supported by the WTP. For example: 

```python
import random

from empower.core.app import EApp

class TestApp(EApp):
    def loop(self):
        for wtp in self.wtps.values():
            print(wtp.blocks)

def launch(service_id, project_id, every=2000):
    return TestApp(service_id=service_id, project_id=project_id, every=every)
```

The app should produce the following output on the controller shell: 

```shell
{0: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr 04:F0:21:09:F9:9E channel 36 band HT20'), 1: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr D4:CA:6D:14:C2:09 channel 6 band HT20')}
```

This means that the WTP `00:0D:B9:30:3E:18` has two Wi-Fi interface one tuned on channel 36 and the other tuned on channel 6.

A shortcut to get the list of all _Resource blocks_ available to an app can be accessed using the `blocks()` method:

```python
blocks = self.blocks()
```

_Resource blocks_ can be filered using different criteria. For example it is possible to filter by channel:

```python
self.blocks().filter_by_channel(6)
```

This returns all the resource blocks tuned on channel 6. Similarly all the blocks supporting a certain band can be obtained with (0=Legacy, 1=HT20):

```python
self.blocks().filter_by_band(1)
```

The filering operations can also be combined:

```python
self.blocks().filter_by_channel(6) \
             .filter_by_band(1)
```

Blocks can also be sorted by rssi with:

```python
self.blocks().filter_by_channel(6) \
             .filter_by_band(1) \
             .sort_by_rssi(lvap.addr) \
             .first()
```

The code above returns the blocks which are within range of the specified client sorted from the one with better RSSI to the worst. Finally, the _first_ returns the first blocks in the list.

A basic mobility management app implemented using said features is described [here](Tutorial-Mobility-Manager-(WiFi)).

# <a name="events"/> Events

The events subsystem allow network programmers to gather information relevant for a given app. The following table lists the 5G-EmPOWER Wi-Fi events. 

Event|Parameters|Description
------------ | -------------  | ------------
lvap_join | lvap  | Callback when a LVAP joins a tenant.
lvap_leave | lvap  | Callback when a LVAP leaves a tenant.
wtp_up | wtp | Callback when a WTP comes online.
wtp_down | wtp | Callback when a WTP goes offline.

For example, using the `wtp_upevent event it is possible to trigger a callback when a new WTP connects to the controller.

```python
from empower.core.app import EApp

class Events(EApp):
    def wtp_up(self, wtp):
        self.log.info("WTP %s connected!", wtp.addr)


def launch(service_id, project_id, every=-1):
    return Events(service_id=service_id, project_id=project_id, every=every)
```

This will simply print
```shell
WTP 00:0D:B9:30:3E:18 connected!
```

Give a look at the [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/events/events.py) app for some examples about how to use events.

# <a name="primitives"/> Primitives

A primitives is a 5G-EmPOWER app that can be used in stand alone mode or within another app. 

The main purpose of primitives is to encapsulate and abstract the access to the 5G-EmPOWER SBi which can be too low-level for most apps.

All primitives are non–blocking and, as such, they immediately return control to the calling app.

Primitives may support callbacks allows programmers to be notified when certain events occurs.

Most primitive are executed periodically with the period set by the _every_ parameter (in ms). Specifying `every = −1` will result in the primitive being scheduled only once.

The following app starts the LVAPBinCounter primitive every time a new LVAP joins the network:

```python
import uuid

from empower.core.app import EApp
from empower.apps.lvapbincounter.lvapbincounter import LVAPBinCounter


class TestApp(EApp):

    def __init__(self, service_id, project_id, message, every):

        super().__init__(service_id=service_id,
                         project_id=project_id,
                         every=every)

        self.cnts = {}

    def counter_callback(self, counters):

        accum = []

        accum.append("sta %s " % counters['sta'])
        accum.append("tx_packets %s " % counters['tx_packets'])
        accum.append("rx_packets %s " % counters['rx_packets'])
        accum.append("rx_bytes %s " % counters['rx_bytes'])
        accum.append("tx_packets %s " % counters['tx_packets'])
        accum.append("tx_packets %s " % counters['tx_packets'])

        self.log.info("New counters: %s", "".join(accum))

    def lvap_join(self, lvap):

        self.cnts[lvap.addr] = \
            LVAPBinCounter(service_id=uuid.uuid4(), project_id=self.project_id,
                           sta=lvap.addr, every=2000)

        self.cnts[lvap.addr].start(False)

        self.cnts[lvap.addr].add_callback("counters", self.counter_callback)

    def lvap_leave(self, lvap):

        if lvap.addr not in self.cnts:
            return

        self.cnts[lvap.addr].stop(False)
        del self.cnts[lvap.addr]


def launch(service_id, project_id, every=2000):
    return TestApp(service_id=service_id, project_id=project_id, every=every)
```

Notice how we use the `cnts` property of the app in order to track the primitives that have been started. This allows us to correctely stop the primitives when it is not needed anymore (in this example when the LVAP leaves the network).

The _LVAPBinCounter_ primitive supports the _counters_ callback. Apps that register to this callback using the _add_callback_ will be notified everytime a new measurement is available.

The following table lists the 5G-EmPOWER Wi-Fi primitives.

Primitive|Parameters|Callbacks|Description
------------ | ------------- | ------------- | ------------
[***LVAPBinCounter***](#LVAPBinCounter) | sta, bins, every | `counters` | Aggregate TX/RX packets/bytes in the specified bins for the specified destination address. 

<a name="LVAPBinCounter"/>

## LVAPBinCounter

The LVAPBinCounter primitive allow programmers to track the traffic exchanged by a certain LVAP and to use binning in order to aggregate such information by frame length (useful in wireless networks due to the fact that short packets incur higher transmission overheads). For example: 

```python
self.bin_counter(lvap="22:13:a4:cc:de:cb",
                 bins=[512, 1514, 8192],  
                 every=5000,  
                 callback=self.counters_callback)
```

The statement above instructs the controller to track the packets transmitted and received by a certain LVAP and to aggregate the information into the specified bins. Notice that the query is executed only if the LVAP is associated to the specified SSID otherwise the packet counters are not updated. 

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/bincounterpoller.py)  Network App for an example about how this use this primitive.


<a name="cqm"/>

## User/Network Channel Quality Maps

The User/Network Channel Quality Map primitive allows the programmer to query a WTP requesting the list of its neighbouring stations or networks in the specified block.

```python
self.ucqm(block=block,
          every=5000,
          callback=ucqm_callback)
```

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/mapspoller.py)  Network App for an example about how this use this primitive.

<a name="lvapstats"/>

## LVAP Stats

Access to the downlink transmission statistics is possible using the lvap_stats primitive. For each supported MCS the average delivery probability and the expected throughput are reported together with the total number of successful and failed transmissions since the LVAP was moved to the WTP.

```python
self.lvap_stats(lvap="22:13:a4:cc:de:cb",,
                every=5000,  
                callback=lvap_stats_callback)  
```

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/lvapstatspoller.py)  Network App for an example about how this use this primitive.

<a name="rssi"/>

## RSSI Trigger

The RSSI primitive allows programmers to trigger a callback when the RSSI of an LVAP goes below a certain value. For example:

```python
self.rssi(lvap='11:22:33:44:55:66', 
          value=-30, 
          relation='LT',
          callback=low_rssi)
```

After the trigger has fired for the first time and as long as the RSSI remains below the specified value, the callback method is not called again by the same WTP, however the same callback may be triggered by other WTPs. 

<a name="slice_stats"/>

## Slice State

The slice_stats primitive allow programmers fetch the statistics associated with a certain slice. 

```python
for block in wtp.supports:
    self.slice_stats(block=block,
                     dscp="0x0",
                     callback=self.slice_stats_callback)
```

The statement above instructs the controller to track the packets transmitted using the dscp _0x0_. 

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/slicestatspoller.py)  Network App for an example about how this use this primitive.

<a name="summary"/>

## Link Summary

The summary primitive allows programmers to access link-layer events and the associated meta-data. 

```python
self.summary(addr='11:22:33:44:55:66', 
             block=block,
             limit=10,
             period=2000,
             callback=summary_callback)
```

The statement above generates a periodic callback when a traffic trace has been received from a WTP. The traffic traces includes all the link–layer events within the decoding range of the WTP. The limit parameters instructs the WTP to send only a specified number of traces after which the operation is stopped and all the allocated data structures on the WTP are freed. Specifying −1 results in the WTP sending traffic traces forever. It is
also possible to filter link–layer by source MAC Address.

Example of how to handle the callback:

```python
def summary_callback(summary):
    self.log.info("New summary from %s addr %s frames %u", 
                   summary.block,
                   summary.addr, 
                   len(summary.frames))
```

The frames property contains the meta-data associated to the collected link-layer events:
* Transmitter Address. The MAC address of the transmitter.
* TSFT. The 802.11 MAC’s 64-bit Time Synchronization Function Timer. Each frame received by the radio interface is timestamped with a 1μsec resolution clock by the 802.11 driver.
* The frame RSSI (in dB), Rate (in Mb/s), Length (in bytes), and Duration (in μsec).
* Sequence, The 802.11 MAC’s 16-bit sequence number. This counter is incremented by the transmitter after a successful transmission.

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/survey/survey.py)  Network App for an example about how this use this primitive.

<a name="txp_bin_counter"/>

## TXP Bin Counter

The txp_bin_counter primitive allow programmers fetch the statistics associated with a certain transmission policy. For example lets assume that you want to use 24 Mb/s as MCS for broadcast frames over all the interfaces of a given WTP. This can be done with the following code:

```python
for block in wtp.supports:
    tx_policy = block.tx_policies[EtherAddress("ff:ff:ff:ff:ff:ff")]
    tx_policy.mcast = TX_MCAST_LEGACY
    tx_policy.mcs = [24]
```

Now if you want to track the frames transmitted to that address you can use the following code:

```python
for block in wtp.supports:
    self.txp_bin_counter(block=block,
                         mcast="ff:ff:ff:ff:ff:ff",
                         callback=self.txp_bin_counter_callback)
```

The statement above instructs the controller to track the packets transmitted to that address by the specified WTP. Notice that despite its name, the _mcast_ field can be used also to specify unicast addresses.

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/txpstatspoller.py)  Network App for an example about how this use this primitive.

<a name="wifi_stats"/>

## WiFi Stats

The Busyness primitive allows the programmer to query a WTP requesting the channel busyness ratio for the specified block.

```python
self.wifi_stats(block=block,
                every=5000,
                callback=busyness_callback)
```

Given a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/wifistatspoller.py)  Network App for an example about how this use this primitive.
