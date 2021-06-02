# Table of Contents

1. [Overview](#overview)
2. [Wireless Termination Points](#wtp)
3. [Light Virtual Access Point Abstraction](#lvap)
4. [Resource Blocks](#rbs)
5. [Mobility Management](#handovers)
6. [Events](#events)
7. [Primitives and Workers](#sbi)

# <a name="overview"/>Overview

In this section:

* We introduce the `WTPs`, `LVAPs`, and `Resource Blocks` concepts
* We illustrate how to write a simple mobility management application
* We introduce the events supported by the controller
* We introduce a set of applications and workers bundled with the controller

<a name="wtp"/>

# Wireless Termination Points

The WTPs available to an app can be accessed using the `wtps` property. The following app prints to screen the list of available WTPs:

```python
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class TestApp(EWiFiApp):
    def loop(self):
        for wtp in self.wtps.values():
            print(wtp)

def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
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

The LVAP abstraction provides a high–level interface for wireless clients state management. A client attempting to join the network will trigger the creation of a new LVAP. An LVAP is a per-client virtual access point that simplifies network management and introduces seamless mobility support, i.e., the LVAP abstraction captures the complexities of the IEEE 802.11 protocol stack such as handling of client associations, authentication, and handovers.

More specifically, every newly received probe request frame from a client at a WTP is forwarded to the controller which may trigger the generation of a probe response frame through the creation of an LVAP at the requesting WTP. The LVAP will thus become a potential candidate AP for the client to perform an association.

Similarly, each WTP will host as many LVAPs as the number of wireless clients that are currently under its control. Such LVAP has a BSSID that is specific to the newly associated client. Removing an LVAP from a WTP and instantiating it on another WTP effectively results in a handover.

The LVAPs available to an app can be accessed using the `lvaps` property. The following app prints to screen the list of available LVAPs:

```python
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class Test(EWiFiApp):
    def loop(self):
        for lvap in self.lvaps.values():
            print(lvap)

def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
```

The app should produce the following output on the controller shell:

```shell
...
addr 60:F4:45:D0:3B:FC bssid 52:31:3E:D0:3B:FC ssid EmPOWER networks [ (EtherAddress('52:31:3E:D0:3B:FC'), SSID('EmPOWER')), (EtherAddress('52:31:3E:14:C2:09'), SSID('SharedEmPOWER')) ] assoc_id 1301 ASSOC AUTH
...
```

In this case, there is a single Wi-Fi client with MAC address `60:F4:45:D0:3B:FC` attached to the LVAP `52:31:3E:D0:3B:FC` and associated to the SSID `EmPOWER`.

# <a name="rbs"/> Resource Block Abstraction

The resource block is essentially a Wi-Fi interface at a given WTP. A resource block is identified by three things: the WTP at which the block is available, the channel on which the block is operating, and the type of channel. At the moment there can be two types of channels: Legacy (11b/g/a), and HT20 (11n with 20 MHz channel).

The `blocks` property of a WTP object contains the list of resource blocks (i.e. Wi-Fi Channels) supported by the WTP. For example:

```python
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class TestApp(EWiFiApp):
    def loop(self):
        for wtp in self.wtps.values():
            print(wtp.blocks)

def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
```

The app should produce the following output on the controller shell (scroll left to see the entire output):

```shell
{0: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr 04:F0:21:09:F9:9E channel 36 band HT20'), 1: ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr D4:CA:6D:14:C2:09 channel 6 band HT20')}
```

This means that the WTP `00:0D:B9:30:3E:18` has two Wi-Fi interface one tuned on channel 36 and the other tuned on channel 6.

The `blocks()` method returns a Python set containing all the available resource blocks (only resource blocks of connected WTPs are returned):

```python
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class TestApp(EWiFiApp):
    def loop(self):
        print(self.blocks())

def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
```

The app should produce the following output on the controller shell (scroll left to see the entire output):

```shell
[ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr 04:F0:21:09:F9:9E channel 36 band HT20'), ResourceBlock('wtp 00:0D:B9:30:3E:18 hwaddr D4:CA:6D:14:C2:09 channel 6 band HT20')]
```

Resource Blocks can be filtered by channel:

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
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class WiFiMobilityManager(EWiFiApp):

    def loop(self):
        for lvap in self.lvaps.values():
            lvap.blocks = self.blocks().sort_by_rssi(lvap.addr).first()

def launch(context, service_id, every=2000):

    return WiFiMobilityManager(context=context, service_id=service_id,
                               every=every)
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
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class TestApp(EWiFiApp):
    def wtp_up(self, wtp):
        self.log.info("WTP %s connected!", wtp.addr)


def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
```

This will simply print
```shell
WTP 00:0D:B9:30:3E:18 connected!
```

## <a name="sbi"/> Primitives and Workers

This section describes a set of Wi-Fi specific services bundled with the controller. The main purpose of this set of services is to abstract access to the 5G-EmPOWER SBi which can be too low-level for most general-purpose apps. To avoid confusion with general-purpose apps, in the rest of this section, we will use the term `primitive` to refer to an app that uses the 5G-EmPOWER SBi.

Both primitives and workers are loaded using the `get_service()` method. This method has one mandatory parameter, i.e. the name of the primitive or of the worker, followed by all the parameters required by the primitive/worker itself passed by _name_.

The sample app below load the `lvapbincounter` application when a new LVAP join the network. Notice how the address of the station that just joined the network is passed by _name_ in the `get_service` call.

The sample app
```python
from empower.managers.ranmanager.lvapp.wifiapp import EWiFiApp

class TestApp(EWiFiApp):

    def lvap_bin_counters_callback(self, counter):
        """Called when a new measurement is available."""

        import pprint
        pprint.pprint(counter.to_dict())

    def lvap_join(self, lvap):
        """Called when an LVAP joins a tenant."""

        service = "empower.primitives.lvapbincounter.lvapbincounter"
        app = self.get_service(service, sta=lvap.addr)
        app.add_callback(self.lvap_bin_counters_callback)

def launch(context, service_id, every=2000):
    return TestApp(context=context, service_id=service_id, every=every)
```

The `get_service()` method is idempotent, meaning that, if called with the same parameters, it will always return the same instance of the primitive. As a result, if the same station leaves and joins the network several times there will be only one instance of the `lvapbincounter` primitive.

Apps can register callbacks to be notified when a certain event happens. For example, the `lvapbincounter` primitive generates a callback every time a new measurement is available. Also the `add_callback()` method is idempotent.

### <a name="sbi"/> Primitives

The following table lists the 5G-EmPOWER Wi-Fi primitives.

Primitive|Description
------------ | ------------
[***lvapbincounter***](#LVAPBinCounter) | Monitor TX/RX packets/bytes.
[***txpbincounter***](#TXPBinCounter) | Monitor TX packets/bytes.
[***wifircstats***](#RCStats) | Monitor rate control statistics.
[***wifislicestats***](#SliceStats) | Monitor slice statistics.

#### <a name="LVAPBinCounter"/> LVAP Bin Counter

The `lvapbincounter` primitive allows programmers to track the traffic exchanged by a certain LVAP and to use binning to aggregate such information by frame length (useful in wireless networks since short packets incur higher transmission overheads).

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
sta | The LVAP to be monitored. | True | - | EtherAddress
bins | The bins for the measurements (comma separated). | False | "8192" | String
every | The control loop period (in ms). | False | 2000 | UUID

An object of type `LVAPBinCounter` is passed as single parameter to all registered callbacks. An sample dict representation of such object is reported below:

```python
{'bins': [8192],
 'counters': {'rx_bps': [20.892300872014935],
              'rx_bytes': [86849],
              'rx_packets': [505],
              'rx_pps': [0.4974357350479746],
              'tx_bps': [29.84614410287848],
              'tx_bytes': [263767],
              'tx_packets': [438],
              'tx_pps': [0.4974357350479746]},
 'name': 'empower.primitives.lvapbincounter.lvapbincounter',
 'params': {'bins': [8192],
            'every': 2000,
            'project_id': UUID('52313ecb-9d00-4b7d-b873-b55d3d9ada26'),
            'service_id': UUID('e9b4cb23-644e-45a1-a92b-e2f03d63a0e6'),
            'sta': EtherAddress('60:F4:45:D0:3B:FC')},
 'sta': EtherAddress('60:F4:45:D0:3B:FC')}
```

#### <a name="TXPBinCounter"/> TXP Bin Counter

The `txpbincounter` primitive allows programmers to track the traffic transmitted to a given address to use binning to aggregate such information by frame length.

This primitive differs from `LVAPBinCounter` in that it allows to track traffic transmitted to addresses that are not LVAPs. For example, it can be used to collect counters for broadcast and multicast addresses.

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
addr | The address to be monitored. | True | - | EtherAddress
bins | The bins for the measurements (comma separated). | False | "8192" | String
every | The control loop period (in ms). | False | 2000 | UUID

An object of type `TXPBinCounter` is passed as single parameter to all registered callbacks. An sample dict representation of such object is reported below:

```python
{'addr': EtherAddress('FF:FF:FF:FF:FF:FF'),
 'bins': [8192],
 'counters': {'tx_bps': [0.0],
              'tx_bytes': [0],
              'tx_packets': [0],
              'tx_pps': [0.0]},
 'iface_id': 0,
 'name': 'empower.primitives.txpbincounter.txpbincounter',
 'params': {'addr': EtherAddress('60:F4:45:D0:3B:FC'),
            'bins': [8192],
            'every': 2000,
            'iface_id': 0,
            'project_id': UUID('52313ecb-9d00-4b7d-b873-b55d3d9ada26'),
            'service_id': UUID('941a6362-8b74-4421-89b9-86ba35c7f138')}}
```

#### <a name="RCStats"/> Wi-Fi Rate Control Stats

The `wifircstats` primitive allows programmers to track the rate control statistics for a given LVAP.

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
sta | The LVAP to be monitored. | True | - | EtherAddress
every | The control loop period (in ms). | False | 2000 | UUID

An object of type `TXPBinCounter` is passed as single parameter to all registered callbacks. An sample dict representation of such object is reported below:

```python
{'best_prob': 8,
 'best_tp': 10,
 'name': 'empower.primitives.wifircstats.wifircstats',
 'params': {'every': 2000,
            'project_id': UUID('52313ecb-9d00-4b7d-b873-b55d3d9ada26'),
            'service_id': UUID('a9276d56-8d1b-4e61-bf54-eb2a0db0e163'),
            'sta': EtherAddress('60:F4:45:D0:3B:FC')},
 'rates': {0: {'cur_prob': 5.555555555555555,
               'cur_tp': 0.383875,
               'hist_attempts': 535,
               'hist_successes': 26,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 8.222222222222221},
           1: {'cur_prob': 0.0,
               'cur_tp': 0.0,
               'hist_attempts': 0,
               'hist_successes': 0,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 0.0},
           2: {'cur_prob': 0.0,
               'cur_tp': 0.0,
               'hist_attempts': 0,
               'hist_successes': 0,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 0.0},
           3: {'cur_prob': 0.0,
               'cur_tp': 0.38321354166666666,
               'hist_attempts': 1040,
               'hist_successes': 88,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 2.5388888888888888},
           4: {'cur_prob': 0.0,
               'cur_tp': 0.0,
               'hist_attempts': 34,
               'hist_successes': 0,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 0.0},
           5: {'cur_prob': 0.0,
               'cur_tp': 0.9134249999999999,
               'hist_attempts': 6868,
               'hist_successes': 644,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 3.8},
           6: {'cur_prob': 0.0,
               'cur_tp': 1.029978125,
               'hist_attempts': 6258,
               'hist_successes': 455,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 4.011111111111111},
           7: {'cur_prob': 0.0,
               'cur_tp': 1.053425,
               'hist_attempts': 7282,
               'hist_successes': 674,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 3.8666666666666667},
           8: {'cur_prob': 0.0,
               'cur_tp': 0.8638703124999999,
               'hist_attempts': 1061,
               'hist_successes': 24,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 9.983333333333333},
           9: {'cur_prob': 0.0,
               'cur_tp': 0.898078125,
               'hist_attempts': 1291,
               'hist_successes': 40,
               'last_attempts': 0,
               'last_successes': 0,
               'prob': 5.95},
           10: {'cur_prob': 0.0,
                'cur_tp': 1.117334375,
                'hist_attempts': 1619,
                'hist_successes': 78,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 5.566666666666666},
           11: {'cur_prob': 0.0,
                'cur_tp': 1.0362833333333332,
                'hist_attempts': 1963,
                'hist_successes': 47,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 4.311111111111111},
           12: {'cur_prob': 0.0,
                'cur_tp': 1.0147604166666668,
                'hist_attempts': 4490,
                'hist_successes': 205,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 3.388888888888889},
           13: {'cur_prob': 0.0,
                'cur_tp': 1.0945874999999998,
                'hist_attempts': 3624,
                'hist_successes': 87,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 3.2111111111111112},
           14: {'cur_prob': 0.0,
                'cur_tp': 0.870525,
                'hist_attempts': 3688,
                'hist_successes': 108,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 2.433333333333333},
           15: {'cur_prob': 0.0,
                'cur_tp': 0.9114000000000001,
                'hist_attempts': 7171,
                'hist_successes': 251,
                'last_attempts': 0,
                'last_successes': 0,
                'prob': 2.45}},
 'sta': EtherAddress('60:F4:45:D0:3B:FC')}
```

#### <a name="SliceStats"/> Wi-Fi Slice Stats

The `wifislicestats` primitive allows programmers to track the statistics for a given slice.

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
slice_id | The slice to be monitored. | True | - | int
every | The control loop period (in ms). | False | 2000 | UUID

An object of type `SliceStats` is passed as single parameter to all registered callbacks. An sample dict representation of such object is reported below:

```python
{'name': 'empower.primitives.wifislicestats.wifislicestats',
 'params': {'every': 2000,
            'project_id': UUID('52313ecb-9d00-4b7d-b873-b55d3d9ada26'),
            'service_id': UUID('6db449a9-08a1-4a18-98d4-3b242c2270bf'),
            'slice_id': 0},
 'slice_id': 0,
 'stats': {EtherAddress('00:0D:B9:30:3E:18'): {0: {'deficit_used': 0,
                                                   'max_queue_length': 0,
                                                   'tx_bytes': 0,
                                                   'tx_packets': 0},
                                               1: {'deficit_used': 14262152,
                                                   'max_queue_length': 39,
                                                   'tx_bytes': 2153602,
                                                   'tx_packets': 5346}}}}
```

### <a name="sbi"/> Workers

The following table lists the 5G-EmPOWER Wi-Fi workers.

Primitive|Description
------------ | ------------
[***wifichannelqualitymap***](#ChannelQualityMap) | Build an RSSI Map of the environment.
[***wifichannelstats***](#ChannelStats) | Tracks the time spend by WiFI interface in TX, RX, ED, and Idle mode.

#### <a name="ChannelQualityMap"/> Channel Quality Map

The `wifichannelqualitymap` worker builds an RSSI map of the environment. The map distinguishes between stations and access points. For each device, several RSSI measurements are reported.

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
every | The control loop period (in ms). | False | 2000 | Int

#### <a name="ChannelStats"/> Channel Stats

The `wifichannelstats` worker tracks the time spent by each WTP in transmission, reception, energy detection, and idle mode.

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
every | The control loop period (in ms). | False | 2000 | Int
