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
   run.log  
ProjectTwo/  
   config/  
   data/
   results/  
   run.log  
```

## 1) Run FungalPop for ProjectOne for the first time:  
All the paths you specify must be relative to your working directory `FuganlPop/`.  
The paths in your `config/config.yaml` should look like this:
```
# ------------------Input--------------------------------------------------------------------------

fastqs:
  directory: "../ProjectOne/data/samples" # Relative path to directory with all FASTQ files.
  fastq_suffix1: "_1.fq.gz" # Suffix after the sample name of the forward reads file.
  fastq_suffix2: "_2.fq.gz" # Suffix after the sample name of the reverse reads file.

references: 
  directory: "../ProjectOne/data/references" # Relative path to directory with reference genomes.

metadata: "../ProjectOne/config/metadata.csv" # Relative path to metadata CSV table.
chromosomes: "../ProjectOne/config/chromosomes.csv" # Relative path to chromosomes CSV table.
samples_to_exclude: # Optional: Relative path to list of samples to exclude from analyses.
```

```
cd /path/to/FungalPop/
conda activate snakemake
snakemake --profile ../ProjectOne/config/default --configfile ../ProjectOne/config/config.yaml &> ../ProjectOne/run1.log
mv logs/ ../ProjectOne
```

## 2) Do a second run of ProjectOne, changing the parameters and **overwriting the results of run 1**:
```
scp ../ProjectOne/config/config.yaml ../ProjectOne/config/config_run1.yaml
# Edit ../ProjectOne/config/config.yaml with the new parameters
snakemake --profile ../ProjectOne/config/default --configfile ../ProjectOne/config/config.yaml &> ../ProjectOne/run2.log
mv logs/ ../ProjectOne
```

## 3) Do a second run of ProjectOne, changing the parameters and **keeping the results of run 1**:  
This method will take advantage of the Snakemake feature that allows the use of the current files and only updates the ones that need updating according to the new parameters.

```
```
## 4) Do a second run of ProjectOne **from the beginning**:
This method will run everything from the start. You can decide if you want to keep the results of run 1 or not.  
```
```

