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

`low_MAPQ_limit:` Max MAPQ to be considered low quality. Reads with a MAPQ lower than this will be counted in the column `low_mapq` of `mapping_stats.tsv`.   
`high_MAPQ_limit:` Min MAPQ to be considered high quality. Reads with a MAPQ higher than this will be counted in the column `high_mapq` of `mapping_stats.tsv`. The reads in between `low_MAPQ_limit` and `high_MAPQ_limit` will be counted in the column `intermediate_mapq`.

`min_mapq:`Minimum mapping quality to be considered a good read alignment. The reads with MAPQ lower than this will be filtered out from the  BAM file and will not be used for the CNV analysis and analysis of depth and quality of genetic features.

`min_percent_coverage:` If the percent of the genome covered by good-quality read alignments is below this value, the sample is flagged.  
`min_percent_MAPQ:` If the percent of high-quality reads is below this value, the sample is flagged.  
`min_genome-wide_depth:` If genome-wide depth is below this value, the sample is flagged.  
`min_percent_mapped_reads:` If the percent of mapped reads is below this value, the sample is flagged.  
The flagged samples can be excluded with the `filter` option.  

`mosdepth: window:`  Window size for mosdepth. This is the size in base pairs of the windows in the CNV analysis and analysis of depth and quality of genetic features. The smaller the size, the higher the resolution in the results, but longer runtimes and file sizes. Larger windows give smoother results.  

### Copy-number variant calling

`smoothing_size:` Parameter for median filtering smoothing of the read depth. This is the `size` parameter in the [scipy.ndimage.median_filter function](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.median_filter.html). The smaller the value, the more resolution in the called CNVs. With large values, small CNVs won't be detected, but more continuous CNVs will be called.  
`depth_threshold:` Min deviation from the global depth to be considered a CNV. This is the threshold that defines if a window is called as duplication (smooth normalized depth > 1 + depth_threshold), deletion (smooth normalized depth < 1 - depth_threshold), or single-copy (in between).

