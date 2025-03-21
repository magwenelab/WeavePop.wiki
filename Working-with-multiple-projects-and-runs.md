FungalPop **must be run from `FungalPop/` as the working directory**.   

Because of this, we recommend the following file system structure. This will allow you to have multiple projects without multiplication of the installation of the Conda environments managed by Snakemake, but you will **not be able to do multiple runs at the same time**.

```
FungalPop/  
   config/ # Copy this to each project's directory and modify it there. You can leave it here as a template.  
   workflow/ # Don't modify this.  
   .snakemake/ # This will be created during the first run and will hold the Conda environment used for all future runs.  
   ProjectOne/  
      config/
      data/
      results/  
      logs/  
          fungalpop.log  
   ProjectTwo/  
      config/  
      data/
      results/  
      logs/  
          fungalpop.log  
```

You could also have the project directories in the parent directory of `FungalPop/` (in the `config.yaml` this would look like `project_directory: "../Project"`), **except** if you are using the **container** (see [warning](https://github.com/magwenelab/DiversityPipeline/wiki/Testing#warning-about-repeatmodeler-and-repeatmasker)). When using the container your project directories **must be inside `FungalPop/`**.

## Examples

### Run FungalPop for ProjectOne for the first time:  
The `project_directory` path must be relative to `FungalPop/` and the rest of the paths must be relative to the `project_directory` (some of them can be absolute).  
The paths in your `ProjectOne/config/config.yaml` should look like this:
```
# =============================================================================
#   Output (for either workflow)
# =============================================================================

project_directory: "ProjectOne" # Optional: Path of the project directory, relative to FungalPop/. If empty, the working directory is used.
run_id: "1" # Optional: Suffix to append to the 'results/' and 'logs/' directories. 

# =============================================================================
#   Parameters for the analysis workflow
# =============================================================================

# ------------------Input------------------------------------------------------

metadata: "config/metadata.csv" # Path of metadata CSV table. Relative to project_directory or absolute.
chromosomes: "config/chromosomes.csv" # Path of chromosomes CSV table. Relative to project_directory or absolute.
samples_to_exclude: # Optional: Path of list of samples to exclude from analyses. Relative to project_directory.

fastqs_directory: "data/samples" # Path of directory with all FASTQ files. Relative to project_directory or absolute.
fastq_suffix1: "_R1.fastq.gz" # Suffix after the sample id of the forward reads file.
fastq_suffix2: "_R2.fastq.gz" # Suffix after the sample id of the reverse reads file.

references_directory: "data/references" # Path of directory with reference genomes. Relative to project_directory or absolute.
```

```
cd /path/to/FungalPop/
conda activate snakemake
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config.yaml
```
Output:  
```
FungalPop/
    ProjectOne/
        results_1/
        logs_1/
````


### Do a second run of ProjectOne, changing the parameters and **keeping the results of run 1**:  
This method will take advantage of the Snakemake feature that allows the use of the current files and only updates the ones that need updating according to the new parameters. But you will be duplicating the whole output directory. If you know which files remained unchanged after the execution you can remove one of the copies, or you can only backup the files that will be updated. 

1) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
3) Edit the new config file but **don't change the name of the `run_id`**.   
4) Make a copy of the output directory. The copy should be the one with the name corresponding to the first run. And the original one will be updated.   
5) Execute the workflow.  

```
scp -r ProjectOne/results ProjectOne/results_run1
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters keeping results as the output dir.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml
```
`ProjectOne/results` will have files updated by run2.  
Note that the `funalpop.log` of the first run will say `results/` but that directory is now called `results_run1/`.

### Do a second run of ProjectOne, changing the parameters and **overwriting the results of run 1**:
1) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
2) Edit the new config file but **don't change the name of the output directory**.   
3) Execute the workflow.  

```
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml
```
`ProjectOne/results` will have files updated by run2.  



### Do a second run of ProjectOne **from the beginning**:
This method will run everything from the start.  

1) Make a copy of the config file and name it differently.  
a) If you also need to update the execution profile in `config/default/config.yaml` or `config/slurm/config.yaml` you should also keep a copy of each run, but it should be named `config.yaml` to be recognized by the workflow, so you should rename it after using it for the run.  
3) Edit the new config file **changing name of the output directory**.    
4) Execute the workflow.  
```
scp ProjectOne/config/config.yaml ProjectOne/config/config_run2.yaml
# Edit ProjectOne/config/config_run2.yaml with the new parameters and a new output directory `results_run2/`.
snakemake --profile ProjectOne/config/default --configfile ProjectOne/config/config_run2.yaml
```
`ProjectOne/results_run2` will have a completely new output, and `ProjectOne/results/` will be unchanged.  