netlab uses groups of nodes instead of defining single devices. This helps you to quickly generate configurations for larger networks without the need to copy & paste the same line for multiple nodes and assigning them to networks manually.

# Parameters
Every node groups needs these parameters:
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `Prefix`  | String | **required** | Prefix of the node group, passed to output generators. Individual devices will have an increasing number appended. If the node group's `Prefix` is `a`, then the devices will be named `a1`, `a2`, ... |
| `NoNodes` | Int | `1` | Number of individual nodes in this group. |
| `NodesType` | String | `PC` | The type of the nodes. Possible values are `Router` and `PC`. |
| `Networks` | Array of Strings | `[]` | Names of the networks the nodes should be attached to. |
| `MovementModel` | String | `Static`| Model of the movement. Possible values are (case-insensitive): `Static`, `RandomWaypoint`. <!-- , `SWIM`, `SLAW`, `SMOOTH`. --> |
| `Position.X`, `Position.Y` | Int | *automatically generated* | The coordinates of node group. In CORE/coreemu-lab, all nodes of that group will be placed at this specific position. In The ONE, the position is used as `clusterCenter`. |

## `RandomWaypoint`
If you use `RandomWaypoint` as a movement model, these parameters can also be specified. Please note that these parameters are only applied to CORE/coreemu-lab, The ONE uses its own Random Waypoint implementation.
| parameter | type | default | role |
| --------- | ---- | ------- | ---- |
| `MinSpeed` | Int | `1` | Minimum speed of movement. |
| `MaxSpeed` | Int | `5` | Maximum speed of movement. |
| `MaxPause` | Int | `3600` | Maximum pause between movements of one node. |

<!--- This is preparation for when bonnmotion_additional_movement_patterns is merged.
## `SMOOTH`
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

## `SLAW`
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

## `SWIM`
If you use `SWIM` (SWIM: Small World In Motion) as a movement model, these parameters can also be specified.
| parameter | type | default |
| --------- | ---- | ------- |
| `Radius` | Float | `0.2` |
| `CellDistanceWeight` | Float | `0.5` |
| `NodeSpeedMultiplier` | Float | `1.5` |
| `WaitingTimeExponent` | Float | `1.55` |
| `WaitingTimeUpperBound` | Float | `100.0` |
-->

# Example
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
