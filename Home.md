# Welcome to netlab!

This page's aim is to make you familiar with the syntax used for creating your experiment in netlab. For information on how to **install** netlab, please see our [README.md](https://github.com/stg-tud/bp2022_netlab/blob/main/README.md). If you want to **contribute**, please have a look at [CONTRIBUTING.md](https://github.com/stg-tud/bp2022_netlab/blob/main/CONTRIBUTING.md) for information on how to do that and how the code is structured.

netlab is here to make your life a lot easier. Thus we tried to keep creating new experiments as simple and intuitive as possible. With that in mind, some specialized parameters might be missing in our syntax – feel free to give us feedback or open an issue or PR if you think they should be added.

## Structure
The file used for loading your experiment has to follow [TOML syntax](https://toml.io/en/). Generally speaking, it is divided in these parts. To keep the documentation compact, they all have their own sub-pages with detailed explaination and examples.
1. [general experiment info](General-experiment-info) (such as name, run time, etc.)
2. [networks](Networks)
3. [node groups](Node-Groups)
4. [event generators](Event-Generators)

All keys are case-insensitive. Therefore, e.g. `Name = "Test"` and `name = "Test"` have the same effect. Wherever you do not specify a value, the default value is applied. If you enable debug logging (by adding the `-d` flag) you can see, which fields are concerned.

## Examples
You can find some examples from minimal to exceedingly complex in the [examples](https://github.com/stg-tud/bp2022_netlab/tree/documentation/examples) folder.