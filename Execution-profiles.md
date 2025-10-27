
To run the workflow, there are some mandatory command-line options and a lot of optional ones. To make sure you are setting the command-line options correctly and to keep track of them, we recommend to specify them in the execution profile `config/default/config.yaml` file for local execution, or in `config/slurm/config.yaml` for SLURM execution. See the [Snakemake documentation](https://snakemake.readthedocs.io/en/stable/executing/cli.html#profiles) for more information.

An option that would be `--cores 8` in the command line, has the syntax `cores: 8` in the execution profile YAML file.

The mandatory options are:  
* `cores: <n>` or `--cores <n>` to specify the number of cores to use.  
* `use-conda: True` or `--use-conda` to use the Conda environments.  

Some other useful options:

* `keep-going: True` or `--keep-going` to run everything that can run (i.e. don't stop running the rest after a step fails).  
* `rerun-incomplete: True` or `--rerun-incomplete` if you are running for the second time after a failed run.  
* `printshellcmds: True` or `--p` to print the shell commands executed by each rule.  
* `dry-run: True` or `--n` to print which rules would run, but not running them. 
* `configfile: <path>` or `--configfile <path>` to specify a config file different than the default `config/config.yaml`.

To use the execution profiles run the workflow as:
```
snakemake --profile config/default`
```
To set the options in the command line run the workflow as:
```
snakemake --cores <n> --use-conda --configfile config/config.yaml --p --n
```
