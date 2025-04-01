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

`fungalpop.log` will have a copy of the `config/default/config.yaml` and `config/config.yaml`, so that you can recreate the complete configuration of a particular run.  

## Examples

### Run FungalPop for ProjectOne for the first time:  
The `project_directory` path must be relative to `FungalPop/` and the rest of the paths must be relative to the `project_directory` or absolute.
The paths in your `ProjectOne/config/config.yaml` should look like this:  
Config:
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
samples_to_exclude: # Optional: Path of list of samples to exclude from analyses. Relative to project_directory or absolute.

fastqs_directory: "data/samples" # Path of directory with all FASTQ files. Relative to project_directory or absolute.
fastq_suffix1: "_R1.fastq.gz" # Suffix after the sample id of the forward reads file.
fastq_suffix2: "_R2.fastq.gz" # Suffix after the sample id of the reverse reads file.

references_directory: "data/references" # Path of directory with reference genomes. Relative to project_directory or absolute.
```
Steps:  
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
            fungalpop.log
````

### Update the parameters overwriting the results of the first execution:  
Only the steps affected by the change of parameters will be executed again.
 
1) Update the parameters in the config file. **Do not change the `project_directory` or `run_id`**.
2) Execute the workflow.  

`ProjectOne/results_1` will have the updated results.  
`ProjectOne/logs_1` will have the updated logs.  
`ProjectOne/logs_1/fungalpop_1.log` will have a log of the most recent execution.

For reproducibility, you should keep both copies `fungalpop.log` and `fungalpop_1.log` as
they contain the configuration of each time the workflow is executed. You can rename them for clarity.    

### Change the parameters keeping the results of the first execution:  
This method takes advantage of the Snakemake feature, which allows the use of current files and only updates the ones that need updating according to the new parameters. However, you will be duplicating the whole output directory. 

1) Change the parameters in the config file. **Do not change the `project_directory` or `run_id`**.  
2) Create a directory to hold the original results and logs `first/`. Copy `results_1/` into `first/results_1/` and move `logs_1/` into `first/logs_1`. The **original** `results_1/` will be updated.  
3) Execute the workflow.  

If you know which files remained unchanged after the execution, you can remove one of the copies.    
Keep in mind that the log files of both executions will have the same `run_id`. If you rename one of the copies, you should document these name changes for reproducibility.  

### Execute ProjectOne **again from the beginning**:
This method will run everything from the start.  

1) Change the parameters and **change the name of the `run_id`**.    
2) Execute the workflow.  

`ProjectOne/results_2` will have a completely new output, and `ProjectOne/results_1/` will be unchanged.  

## Step by step execution

To take advantage of the modularity of FungalPop and evaluate the quality of your samples before running all the steps, we recommend the following sequence of steps:

1. Run only the mandatory steps and plotting without filtering: In the `config.yaml`, don't activate any module except for `plotting` and set the `filter` parameter to `False`.   
2. Check the file `results/02.Dataset/depth_quality/mapping_stats.tsv` to know which samples are flagged and why. You can visualize the quality metrics in the plot `results/02.Dataset/plots/dataset_summary.png`. You can also visualize the distribution of depth of each sample in `results/01.Samples/plots/{sample}/`.     
3. Adjust the filtering thresholds if needed and set the `filter` parameter to `True`. To keep the plots with all the samples, you can rename the folder `results/02.Dataset/plots/` to `results/02.Dataset/plots_unfiltered/`.  
4. Activate the desired modules and execute again. If you want to run everything, you just need to activate the Database module.  



