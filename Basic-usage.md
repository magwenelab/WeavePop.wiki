### Steps to use FungalPop
This is a basic scenario with just one dataset in a local machine.  
To run it in a SLURM cluster, see [Execution profiles](https://github.com/magwenelab/DiversityPipeline/wiki/Execution-profiles).  
To use it for multiple projects see [Working with multiple projects and runs](https://github.com/magwenelab/DiversityPipeline/wiki/Working-with-multiple-projects-and-runs).

1) Install FungalPop. [Installation](https://github.com/magwenelab/DiversityPipeline/wiki/Installation)
2) Gather your starting files and put them in `FungalPop/` which will be your working directory. [Input files](https://github.com/magwenelab/DiversityPipeline/wiki/Input-files)
3) Edit the workflow configuration `config/config.yaml`. [Configuration](https://github.com/magwenelab/DiversityPipeline/wiki/Configuration)
4) Edit the execution profile `config/default/config.yaml`. [Execution profiles](https://github.com/magwenelab/DiversityPipeline/wiki/Execution-profiles)
5) Activate the snakemake environment.
```
conda activate snakemake
```
6) Run the test dataset. You only need to do this the first time to make sure everything is correctly installed. [Testing](https://github.com/magwenelab/DiversityPipeline/wiki/Testing)
```
snakemake --profile test/config/default &> test.log
```
7) Run.
```
snakemake --profile config/default &> fungalpop.log
```

It is recommended to redirect all the standard output and error to a log file as shown in the example command above.
If you see an error message, identify which rule failed and check the log file for that rule. The log files are in the `FungalPop/logs/` directory.