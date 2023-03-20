# Parameters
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
| `Automator` | String | `""` | A file name of a coreemu-lab automator pattern. Leave empty if you don't want to use that feature. The file is expected inside the current working directory. |

# Example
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