# Running Snakemake

To run the workflow for the first time you need to:
* Gather your starting files
* Edit the workflow configuration `config.yaml`
* Edit the execution configuration (`config/default/config.yaml` or `config/slurm/config.yaml`)
* Run the command 
```
snakemake --profile config/default &> <mudataset>.log
```