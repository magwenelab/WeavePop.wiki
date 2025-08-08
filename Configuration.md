Edit the configuration file located in `config/config.yaml` to:   

* Select the workflow: The `analysis` workflow will run the analysis for one dataset. If you have the complete results (database module activated) of the `analysis` workflow for multiple datasets, you can use the `join_datasets` workflow to create a database with all of them.  
* Provide the paths of the input files and output directory: The config file has default paths, which are relative to the working directory, which should be the directory you downloaded, that contains `config/` and `workflow/`.
* Activate modules: For the `analysis` workflow you can activate modules individually. The output description explains which files are created by each of them. Activating the `database` and `plotting` modules automatically runs everything.  
* Specify execution parameters.  

When editing the config, if you are providing a path or character strings, use double quotes and no spaces inside. If you are providing a numerical parameter type only the number, no quotes. To activate a module type `True` without quotes. i.e. `activate: True`. 

If your config file is in `config/config.yaml` it will be automatically detected when you run snakemake from the `WeavePop/` directory. 
If you want your config file to have a different path you can specify it in the command line 
`--configfile ProjectOne/config/config.yaml` or in the execution profile as `configfile: "ProjectOne/config/config.yaml"`
