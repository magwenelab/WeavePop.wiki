This workflow is written such that the **working directory must be `FungalPop/`**. 

If you want to run this workflow for multiple projects I recommend having the following file system structure:

```
FungalPop/  
   config/ # Copy this to each dataset's directory and modify it there. You can leave it here as a template.  
   workflow/ # You don't need to modify this.  
   logs/ # This will be created by the workflow, you should move it before future runs to avoid overwriting it.  
   .snakemake/ # This will be created during the first run and will hold the Conda environment used for all future runs.  
ProjectOne/  
   config/ 
   data/
   results/  
   logs/ # Moved from ../FungalPop/logs  
   run.log  
ProjectTwo/  
   config/  
   data/
   results/  
   logs/  # Moved from ../FungalPop/logs  
   run1.log  
```
The paths specified in the `config/config.yaml` must be relative to your working directory.

To run FungalPop for ProjectOne:
```
cd FungalPop
conda activate snakemake
snakemake --profile ../ProjectOne/config/default --configfile ../ProjectOne/config/config.yaml &> ../ProjectOne/run1.log
mv logs/ ../ProjectOne
```

To do a second run of ProjectOne, changing the parameters and **overwriting the results of run 1**:
```
scp ../ProjectOne/config/config.yaml ../ProjectOne/config/config_run1.yaml
# Edit ../ProjectOne/config/config.yaml with the new parameters
snakemake --profile ../ProjectOne/config/default --configfile ../ProjectOne/config/config.yaml &> ../ProjectOne/run2.log
mv logs/ ../ProjectOne
```

To do a second run of ProjectOne, changing the parameters and **keeping the results of run 1**:
```
```

