## Biogeochemical configuration

First, copy the `fabm.yaml` for you biogeochemical model into the GOTM setup directory.
Examples are provided at [`bgc-configs`](https://github.com/BoldingBruggeman/seamless-notebooks/tree/master/bgc-configs).

## Initial conditions

You can prescribe depth-varying initial conditions for biogeochemical variables. This must be done in the `gotm.yaml` file, section `fabm/input`. There you need to add an entry for every biogeochemical variable for which you want to prescribe an initial profile. Such a section looks like this:

```
    <VARIABLENAME>:​
      method: file​
      file: <PATH>​
      column: 1                     # column in the data file, optional, defaults to 1 
      scale_factor: <SCALE_FACTOR>  # scale factor to apply to data from file, optional​, defaults to 1.
      relax_tau: <RELAX_TAU>        # relaxation time scale in seconds, optional​, defaults to 1e15 for "no relaxation"
```

* `<VARIABLENAME>` is the name of the state variable in your biogeochemical model for which you want to prescribe initial conditions. `<PATH>` must be set to the file with the initial profile(s).
* `<SCALE_FACTOR>` is the factor with whihc the profiles in the data file need to be multiplied to arrive at the units used by the model. For instance, if observations are in mmol carbon but the model uses mg carbon, you will put a value of 12 (approximately) for `<SCALE_FACTOR>`. If the units of the data file and the model happen to match, use a `<SCALE_FACTOR>` of 1. 
* `<RELAX_TAU>` is the time scale for nudging model results: a source term `(y_obs - y) / <RELAX_TAU>` will be added to the variable (use a value of 1e15 for `<RELAX_TAU` to disable nudging)

For the spin-up simulation, we recommend using nudging on an annual time scale (`<RELAX_TAU>` = 3.15e7).

You should apply similar relaxation to temperature and salinity: `temperature/relax/tau` and `salinity/relax/tau` in `gotm.yaml`.

## Additional settings

* Make sure FABM is active: in `gotm.yaml`, set `fabm/use` to `true`.
* Check the model time step (`time/dt` in `gotm.yaml`): a typical value to use for biogeochemistry is 600 s (whereas a physics-only simulation may use 1800 s)
* Allow GOTM to repair (clip) the model state if values go out of bounds: set `fabm/repair_state` in `gotm.yaml` to `true`.
* Make sure all model outputs of interest are saved. The easiest way to achieve this is by making sure there is one entry (file) in the `output` section of `gotm.yaml` that includes all variables. That means it has `- source: /*` listed under `variables`.

## Using restarts

GOTM will always write out the final state of the model at the end of a simulation to a file `restart.nc`.

You can optionally start GOTM from this saved state by setting `restart/load` to `true` in `gotm.yaml`. In this case, the information under `fabm/input` will not be used to initialize biogeochemical variables; the restart takes priority. However, any nudging settings (`relax_tau` < 1e15) will still be respected. If you want a free-running biogeochemical simulation after loading the restart, i.e., without relaxing biogeochemistry towards observations, you should comment out any `relax_tau` lines under `fabm/input`.