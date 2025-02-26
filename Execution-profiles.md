## Default execution (local)


## SLURM execution

When you find errors you should search for the log file of the rule that failed in the `logs/` directory. Additionally, with SLURM execution there will be another log file in `FungalPop/.snakemake/slurm_logs/` that might give you more information on the errors. For example, if it was an Out of Memory Kill, it would be there.