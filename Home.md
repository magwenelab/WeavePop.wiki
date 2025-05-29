### Summary
WeavePop is a [Snakemake](https://snakemake.github.io/) workflow that maps short sequencing reads of multiple haploid eukaryotic genomes to selected reference genomes and analyzes the genomic variants between them.
The core analysis is done by [Snippy](https://github.com/tseemann/snippy) to obtain alignment files (BAM), variant calling files (VCFs), and reference-based assemblies. 
From these results, WeavePop analyzes the mapping quality and depth, 
annotates the assemblies with [Litoff](https://github.com/agshumate/Liftoff) using the corresponding reference genome annotation, 
extracts the DNA and amino acid sequences of all transcripts using [AGAT](https://github.com/NBISweden/AGAT), 
annotates the effects of the small variants with [SnpEff](https://pcingola.github.io/SnpEff/), 
calls Copy-Number Variants, 
generates a variety of useful diagnostic plots, 
and integrates all the results into an SQL database. 
The database allows users to easily explore the results using WeavePop-Shiny, an interactive web app, or the command-line interface WeavePop-CLI.  


<div style="text-align: center;">
  <img src="https://github.com/magwenelab/WeavePop/blob/main/.figs/pipeline_diagram.png" alt="Pipeline diagram" />
</div>

<div style="text-align: center;">
  <img src="https://github.com/magwenelab/WeavePop/blob/main/.figs/cnv_calling_diagram.png" alt="CNV calling diagram" />
</div>

### Contents
* [Home](https://github.com/magwenelab/DiversityPipeline/wiki/Home)  
* [Basic usage](https://github.com/magwenelab/DiversityPipeline/wiki/Basic-usage)  
* [Working with multiple projects and runs](https://github.com/magwenelab/DiversityPipeline/wiki/Working-with-multiple-projects-and-runs)  
* [Execution profiles](https://github.com/magwenelab/DiversityPipeline/wiki/Execution-profiles)
* [Installation](https://github.com/magwenelab/DiversityPipeline/wiki/Installation)  
* [Input files](https://github.com/magwenelab/DiversityPipeline/wiki/Input-files)  
* [Configuration](https://github.com/magwenelab/DiversityPipeline/wiki/Configuration)  
* [Output](https://github.com/magwenelab/DiversityPipeline/wiki/Output)  
* [Testing](https://github.com/magwenelab/DiversityPipeline/wiki/Testing)  
* [WeavePop-Shiny](https://github.com/magwenelab/DiversityPipeline/wiki/WeavePop%E2%80%90Shiny)
* [WeavePop-CLI](https://github.com/magwenelab/DiversityPipeline/wiki/WeavePop%E2%80%90CLI)
* [Workflow steps](https://github.com/magwenelab/DiversityPipeline/wiki/Workflow-steps)

### Issues
Comment on any issue, contribution, or question on the [Issues page](https://github.com/magwenelab/DiversityPipeline/issues)

### Citation
PENDING

### Licence
WeavePop is licensed under the [GNU](https://github.com/magwenelab/DiversityPipeline/blob/containers/LICENSE) licence.