FungalPop **must be run from `FungalPop/` as the working directory**.   

Because of this, we recommend the following file system structure. This will allow you to have multiple projects without multiplication of the installation of the Conda environments managed by Snakemake, but you will **not be able to do multiple runs at the same time**.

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

You could also have the project directories in the parent directory of `FungalPop/` and modify the relative paths accordingly, **except** if you are using the **container** (see [warning](https://github.com/magwenelab/DiversityPipeline/wiki/Testing#warning-about-repeatmodeler-and-repeatmasker). If using the container your project directories **must be inside `FungalPop/`**.

## Examples

### Run FungalPop for ProjectOne for the first time:  
All the paths you specify must be relative to your working directory `FungalPop/`.  
The paths in your `config/config.yaml` should look like this:
```
# ------------------Input--------------------------------------------------------------------------

fastqs:
  directory: "ProjectOne/data/samples" # Relative path to directory with all FASTQ files.
  fastq_suffix1: "_1.fq.gz" # Suffix after the sample name of the forward reads file.
  fastq_suffix2: "_2.fq.gz" # Suffix after the sample name of the reverse reads file.

references: 
  directory: "ProjectOne/data/references" # Relative path to directory with reference genomes.

metadata: "ProjectOne/config/metadata.csv" # Relative path to metadata CSV table.
chromosomes: "ProjectOne/config/chromosomes.csv" # Relative path to chromosomes CSV table.
samples_to_exclude: # Optional: Relative path to the list of samples to exclude from analyses.

# ------------------Output-------------------------------------------------------------------------

output_directory: "ProjectOne/results" # Name for the output directory.
```

```
cd /path/to/FungalPop/
conda activate snakemake
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config.yaml &> ProjectOne/run.log
mv logs/ ProjectOne/
```

### Do a second run of ProjectOne, changing the parameters and **overwriting the results of run 1**:
1) Move the `logs/` directory to the project directory.
2) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
3) Edit the new config file but **don't change the name of the output directory**.   
4) Execute the workflow.  
5) Move `logs/` to the project directory with the name that identifies the run.  

```
mv logs/ ProjectOne/logs/
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml &> ProjectOne/run2.log
mv logs/ ProjectOne/logs_run2/
```
`ProjectOne/results` will have files updated by run2.  


### Do a second run of ProjectOne, changing the parameters and **keeping the results of run 1**:  
This method will take advantage of the Snakemake feature that allows the use of the current files and only updates the ones that need updating according to the new parameters. But you will be duplicating the whole output directory. If you know which files remained unchanged after the execution you can remove one of the copies, or you can only backup the files that will be updated. 

1) Move the `logs/` directory to the project directory.
2) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
3) Edit the new config file but **don't change the name of the output directory**.   
4) Make a copy of the output directory. The copy should be the one with the name corresponding to the first run. And the original one will be updated.   
5) Execute the workflow.  
6) Move `logs/` to the project directory with the name that identifies the run.  

```
mv logs/ ProjectOne/logs/
scp -r ProjectOne/results ProjectOne/results_run1
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters keeping results as the output dir.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml &> ProjectOne/run2.log
mv logs/ ProjectOne/logs_run2/
```
`ProjectOne/results` will have files updated by run2.  
Note that the `run.log` of the first run will say `results/` but that directory is now called `results_run1/`.

### Do a second run of ProjectOne **from the beginning**:
This method will run everything from the start.  

1) Move the `logs/` directory to the project directory.
2) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
3) Edit the new config file **changing name of the output directory**.    
4) Execute the workflow.  
5) Move `logs/` to the project directory with the name that identifies the run.  

```
mv logs/ ProjectOne/logs/
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters and a new output directory `results_run2/`.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml &> ProjectOne/run2.log
mv logs/ ProjectOne/logs_run2/
```
`ProjectOne/results_run2` will have completely new output, and `ProjectOne/results/` will be unchanged.  