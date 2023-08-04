# `wf-shell` configuration: overview

As well as `wayfire` itself, all components of `wf-shell` uses the same file format for configuration. See [wayfire wiki](https://github.com/WayfireWM/wayfire/wiki/Configuration#overview) for more information. Each component of `wf-shell` searches for a config file in the following locations, in this order:
1. file specified by `-c`/`--config` option
2. `$XDG_HOME_CONFIG/wf-shell.ini`
3. `$HOME/.config/wf-shell.ini`

[`wcm`](https://github.com/WayfireWM/wcm) also provides GUI to configure wf-shell. 