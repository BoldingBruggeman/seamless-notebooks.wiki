# Observability experiments

Sampling: random from univariate distribution with ensemble size 100:

```
parsac sensitivity sample random northsea_observability.xml northsea_observability.pickle --dir /g100_work/tra21_seamless/<MODEL>/<EXP> random 100
```

Thge `--dir` switch above makes parsac generate a separate setup directory for every ensemble member, which takes time and disk space, but ensures the full model results for the ensemble will remain available for analysis afterwards. For `<MODEL>` we recommend the name of the biogeochemical model (ERGOM, ERSEM, BFM, ECOSMO, PISCES). `<EXP>` is the name of the experiment, for instance, to indicate which observable was perturbed (e.g. `OC` for "ocean colour").

Now run GOTM in parallel:

```
sbatch run_observability.sbatch
```

You can visually investigate spread across the ensemble with the `analyze_observability.py` in the `parsac` directory:

```
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE>            # for a Hovmuller plot (time/depth) of the cv
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE> --depth 0  # for a timeseries of spread at depth 0 m
```

To obtain sensitivity metrics per target that can be compared between models:

```
parsac sensitivity analyze northsea_observability.pickle cv
```

The metric we use here (method `cv`) is the coefficient of variation of output [indicators], divided by coefficient of variation of input [observable]. A value above 1 indicates the response in the indicator is greater that the original perturbation (the signal is amplified); a value below 1 indicates the indicator response is smaller than the perturbation (the signal is dampened).