# Introduction

A primitive is a 5G-EmPOWER app that can be used in stand-alone mode or within another app. The main purpose of primitives is to encapsulate and abstract the access to the 5G-EmPOWER SBi which can be too low-level for most apps.

All primitives are non–blocking and, as such, they immediately return control to the calling app. Primitives may support callbacks allowing programmers to be notified when certain events occur.

Most primitives are executed periodically with the period set by the `every` parameter (in ms). Specifying `every = −1` will result in the primitive being scheduled only once.

The following app starts the `lvapbincounter` primitive every time a new LVAP joins the network:

```python
import pprint

from empower.core.app import EApp
from empower.core.app import EVERY


class TutorialPrimitives(EApp):

    def __init__(self, service_id, project_id, every=EVERY):

        super().__init__(service_id=service_id,
                         project_id=project_id,
                         every=every)

        self.counters = {}

    def counters_callback(self, counters):

        pprint.pprint(counters)
        accum = []

        accum.append("sta %s " % counters['sta'])
        accum.append("tx_packets %s " % counters['tx_packets'])
        accum.append("rx_packets %s " % counters['rx_packets'])
        accum.append("rx_bytes %s " % counters['rx_bytes'])
        accum.append("tx_packets %s " % counters['tx_packets'])
        accum.append("tx_packets %s " % counters['tx_packets'])

        self.log.info("New counters: %s", "".join(accum))

    def lvap_join(self, lvap):
        """Called when an LVAP joins."""

        name = "empower.primitives.lvapbincounter.lvapbincounter"
        app = self.get_service(name, sta=lvap.addr)
        app.add_callback("counters", self.counters_callback)

        self.counters[lvap.addr] = app


def launch(service_id, project_id, every=EVERY):
   return TutorialPrimitives(service_id=service_id,
                              project_id=project_id,
                              every=every)
```

Primitives are loaded using the `primitives()` method. This method has one mandatory parameter, i.e. the name of the primitive, followed by all the parameters required by the primitive itself passed by _name_. In this example, we are passing to the primitive the address of the station that just joined the network.

The `primitives()` method is idempotent, meaning that, if called with the same parameters, it will always return the same instance of the primitive. As a result, if the same station leaves and joins the network several times there will be only one instance of the `lvapbincounter` primitive.

The `lvapbincounter` primitive supports the `counters` callback. Apps that register to this callback using the `add_callback()` method will be notified every time a new measurement is available. Also the `add_callback()` is idempotent.

Give a look at [this](https://github.com/5g-empower/empower-runtime/blob/master/empower/tutorials/primitives/primitives.py) app for more examples about how to use primitives.

# List of primitives

The following table lists the 5G-EmPOWER Wi-Fi primitives.

Primitive|Callbacks|Description
------------ | ------------- | ------------
[***lvapbincounter***](#LVAPBinCounter) | `counters` | Monitor TX/RX packets/bytes to/from a given LVAP.
[***txpbincounter***](#TXPBinCounter) | `counters` | Monitor TX packets/bytes to a given address.
[***wifircstats***](#RCStats) | `stats`, `best_prob` | Monitor rate control statistics for a given LVAP.

## <a name="LVAPBinCounter"/> Primitive: lvapbincounter

The `lvapbincounter` primitive allows programmers to track the traffic exchanged by a certain LVAP and to use binning to aggregate such information by frame length (useful in wireless networks since short packets incur higher transmission overheads).

### Parameters

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
sta | The LVAP to be monitored. | True | - | EtherAddress
bins | The bins for the measurements (comma separated). | False | "8192" | String
every | The control loop period (in ms). | False | 2000 | UUID

### Callback: `counters`

**Description:** Called when new measurements are available

**Output:** a Python dictionary like this:

```python
{'rx_bytes': [2273528],
 'rx_bytes_per_second': [195.47539257829635],
 'rx_packets': [11451],
 'rx_packets_per_second': [1.499811196252913],
 'sta': EtherAddress('60:F4:45:D0:3B:FC'),
 'tx_bytes': [1855451],
 'tx_bytes_per_second': [213.97306399874893],
 'tx_packets': [7812],
 'tx_packets_per_second': [0.9998741308352754]}
```

## <a name="TXPBinCounter"/> Primitive: txpbincounter

The `txpbincounter` primitive allows programmers to track the traffic transmitted to a given address to use binning to aggregate such information by frame length. 

This primitive differs from `LVAPBinCounter` in that it allows to track traffic transmitted to addresses that are not LVAP. For example, it can be used to collect counters for broadcast and multicast addresses.

### Parameters

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
addr | The address to be monitored. | True | - | EtherAddress
bins | The bins for the measurements (comma separated). | False | "8192" | String
every | The control loop period (in ms). | False | 2000 | UUID

### Callback: `counters`

**Description:** Called when new measurements are available

**Output:** a Python dictionary like this:

```python
{'addr': EtherAddress('01-00-5E-00-00-C8'),
 'tx_bytes': [1855451],
 'tx_bytes_per_second': [213.97306399874893],
 'tx_packets': [7812],
 'tx_packets_per_second': [0.9998741308352754]}
```

## <a name="RCStats"/> Primitive: wifircstats

The `wifircstats` primitive allows programmers to track the rate control statistics of a given LVAP.

### Parameters

Parameter|Description|Mandatory|Default|Type
------------ | ------------- | ------------- | ------------ | ------------
service_id | The unique UUID of the application. | True | - | UUID
project_id | The project on which this app must be executed. | True | - | UUID
sta | The LVAP to be monitored. | True | - | EtherAddress
every | The control loop period (in ms). | False | 2000 | UUID

### Callback: `rates`

**Description:** Called when new measurements are available. Contains all the rate control table.

**Output:** a Python dictionary like this:

```python
{0: {'cur_prob': 0.0, 'prob': 28.2},
 1: {'cur_prob': 0.0, 'prob': 18.75},
 2: {'cur_prob': 0.0, 'prob': 14.061111111111112},
 3: {'cur_prob': 0.0, 'prob': 0.0},
 4: {'cur_prob': 0.0, 'prob': 9.655555555555555},
 5: {'cur_prob': 0.0, 'prob': 0.0},
 6: {'cur_prob': 0.0, 'prob': 21.31111111111111},
 7: {'cur_prob': 100.0, 'prob': 41.63333333333333},
 8: {'cur_prob': 100.0, 'prob': 35.544444444444444},
 9: {'cur_prob': 0.0, 'prob': 17.394444444444446},
 10: {'cur_prob': 0.0, 'prob': 9.183333333333334},
 11: {'cur_prob': 100.0, 'prob': 43.75},
 12: {'cur_prob': 0.0, 'prob': 4.394444444444445},
 13: {'cur_prob': 0.0, 'prob': 5.8},
 14: {'cur_prob': 100.0, 'prob': 36.611111111111114},
 15: {'cur_prob': 100.0, 'prob': 64.94444444444444}}
```

### Callback: `best_prob`

**Description:** Called when new measurements are available. Contains only the MCS with the best delivery probability.

**Output:** the MCS with the best delivery probability:

```python
15
```
