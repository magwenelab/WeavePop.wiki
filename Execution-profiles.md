
To run the workflow, there are some mandatory command-line options and a lot of optional ones. To make sure you are setting the command-line options correctly and to keep track of them, they can be specified in the `config/default/config.yaml` file for local execution or in the `config/slurm/config.yaml` for SLURM execution. 

## Default execution (local)


## SLURM execution

When you find errors you should search for the log file of the rule that failed in the `logs/` directory. Additionally, with SLURM execution there will be another log file in `FungalPop/.snakemake/slurm_logs/` that might give you more information on the errors. For example, if it was an Out of Memory Kill, it would be there.
