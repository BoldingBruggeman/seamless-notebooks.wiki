*Note:* this document describes the parsac workflow *after* the xml file with perturbed variables and targeted outputs has been prepared. It does not go into how these are formulated. The examples below use the northsea xml configuration as example - replace this (and the corresponding pickle name) with your own.

# Observability experiments

## Sampling

We investigate one "observable variable" at a time. For each ensemble member, the value of this variable is drawn at random from a univariate distribution. We use an ensemble size of 100. To achieve this, we call parsac like this.

```
parsac sensitivity sample random northsea_observability.xml northsea_observability.pickle --dir /g100_work/tra21_seamless/<MODEL>/<EXP> random 100
```

The `--dir` switch above makes parsac generate a separate setup directory for every ensemble member, which takes time and disk space, but ensures the full model results for the ensemble will remain available for analysis afterwards. For `<MODEL>` we recommend the name of the biogeochemical model (ERGOM, ERSEM, BFM, ECOSMO, PISCES). `<EXP>` is the name of the experiment, for instance, to indicate which observable was perturbed (e.g. `OC` for "ocean colour"). Note that:

* If you ran the above command without `--dir ...`, parsac will compute the target metrics (`targets` section in the xml file) from each GOTM result. Then it will discard those results - only the target values are saved!
* If you do use `--dir`, you will have to add the argument `--model` when calling "parsac run". That's done inside the `run_observability.sbatch` job submission script.

## Run

Now run GOTM in parallel:

```
sbatch run_observability.sbatch
```

You can change the SLURM settings - notably the maximum run time and the number of nodes - by editing the first lines in the script.

## Visualize the sensitivity of a model output in time and space

You can visually investigate spread across the ensemble with the `analyze_observability.py` in the `parsac` directory:

```
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE>            # for a Hovmuller plot (time/depth) of the cv
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE> --depth 0  # for a timeseries of spread at depth 0 m
```

The first line in the above generates a Hovmuller plot of the coefficient of variation across the ensemble.
The second line shows a time series of the spread across the ensemble at a particular depth. Here that is the surface (`--depth 0`) - change as appropriate.

## Analyze: obtain sensitivity metrics

To obtain sensitivity metrics per target that can be compared between models:

```
parsac sensitivity analyze northsea_observability.pickle cv
```

The metric we use here (method `cv`) is the coefficient of variation of output [indicators], divided by coefficient of variation of input [observable]. A value above 1 indicates the response in the indicator is greater that the original perturbation (the signal is amplified); a value below 1 indicates the indicator response is smaller than the perturbation (the signal is dampened).