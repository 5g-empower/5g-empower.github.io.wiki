# Table of Contents  
1. [Overview](#overview)  
2. [Wireless Termination Points](#wtp)
3. [Light Virtual Access Point Abstraction](#lvap)
3. [Handovers](#handovers)
4. [Resource Blocks](#rbs)
5. [Events](#events)
6. [Primitives](#primitives)

# <a name="overview"/>Overview

In this section, we introduce some fundamental 5G-EmPOWER concepts like `WTPs`, `LVAPs`, `Resource Blocks`, and `events`. Finally, we discuss the primitives for accessing the 5G-EmPOWER SBi. 

<a name="wtp"/>

# Wireless Termination Points

The WTPs available to an app can be accessed using the `wtps` property. The following app prints to screen the list of available WTPs:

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

In this case, there are two WTPs available, one connected and the other disconnected.

# <a name="lvap"/> Light Virtual Access Point Abstraction

The LVAP abstraction provides a high–level interface for wireless clients state management. A client attempting to join the network will trigger the creation of a new LVAP. An LVAP is a per-client virtual access point which simplifies network management and introduces seamless mobility support, i.e., the LVAP abstraction captures the complexities of the IEEE 802.11 protocol stack such as handling of client associations, authentication, and handovers. 

More specifically, every newly received probe request frame from a client at a WTP is forwarded to the controller which may trigger the generation of a probe response frame through the creation of an LVAP at the requesting WTP. The LVAP will thus become a potential candidate AP for the client to perform an association. 

Similarly, each WTP will host as many LVAPs as the number of wireless clients that are currently under its control. Such LVAP has a BSSID that is specific to the newly associated client. Removing an LVAP from a WTP and instantiating it on another WTP effectively results in a handover.

The LVAPs available to an app can be accessed using the `lvaps` property. The following app prints to screen the list of available LVAPs:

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

# <a name="handovers"/> Handovers

Handovers are performed by assigning a new value to the `wtp` property of an LVAP object. The following app assigns all LVAPs in the network to a random WTP. The list of available WTPs is filtered to consider only WTPs that are in the `online` state, i.e. WTPs that are connected and that can host an LVAP.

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

Notice how a proper handover app should take into consideration also parameters like channel quality and/or load.

# <a name="rbs"/> Resource Block Abstraction

The resource block is essentially a Wi-Fi interface at a given WTP. A resource block is identified by three things: the WTP at which the block is available, the channel on which the block is operating, and the type of channel. At the moment there can be two types of channels: Legacy (11b/g/a), and HT20 (11n with 20 MHz channel).

The `blocks` property of a WTP object contains the list of resource blocks (i.e. Wi-Fi Channels) supported by the WTP. For example: 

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

The app should produce the following output on the controller shell (scroll left to see the entire output): 

```shell
{0: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr 04:F0:21:09:F9:9E channel 36 band HT20'), 1: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr D4:CA:6D:14:C2:09 channel 6 band HT20')}
```

This means that the WTP `00:0D:B9:30:3E:18` has two Wi-Fi interface one tuned on channel 36 and the other tuned on channel 6.

The `blocks()` method returns a Python set containing all the available resource blocks:

```python
blocks = self.blocks()
```

Resource Blocks can be filered by channel:

```python
self.blocks().filter_by_channel(6)
```

and by band (0=Legacy, 1=HT20):

```python
self.blocks().filter_by_band(1)
```

The filtering operations can also be combined:

```python
self.blocks().filter_by_channel(6).filter_by_band(1)
```

Resource Blocks can also be sorted by rssi::

```python
self.blocks().sort_by_rssi(lvap.addr).first()
```

The code above returns the blocks which are within range of the specified client sorted from the one with better RSSI to the worst. Finally, `first` returns the first resource block in the list.

# <a name="events"/> Events

The events subsystem allows network programmers to gather information relevant to an app. The following table lists all the 5G-EmPOWER Wi-Fi events. 

Event|Parameters|Description
------------ | -------------  | ------------
lvap_join | lvap  | Callback when an LVAP joins a tenant.
lvap_leave | lvap  | Callback when an LVAP leaves a tenant.
wtp_up | wtp | Callback when a WTP comes online.
wtp_down | wtp | Callback when a WTP goes offline.

For example, using the `wtp_up` event it is possible to trigger a callback when a new WTP connects to the controller.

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

Give a look at the [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/tutorials/events/events.py) app for more examples about how to use events.

# <a name="primitives"/> Primitives

A primitive is a 5G-EmPOWER app that can be used in stand-alone mode or within another app. The main purpose of primitives is to encapsulate and abstract the access to the 5G-EmPOWER SBi which can be too low-level for most apps.

All primitives are non–blocking and, as such, they immediately return control to the calling app. Primitives may support callbacks allowing programmers to be notified when certain events occur.

Most primitives are executed periodically with the period set by the `every` parameter (in ms). Specifying `every = −1` will result in the primitive being scheduled only once.

The following app starts the LVAPBinCounter primitive every time a new LVAP joins the network:

```python
import uuid

from empower.core.app import EApp
from empower.primitives.lvapbincounter.lvapbincounter import LVAPBinCounter


class Primitives(EApp):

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
    return Primitives(service_id=service_id, project_id=project_id, every=every)
```

The `LVAPBinCounter` primitive supports the `counters` callback. Apps that register to this callback using the `add_callback()` method will be notified every time a new measurement is available.

Primitives must be explicitly started calling their `start()` method. Likewise, to properly free up resource, primitives must also be shut down when not needed using the `stop()` method. In this example, we use the `cnts` property of the app to track the primitives that have been started. This allows us to correctly stop the primitives when they are not needed anymore (in this example when the LVAP leaves the network).

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/tutorials/primitives/primitives.py) app for more examples about how to use primitives.

The following table lists the 5G-EmPOWER Wi-Fi primitives.

Primitive|Parameters|Callbacks|Description
------------ | ------------- | ------------- | ------------
[***LVAPBinCounter***](#LVAPBinCounter) | sta, bins, every | `counters` | Aggregate TX/RX packets/bytes in the specified bins for the specified destination address. 

<a name="LVAPBinCounter"/>

## LVAPBinCounter

The LVAPBinCounter primitive allow programmers to track the traffic exchanged by a certain LVAP and to use binning in order to aggregate such information by frame length (useful in wireless networks due to the fact that short packets incur higher transmission overheads).

### Parameters

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
[service_id | The unique UUID of the application. | True | - | UUID
[service_id | The unique UUID of the application. | True | - | UUID
[service_id | The unique UUID of the application. | True | - | UUID
[service_id | The unique UUID of the application. | True | - | UUID
[service_id | The unique UUID of the application. | True | - | UUID

 For example: 

```python
LVAPBinCounter(service_id=uuid.uuid4(), 
               project_id=self.project_id,
               sta=lvap.addr, 
               bins="512, 1514, 8192", 
               every=2000)
```

The statement above instructs the controller to track the packets transmitted and received by a certain LVAP and to aggregate the information into the specified bins. Notice that the query is executed only if the LVAP is associated with the specified SSID otherwise, the packet counters are not updated. 

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/apps/pollers/bincounterpoller.py)  Network App for an example of how this use this primitive.