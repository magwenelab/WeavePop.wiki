### Testing

We included a minimal test dataset in `test/` that you should use to run WeavePop 
for the first time. During this first run, Snakemake will install all the required 
software in Conda environments in the `.snakemake/` directory.

```
cd /<path-to>/WeavePop/
conda activate snakemake
snakemake --profile test/config/default
```

If you will test the installation in SLURM, use the environment `snakemake-apptainer` 
and the execution profile `test/config/slurm` instead. Check the Wiki [SLURM Execution](https://github.com/magwenelab/WeavePop/wiki/SLURM-Execution).
The execution profiles already point to the corresponding test config files.