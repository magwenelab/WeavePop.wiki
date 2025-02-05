### Steps to use FungalPop
This is a basic scenario with just one dataset in a local machine.  
To run it in a SLURM cluster, see [SLURM execution](https://github.com/magwenelab/DiversityPipeline/wiki/SLURM-execution).  
To use it for multiple projects see [Working with multiple projects and runs](https://github.com/magwenelab/DiversityPipeline/wiki/Working-with-multiple-projects-and-runs).

1) Install FungalPop. [Installation](https://github.com/magwenelab/DiversityPipeline/wiki/Installation)
2) Gather your starting files and put them in `FungalPop/` which will be your working directory.
3) Edit the workflow configuration `config/config.yaml`.
4) Edit the execution configuration `config/default/config.yaml`.
5) Activate the snakemake environment.
```
conda activate snakemake
```
6) Run.
```
snakemake --profile config/default &> fungalpop.log
```