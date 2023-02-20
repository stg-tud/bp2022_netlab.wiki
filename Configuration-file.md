This page's aim is to make you familiar with the syntax used for creating your experiment in netlab. For information on how to install or build netlab or how to contribute, please refer to our [README.md](https://github.com/stg-tud/bp2022_netlab/blob/main/README.md) instead.

netlab is here to make your life a lot easier. Thus we tried to keep creating new experiments as simple and intuitive as possible. With that in mind, some specialized parameters might be missing in our syntax – feel free to give us feedback or open an issue if you think they should be added.

# Structure
The file used for loading your experiment has to follow [TOML syntax](https://toml.io/en/). Generally speaking, it is divided in these parts:
1. general experiment info (such as name, run time, etc.)
2. networks
3. node groups
4. event generators

## General experiment info

| parameter | type | role |
| --------- | ---- | ---- |
| `Name`    | String | Name of the experiment. Used for output folder and passed to output generators such as CORE or The ONE. |
| `Runs`    | Number | Number of runs. Not yet implemented, so it can be ignored. |
| `Targets` | Array of Strings | Target formats to generate configurations for. Possible values are (case-insensitive): `CORE`, `coreemu-lab` and `The ONE`. |
| `RandomSeed` | Number | Seed to use for the experiment's random values. Will also be passed to all output generators such as BonnMotion, CORE and The ONE. If not specified, a seed will be generated. |
| `Duration` | Number | Run time of the experiment in seconds. |
| `Warmup` | Number | Warm up time of the experiment in seconds. |
| `WorldSize.Height` | Number | Height of the experiment world in pixels. |
| `WorldSize.Width` | Number | Width of the experiment world in pixels. |

For example:
```TOML
Name = 'Testing Experiment'
Runs = 5
Targets = ['Core', 'The One']
RandomSeed = 1673916419715
Duration = 43
Warmup = 5

[WorldSize]
Height = 170
Width = 240
```

## Networks
Multiple networks can be specified using [TOML's array of tables syntax](https://toml.io/en/v1.0.0#array-of-tables). Every network needs these parameters:
| parameter | type | role |
| --------- | ---- | ---- |
| `Name`    | String | Name of the network, passed to output generators. |
| `Type`    | String | Type of the network. Possible values are: `wireless_lan`, `wireless`, `emane`, `hub` and `switch`. |

Networks of the type `wireless_lan` can also have these parameters. If they are missing, default values are applied.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Bandwidth` | Number | 54000000 | Bandwidth of the Wireless-LAN in bps. |
| `Range` | Number | 275 | Range of the Wireless-LAN in pixels. |
| `Jitter` | Number | 0 | Transmission jitter of the Wireless-LAN in usec. |
| `Delay` | Number | 5000 | Transmission delay of the Wireless-LAN in usec. |
| `Loss` | Number | 0.0 | Loss of the Wireless-LAN in %. |
| `Promiscuous` | Bool | False | Promiscuous mode for the Wireless-LAN. |

Networks of the type `wireless` can also have these parameters. If they are missing, default values are applied. **Please note:** Networks of the type `wireless` were added in CORE version 9.0.0 while coreemu-lab uses CORE version 7.0.0. Experiments with `wireless` networks will therefore not work with coreemu-lab.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Bandwidth` | Number | 54000000 | Bandwidth of the Wireless in bps. |
| `Range` | Number | 400 | Range of the Wireless in pixels. |
| `Delay` | Number | 5000 | Transmission delay of the Wireless in usec. |
| `LossInitial` | Number | 0.0 | Initial loss of the Wireless in %. |
| `LossFactor` | Number | 1.0 | Loss factor of the Wireless. |
| `LossStartRange` | Number | 0.0 | Starting range of loss of the Wireless in pixels. |
| `Jitter` | Number | 0 | Transmission jitter of the Wireless in usec. |
| `Movement` | Bool | False | Whether movement is enabled for the Wireless. |

For example:
```TOML
[[Networks]]
Name = 'switched_network'
Type = 'switch'

[[Networks]]
Name = 'university_wifi'
Type = 'wireless_lan'
Bandwidth = 17
Range = 275
Jitter = 0
Delay = 5000
Loss = 0.0
Promiscuous = true

[[Networks]]
Name = 'network_using_hub'
Type = 'hub'

[[Networks]]
Name = 'emane_network'
Type = 'emane'

[[Networks]]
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
| parameter | type | role |
| --------- | ---- | ---- |
| `Prefix`  | String | Prefix of the node group, passed to output generators. Individual devices will have an increasing number appended. If the node group's `Prefix` is `a`, then the devices will be named `a1`, `a2`, ... |
| `NoNodes` | Number | Number of individual nodes in this group. |
| `NodesType` | String | The type of the nodes. Possible values are `Router` and `PC`. |
| `Networks` | Array of Strings | Names of the networks the nodes should be attached to. |

Also, every node group can have a movement model if the nodes should move. You can use [TOML's table syntax](https://toml.io/en/v1.0.0#table) to specify its parameters. Movements and/or positions are generated automatically, e. g. by BonnMotion.
| parameter | type | role |
| --------- | ---- | ---- |
| `NodeGroups.MovementModel.Model` | String | Model of the movement. Possible values are: `Static` or `RandomWaypoint`. More will be implemented soon. |

If you use `RandomWaypoint` as a movement model, these parameters can also be specified.
| parameter | type | role |
| `NodeGroups.MovementModel.MinSpeed` | Number | Minimum speed of movement. |
| `NodeGroups.MovementModel.MaxSpeed` | Number | Maximum speed of movement. |
| `NodeGroups.MovementModel.MaxPause` | Number | Maximum pause between movements of one node. |


For example:
```TOML
[[NodeGroups]]
Prefix = 'a'
NoNodes = 7
NodesType = 'Router'
Networks = ['university_wifi']

[NodeGroups.MovementModel]
Model = 'Static'


[[NodeGroups]]
Prefix = 'b'
NoNodes = 9
NodesType = 'PC'
Networks = ['university_wifi', 'wireless']

[NodeGroups.MovementModel]
Model = 'RandomWaypoint'
MinSpeed = 1
MaxSpeed = 2
MaxPause = 17
```

## Event generators (optional, The ONE only)
You can also define event generators that generate events within an The ONE experiment. Every event generator needs these parameters:
| parameter | type | role |
| --------- | ---- | ---- |
| `Name`  | String | Type of the event generator. Possible values are: `MessageEventGenerator` and `MessageBurstGenerator`. |
| `Prefix` | String | Prefix of the event generator. |
| `Intervall.From` | String | Minimum interval of the event generator. |
| `Intervall.To` | String | Maximum interval of the event generator. |
| `Size.From` | String | Minimum size of the event generator. |
| `Size.To` | String | Maximum size of the event generator. |
| `Hosts.From` | String | Minimum hosts of the event generator. |
| `Hosts.To` | String | Maximum hosts of the event generator. |
| `ToHosts.From` | String | Minimum toHosts of the event generator. |
| `ToHosts.To` | String | Maximum toHosts of the event generator. |

For example:
```TOML
[[EventGenerators]]
Name = 'MessageBurstGenerator'
Prefix = 'M'

[EventGenerators.Interval]
From = 25
To = 35

[EventGenerators.Size]
From = 80
To = 120

[EventGenerators.Hosts]
From = 5
To = 15

[EventGenerators.ToHosts]
From = 16
To = 17
```

# Example configuration
```TOML
# General info

Name = 'Testing Experiment'
Runs = 5
Targets = ['Core', 'The One']
RandomSeed = 1673916419715
Duration = 123456
Warmup = 5

[WorldSize]
Height = 170
Width = 240

# Networks

[[Networks]]
Name = 'wireless_lan'
Type = 'wireless_lan'
Bandwidth = 54000000
Range = 275
Jitter = 0
Delay = 5000
Loss = 0.0
Promiscuous = false

[[Networks]]
Name = 'switch'
Type = 'switch'

[[Networks]]
Name = 'changed_wifi'
Type = 'wireless_lan'
Bandwidth = 17
Range = 275
Jitter = 0
Delay = 5000
Loss = 0.0
Promiscuous = true

[[Networks]]
Name = 'hub'
Type = 'hub'

[[Networks]]
Name = 'emane'
Type = 'emane'

[[Networks]]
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

# Node Groups

[[NodeGroups]]
Prefix = 'a'
NoNodes = 1
NodesType = 'Router'
Networks = ['wireless_lan']

[[NodeGroups]]
Prefix = 'b'
NoNodes = 2
NodesType = 'Router'
Networks = ['wireless_lan', 'switch']

[[NodeGroups]]
Prefix = 'c'
NoNodes = 3
NodesType = 'Router'
Networks = ['switch']

[NodeGroups.MovementModel]
Model = 'Static'

[[NodeGroups]]
Prefix = 'd'
NoNodes = 4
NodesType = 'Router'
Networks = ['changed_wifi']

[NodeGroups.MovementModel]
Model = 'RandomWaypoint'

[[NodeGroups]]
Prefix = 'e'
NoNodes = 5
NodesType = 'PC'
Networks = ['hub']

[NodeGroups.MovementModel]
Model = 'Static'

[[NodeGroups]]
Prefix = 'f'
NoNodes = 6
NodesType = 'Router'
Networks = ['emane']

[NodeGroups.MovementModel]
Model = 'RandomWaypoint'
MinSpeed = 1
MaxSpeed = 2
MaxPause = 17

[[NodeGroups]]
Prefix = 'g'
NoNodes = 7

[NodeGroups.MovementModel]
Model = 'RandomWaypoint'
MinSpeed = 123
MaxSpeed = 456
MaxPause = 0

# Event generators

[[EventGenerators]]
Name = 'MessageEventGenerator'
Prefix = 'M'

[EventGenerators.Interval]
From = 25
To = 35

[EventGenerators.Size]
From = 80
To = 120

[EventGenerators.Hosts]
From = 5
To = 15

[EventGenerators.ToHosts]
From = 16
To = 17

[[EventGenerators]]
Name = 'MessageBurstGenerator'
Prefix = 'M'

[EventGenerators.Interval]
From = 25
To = 35

[EventGenerators.Size]
From = 80
To = 120

[EventGenerators.Hosts]
From = 5
To = 15

[EventGenerators.ToHosts]
From = 16
To = 17
```