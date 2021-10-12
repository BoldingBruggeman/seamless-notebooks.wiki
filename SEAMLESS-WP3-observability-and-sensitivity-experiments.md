# Observability experiments

*Note:* this describes the parsac workflow *after* the xml file with perturbed variables and targeted outputs has been prepared. It does not go into how these are formulated - for that, see [Indicators](Indicators) and [Observation Sets](Observation-sets), as well as examples under [`parsac/BATS-ERSEM`](https://github.com/BoldingBruggeman/seamless-notebooks/tree/master/parsac/BATS-ERSEM). The examples below use [the northsea xml configuration](https://github.com/BoldingBruggeman/seamless-notebooks/blob/master/parsac/northsea_observability.xml) as example - replace this (and the corresponding pickle name) with your own.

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

You can change the SLURM settings - notably the maximum run time (`--time`) and the number of nodes (`--nodes`) - by editing [the first lines in the script](https://github.com/BoldingBruggeman/seamless-notebooks/blob/76da305641f481c0a45fcbf80cbd1c0a9ec86e07/parsac/run_observability.sbatch#L2-L10). `--cpus-per-task` *must* match the total number of cores available on a single node; that is 48 on G100, but can differ on other clusters.

## Visualize the sensitivity of a model output in time and space

You can visually investigate spread across the ensemble with the `analyze_observability.py` in the `parsac` directory:

```
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE>
python analyze_observability.py northsea_observability.pickle result.nc <VARIABLE> --depth 0
```

The first line in the above generates a Hovmöller plot of the coefficient of variation across the ensemble.
The second line shows a time series of the spread across the ensemble (minimum, 25th percentile, median, 75th percentile, maximum) at a particular depth. Here that is the surface (`--depth 0`) - change as appropriate.

Note that the result file (`result.nc` in the above example) *must* be the relative path to a NetCDF output in the GOTM setup directory. The script will itself prepend the full path of the ensemble members' own individual directories when reading data.

## Analyze: obtain sensitivity metrics

To obtain sensitivity metrics per target that can be compared between models:

```
parsac sensitivity analyze northsea_observability.pickle cv
```

The metric we use here (method `cv`) is the coefficient of variation of output [indicators], divided by coefficient of variation of input [observable]. A value above 1 indicates the response in the indicator is greater that the original perturbation (the signal is amplified); a value below 1 indicates the indicator response is smaller than the perturbation (the signal is dampened).

# Sensitivity experiments

## Generate a list of parameters to perturb

The script `parsac/extract_parameters.py` can extract all (numeric) parameters from a fabm.yaml file and convert those to xml. This xml can then be inserted in the `<parameters>...</parameters>` section in the parsac xml configuration file. The script takes two arguments:
* the path to your fabm.yaml file (default configurations are provided at [`bgc-configs`](https://github.com/BoldingBruggeman/seamless-notebooks/tree/master/bgc-configs))
* [optional] a `--scale` argument specifying how much to perturb the parameters. It defaults to 0.3, which means the minimum and maximum of each parameter will be set to 0.7 and 1.3 times the original value (-30%, +30%), respectively.

The script will automatically generate xml for all real-valued parameters. For integer-valued parameters, it will generate equivalent but commented-out lines. That is because in most cases, these parameters *only* take integer values (e.g., if they are switches, or specify a method to use); perturbing such parameters with a percentage makes no sense. However, it may be that the parameter in question *does* take real values, but was set by the user to an integer value. For such cases, you can manually remove the comment markers `<!--` and `-->`.

## Sampling

We investigate the sensitivity of both [indicators](Indicators) and [observables](Observation-sets) to all model parameters simultaneously. For each ensemble member, the value of every parameter is drawn at random from a univariate distribution. We use an ensemble size of 30 times the number of parameters. To achieve this, we call parsac like this.

```
parsac sensitivity sample random northsea_sensitivity.xml northsea_sensitivity.pickle --dir /g100_work/tra21_seamless/<MODEL>/<EXP> random <N>
```

where `<N>` is 30 times the number of free parameters (those listed in the `<parameters>...</parameters>` section in the parsac xml configuration file). As in the [observability experiments](#sampling), you can either save the entire ensemble by specifying `--dir ...` (as above), or allow parsac to process one simulation at a time and only save the values of the targets by omitting `--dir`. The latter may be preferable if the generation of directories for the entire ensemble takes a lot of time and/or if the storage requirements are excessive.