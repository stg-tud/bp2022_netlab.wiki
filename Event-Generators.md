Event generators are completely optional and used in The ONE only.

# Parameters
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

# Example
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