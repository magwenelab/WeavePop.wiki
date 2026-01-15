Edit the configuration file located in `config/config.yaml` to:   

* Select the workflow:   
    * `analysis`: Run the analysis for one dataset. 
    * `join_datasets`: If you have the complete results (database module activated) of the analysis workflow for multiple datasets, you can use this workflow to create a database that includes those datasets.  
* Provide the paths of the input files and output directory: The config file has default paths, which are relative to the working directory, which should be `WeavePop/` (which should contain `config/` and `workflow/`).
* Activate modules: For the `analysis` workflow, you can activate modules individually. The output description in [Output](https://github.com/magwenelab/WeavePop/wiki/Output) explains which files are created by each of them. Activating the `database` and `plotting` modules automatically runs everything.  
* Specify execution parameters.  

When editing the config, if you are providing a path or character strings, use double quotes and no spaces inside. If you are providing a numerical parameter, type only the number, no quotes. To activate a module type `True` without quotes. i.e., `activate: True`. 

If your config file is in `config/config.yaml`, it will be automatically detected when you run Snakemake from the `WeavePop/` directory. 
If you want your config file to have a different path, you can specify it on the command line with 
`--configfile ProjectOne/config/config.yaml` or in the execution profile as `configfile: "ProjectOne/config/config.yaml"`

To use the container for the RepeatModeler and RepeatMasker steps (described in [SLURM Execution](https://github.com/magwenelab/WeavePop/wiki/SLURM-Execution)), you need to set the parameter `repeats: use_container:` to `True`.

## Parameters

### Depth and quality analysis and filter

`low_MAPQ_limit:` Max MAPQ to be considered low quality.  
`high_MAPQ_limit:` Min MAPQ to be considered high quality.  

`min_mapq:`Minimum mapping quality to be considered a good read alignment.  
`min_percent_coverage:` If the percent of the genome covered by good-quality read alignments is below this value, the sample is flagged.  
`min_percent_MAPQ:` If the percent of high-quality reads is below this value, the sample is flagged.  
`min_genome-wide_depth:` If genome-wide depth is below this value, the sample is flagged.  
`min_percent_mapped_reads:` If the percent of mapped reads is below this value, the sample is flagged.  
`mosdepth: window:`  Window size for mosdepth.  

### Copy-number variant calling

`smoothing_size:` Parameter for median filtering smoothing of the read depth.  
`depth_threshold:` Min deviation from the global depth to be considered a CNV.  


