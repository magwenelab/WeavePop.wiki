### Execute WeavePop in SLURM

To run WeavePop in a cluster that uses SLURM, we created the execution profile
`config/slurm/config.yaml`. It sets the Snakemake `executor` option to `slurm`, 
to allow Snakemake to submit each rule of the workflow as a SLURM job, and it sets the 
resources for the jobs.   
When testing WeavePop in Linux systems different than Ubuntu, we found issues in the steps involving RepeatModeler 
and RepeatMasker, so we recommend using the Apptainer container `dfam/tetools` for this rules, 
instead of the Conda environment. 
To do this:
* Use the `workflow/envs/snakemake-apptainer.yaml` environment, which includes the installation of Apptainer.  
* In the execution profile use the Snakemake parameters to us the container. `use-apptainer: True` and `apptainer-args: "--bind $(pwd):$(pwd)"`.  
* In the configuration file set the parameter `repeats: use_container:` to `True`.

By default the test execution profile and configuration file come with the 
parameters to use the container.

When using the container, your project directory **must be inside `WeavePop/`**. 
And for the input files you **must not use symlinks that point to files outside of `WeavePop/`**.

Note that the container and the Conda environment use different versions of the software:
| Software | Conda environment | Apptainer container |
| :---- |----: | ----: |
RepeatModeler  | 2.0.1 | 2.0.6
RepeatMasker | 4.1.2 | 4.1.7-p1

## Steps to install and use WeavePop in SLURM

1) Install WeavePop.   
a) Install Conda  
b) Download this WeavePop repository and name the directory `WeavePop/`  
c) Install the `snakemake-apptainer` Conda environment by running:
```
mamba env create --file workflow/envs/snakemake-apptainer.yaml
```

2) Activate the snakemake environment.
```
conda activate snakemake-apptainer
```

3) Run the test dataset. You only need to do this the first time to allow Snakemake
to install the environments and to make sure everything works properly.
```
snakemake --profile test/config/slurm
```

4) Gather your starting files and put them in `WeavePop/`, which **must** be your working directory. [Input files](https://github.com/magwenelab/WeavePop/wiki/Input-files).   
```
cd /<path-to>/WeavePop/
```

5) Edit the workflow configuration `config/config.yaml`. [Configuration](https://github.com/magwenelab/WeavePop/wiki/Configuration)  

6) Edit the execution profile `config/slurm/config.yaml`. 
The SLURM execution profile has SLURM-specific parameters, like the `slurm_partition` and `slurm_account`. 
If you leave them blank, Snakemake will guess your partition and account, but you can also specify them.
The profile also comes with default values for `mem_mb_per_cpu`, `nodes`, `cpus_per_task` and `runtime`, which you can also edit.

7) Run WeavePop with your data.
```
snakemake --profile config/slurm
```

By default the configuration file being used is `config/config.yaml`, the output will be saved in `results/`, the logs of each step in `logs/`, and the general log of the complete run in `logs/weavepop.log`.  


When you find errors you should search for the log file of the rule that failed in the `logs/` directory. Additionally, with SLURM execution there will be another log file in `WeavePop/.snakemake/slurm_logs/` that might give you more information on the errors. For example, if it was an Out of Memory Kill, it would be there.