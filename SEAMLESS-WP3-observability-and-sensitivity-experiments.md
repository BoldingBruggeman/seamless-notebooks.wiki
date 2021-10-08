# Observability experiments

Sampling: random from univariate distribution with ensemble size 100:

```
parsac sensitivity sample random northsea_observability.xml northsea_observability.pickle --dir /g100_work/tra21_seamless/<MODEL>/<EXP> random 100
```

For `<MODEL>` we recommend the name of the biogeochemical model (ERGOM, ERSEM, BFM, ECOSMO, PISCES). `EXP>` is the name of the experiment, for instance, to indicate which observable was perturbed (OBS1, OBS2, etc.)

Run GOTM in parallel:

```
sbatch run_observability.sbatch
```

Investigate spread across the ensemble with the `analyze_observability.py` in the `parsac` directory:

```
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE>            # for a Hovmuller plot (time/depth) of the cv
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE> --depth 0  # for a timeseries of spread at depth 0 m
```

Analysis:

```
parsac sensitivity analyze northsea_observability.pickle cv
```

The metric we use here (method `cv`) is the coefficient of variation of output [indicators], divided by coefficient of variation of input [observable].