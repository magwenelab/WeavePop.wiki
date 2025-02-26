### Workflow configuration
To execute the workflow you need to provide input files (tables and data files) and edit the configuration file located in `config/config.yaml` to:   

* Select the workflow to run: The `analysis` workflow will run the analysis for one dataset. If you have the complete results (database module activated) of the `analysis` workflow for multiple datasets, you can use the `join_datasets` workflow to create a database with all of them.  
* Provide the paths to the input files and output directory: The config file has default paths to the input files or directories, which are relative to the working directory. The working directory should be the directory you downloaded, that contains `config/` and `workflow/`.
* Activate modules: For the `analysis` workflow, activate each module. The output description below explains which files each module creates. Activating the `database` module automatically activates the modules `cnv`, `genes_mapq_depth`, and `snpeff`.  
* Specify execution parameters.  

When editing the config if you are providing a path or character strings use double quotes and no spaces inside. If you are providing a numerical parameter type only the number, no quotes. To activate a module type `True` without quotes. i.e. `activate: True`. 

### Execution configuration
To run the workflow, there are some mandatory command-line options and a lot of optional ones. To make sure you are setting the command-line options correctly and to keep track of them, they can be specified in the `config/default/config.yaml` file for local execution or in the `config/slurm/config.yaml` for SLURM execution. 
