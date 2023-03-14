This page's aim is to make you familiar with the syntax used for creating your experiment in netlab. For information on how to install or build netlab or how to contribute, please refer to our [README.md](https://github.com/stg-tud/bp2022_netlab/blob/main/README.md) instead.

netlab is here to make your life a lot easier. Thus we tried to keep creating new experiments as simple and intuitive as possible. With that in mind, some specialized parameters might be missing in our syntax – feel free to give us feedback or open an issue if you think they should be added.

# Structure
The file used for loading your experiment has to follow [TOML syntax](https://toml.io/en/). Generally speaking, it is divided in these parts:
1. general experiment info (such as name, run time, etc.)
2. networks
3. node groups
4. event generators

All keys are case-insensitive. Therefore, e.g. `Name = "Test"` and `name = "Test"` have the same effect.

## General experiment info

| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Name`    | String | `Experiment` | Name of the experiment. Used for output folder and passed to output generators such as CORE or The ONE. |
| `Runs`    | Int | `1` | Number of runs. Not yet implemented, so it can be ignored. |
| `Targets` | Array of Strings | – | Target formats to generate configurations for. Possible values are (case-insensitive): `CORE`, `coreemu-lab` and `The ONE`. `BonnMotion` will automatically be selected depending on the movement models used for node groups. |
| `RandomSeed` | Int | – | Seed to use for the experiment's random values. Will also be passed to all output generators such as BonnMotion, CORE and The ONE. If not specified, a seed will be generated. |
| `Duration` | UInt | **required** | Run time of the experiment in seconds. |
| `Warmup` | UInt | `0` | Warm up time of the experiment in seconds. |
| `WorldSize.Height` | UInt | `750` | Height of the experiment world in pixels. |
| `WorldSize.Width` | UInt | `1000` | Width of the experiment world in pixels. |

For example:
```TOML
Name = 'Testing Experiment'
Runs = 5
Targets = ['Core', 'The One']
RandomSeed = 1673916419715
Duration = 43
Warmup = 5

WorldSize.Height = 170
WorldSize.Width = 240
```

## Networks
Multiple networks can be specified using [TOML's array of tables syntax](https://toml.io/en/v1.0.0#array-of-tables). Every network needs these parameters:
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Name`    | String | **required** | Name of the network, passed to output generators. |
| `Type`    | String | `WirelessLAN` | Type of the network. Possible values are: `wireless_lan`, `wireless`, `emane`, `hub` and `switch`. |

Networks of the type `wireless_lan` can also have these parameters. If they are missing, default values are applied.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Bandwidth` | Int | 54000000 | Bandwidth of the Wireless-LAN in bps. |
| `Range` | Int | 400 | Range of the Wireless-LAN in pixels. |
| `Jitter` | Int | 0 | Transmission jitter of the Wireless-LAN in usec. |
| `Delay` | Int | 5000 | Transmission delay of the Wireless-LAN in usec. |
| `Loss` | Float | 0.0 | Loss of the Wireless-LAN in %. |
| `Promiscuous` | Bool | False | Promiscuous mode for the Wireless-LAN. |

Networks of the type `wireless` can also have these parameters. If they are missing, default values are applied. **Please note:** Networks of the type `wireless` were added in CORE version 9.0.0 while coreemu-lab uses CORE version 7.0.0. Experiments with `wireless` networks will therefore not work with coreemu-lab.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Bandwidth` | Int | `54000000` | Bandwidth of the Wireless in bps. |
| `Range` | Int | `400` | Range of the Wireless in pixels. |
| `Delay` | Int | `5000` | Transmission delay of the Wireless in usec. |
| `LossInitial` | Float | `0.0` | Initial loss of the Wireless in %. |
| `LossFactor` | Float | `1.0` | Loss factor of the Wireless. |
| `LossStartRange` | Float | `0.0` | Starting range of loss of the Wireless in pixels. |
| `Jitter` | Int | `0` | Transmission jitter of the Wireless in usec. |
| `Movement` | Bool | `true` | Whether movement is enabled for the Wireless. |

For example:
```TOML
[[Network]]
Name = 'switched_network'
Type = 'switch'

[[Network]]
Name = 'university_wifi'
Type = 'wireless_lan'
Bandwidth = 17
Range = 275
Jitter = 0
Delay = 5000
Loss = 0.0
Promiscuous = true

[[Network]]
Name = 'network_using_hub'
Type = 'hub'

[[Network]]
Name = 'emane_network'
Type = 'emane'

[[Network]]
Name = 'wireless'
Type = 'wireless'
Movement = true
Bandwidth = 54000000
Range = 400
Jitter = 0
Delay = 5000
LossInitial = 0.0
LossFactor = 1.0
LossStartRange = 300.0
```

## Node groups
netlab uses groups of nodes instead of defining single devices. This helps you to quickly generate configurations for larger networks without the need to copy & paste the same line for multiple nodes and assigning them to networks manually.

Every node groups needs these parameters:
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Prefix`  | String | **required** | Prefix of the node group, passed to output generators. Individual devices will have an increasing number appended. If the node group's `Prefix` is `a`, then the devices will be named `a1`, `a2`, ... |
| `NoNodes` | Int | `1` | Number of individual nodes in this group. |
| `NodesType` | String | `PC` | The type of the nodes. Possible values are `Router` and `PC`. |
| `Networks` | Array of Strings | `[]` | Names of the networks the nodes should be attached to. |
| `MovementModel` | String | `Static`| Model of the movement. Possible values are (case-insensitive): `Static`, `RandomWaypoint`, `SWIM`, `SLAW`, `SMOOTH`. |

If you use `RandomWaypoint` as a movement model, these parameters can also be specified.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `MinSpeed` | Int | `1` | Minimum speed of movement. |
| `MaxSpeed` | Int | `5` | Maximum speed of movement. |
| `MaxPause` | Int | `3600` | Maximum pause between movements of one node. |

If you use `SMOOTH` as a movement model, these parameters can also be specified.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Range` | Int | `100` | Transmission range of mobile nodes. |
| `Clusters` | Int | `40` | Total number of clusters in the network. |
| `Alpha` | Float | `1.45` | Alpha value for the flight distribution. |
| `MinFlight` | Int | `1` | Minimum value for the flight distribution. |
| `MaxFlight` | Int | `14000` | Maximum value for the flight distribution. |
| `Beta` | Float | `1.5` | Beta value for the pause-time distribution. |
| `MinPause` | Int | `10` | Minimum value for the pause-time distribution. |
| `MaxPause` | Int | `3600` | Maximum value for the pause-time distribution. |

If you use `SLAW` (SLAW: Self-similar Least Action Walk) as a movement model, these parameters can also be specified.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `NumberOfWaypoints` | Int | `500` | Number of waypoints to generate during initialization. |
| `MinPause` | Int | `10` | Minimum pause time in seconds. |
| `MaxPause` | Int | `3600` | Maximum pause time in seconds. |
| `LevyExponent` | Float | `1.0` | Levy exponent for pause time. |
| `HurstParameter` | Float | `0.75` | Hurst parameter of self-similarity of waypoints. |
| `DistanceWeight` | Float | `3.0` | Distance weight used by LATP algorithm. |
| `ClusteringRange` | Float | `50.0` | Clustering range in meters. |
| `ClusterRatio` | Int | `3` | Cluster ratio as divisor (ratio is then 1/divisor). |
| `WaypointRatio` | Int | `5` | Waypoint ratio as divisor (ratio is then 1/divisor). |

If you use `SWIM` (SWIM: Small World In Motion) as a movement model, these parameters can also be specified.
| parameter | type | default |
| --------- | ---- | ------- |
| `Radius` | Float | `0.2` |
| `CellDistanceWeight` | Float | `0.5` |
| `NodeSpeedMultiplier` | Float | `1.5` |
| `WaitingTimeExponent` | Float | `1.55` |
| `WaitingTimeUpperBound` | Float | `100.0` |


For example:
```TOML
[[NodeGroup]]
Prefix = 'a'
NoNodes = 7
NodesType = 'Router'
Networks = ['university_wifi']
Model = 'Static'


[[NodeGroup]]
Prefix = 'b'
NoNodes = 9
NodesType = 'PC'
Networks = ['university_wifi', 'wireless']
Model = 'RandomWaypoint'
MinSpeed = 1
MaxSpeed = 2
MaxPause = 17
```

## Event generators (optional, The ONE only)
You can also define event generators that generate events within an The ONE experiment. Every event generator needs these parameters:
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Name`  | String | **required** | Name of the event generator |
| `Type`  | String | `Message Burst Generator` | Type of the event generator. Possible values are (case-insensitive): `MessageEventGenerator` and `MessageBurstGenerator`. |
| `Prefix` | String | same as `Name` | Prefix of the event generator. |
| `Intervall.From` | Int | `25` | Minimum interval of the event generator. |
| `Intervall.To` | Int | `35` | Maximum interval of the event generator. |
| `Size.From` | Int | `80` | Minimum size of the event generator. |
| `Size.To` | Int | `120` | Maximum size of the event generator. |
| `Hosts.From` | Int | `5` | Minimum hosts of the event generator. |
| `Hosts.To` | Int | `15` | Maximum hosts of the event generator. |
| `ToHosts.From` | Int | `16` | Minimum toHosts of the event generator. |
| `ToHosts.To` | Int | `17` | Maximum toHosts of the event generator. |

For example:
```TOML
[[EventGenerator]]
Name = 'MessageBurstGenerator'
Prefix = 'M'
Interval.From = 25
Interval.To = 35
Size.From = 80
Size.To = 120
Hosts.From = 5
Hosts.To = 15
ToHosts.From = 16
ToHosts.To = 17
```