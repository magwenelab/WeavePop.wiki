### Steps to use WeavePop
This is a basic scenario with just one dataset in a local machine.  
To run it in a SLURM cluster, see [SLURM Execution](https://github.com/magwenelab/WeavePop/wiki/SLURM-Execution).  
To use it for multiple projects see [Working with multiple projects and runs](https://github.com/magwenelab/DiversityPipeline/wiki/Working-with-multiple-projects-and-runs).

1) Install WeavePop. [Installation](https://github.com/magwenelab/WeavePop/wiki/Installation)  

2) Activate the snakemake environment and go to `WeavePop/`, which **must** be your working directory.
```
conda activate snakemake
cd /<path-to>/WeavePop/
```

3) Run the test dataset. [Testing](https://github.com/magwenelab/DiversityPipeline/wiki/Testing)
```
snakemake --profile test/config/default
```

4) Gather your starting files. [Input files](https://github.com/magwenelab/WeavePop/wiki/Input-files).   


5) Edit the workflow configuration `config/config.yaml`. [Configuration](https://github.com/magwenelab/WeavePop/wiki/Configuration) 

6) Edit the execution profile `config/default/config.yaml`. [Execution profiles](https://github.com/magwenelab/WeavePop/wiki/Execution-profiles)

7) Run WeavePop with your data.
```
snakemake --profile config/default
```

By default the configuration file being used is `config/config.yaml`, the output will be saved in `results/`, the logs of each step in `logs/`, and the general log of the complete run in `logs/weavepop.log`.  When you find errors you should search for the log file of the rule that failed in the `logs/` directory.
