# Table of Contents  

1. [Overview](#overview)  
2. [Wireless Termination Points](#wtp)
3. [Light Virtual Access Point Abstraction](#lvap)
4. [Resource Blocks](#rbs)
5. [Mobility Management](#handovers)
6. [Events](#events)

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

In this case, there is a single Wi-Fi client with MAC address `60:F4:45:D0:3B:FC` attached to the LVAP `52:31:3E:D0:3B:FC` and associated to the SSID `EmPOWER`.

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

The `blocks()` method returns a Python set containing all the available resource blocks (only resource blocks of connected WTPs are returned):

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

# <a name="handovers"/> Mobility Management

In this section, we shall illustrate how to implement a simple mobility management application. This application is required to periodically handover all the active LVAPs in the network to the WTP which has the best link quality.

Handovers are performed by assigning a new value to the `blocks` property of an LVAP object. The following app hands over all LVAPs in the network to the interface (i.e. the resource block) with the best RSSI in the entire network. 

```python 
from empower.core.app import EApp

class WiFiMobilityManager(EApp):

    def loop(self):
        for lvap in self.lvaps.values():
            lvap.blocks = self.blocks().sort_by_rssi(lvap.addr).first()


def launch(service_id, project_id, every=EVERY):
    return WiFiMobilityManager(service_id=service_id,
                               project_id=project_id,
                               every=2000)
```

The app does so by first obtaining the list of available resource blocks (`blocks()`) then by sorting this list by RSSI (`sort_by_rssi()`) and finally by taking the first resource block in this list (`first()`).

Handovers can also be implemented by assigning to the `wtp` property of an LVAP object an instance of a WTP object. This operation is wrapped by the `wtp` property setter implemented as follows:

```python 
@wtp.setter
def wtp(self, wtp):
    # Initialize the Resource Pool
    pool = ResourcePool()

    # Update the pool with all the available ResourseBlocks
    for block in wtp.blocks.values():
        pool.append(block)

    # Filter blocks so we are sure to go to the same interface and band
    blocks = pool.filter_by_channel(self.blocks[0].channel) \
                 .filter_by_band(self.blocks[0].band) \
                 .first()

    self.blocks = blocks
```

This essentially performs a handover of the client to the resource block on another WTP which is on the same band and channel of the LVAP. 

Handovers between resource blocks on different channels and/or bands are supported but must be implemented by assigning the `blocks` property of the LVAP. 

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
