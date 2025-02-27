### Testing

We included a minimal test dataset in `test/` that you can use to check the installation. 

To test the installation of FungalPop, first **download the RepBase database** (the path must be `/<path-to>/FungalPop/config/RepBase.fasta`, see [Input Wiki](https://github.com/magwenelab/DiversityPipeline/wiki/Input-files)) and then **run the following commands**:

```
cd /<path-to>/FungalPop/
conda activate snakemake
snakemake --profile test/config/default
```
If you will test the installation in SLURM use the execution profile `test/config/slurm` instead. 
The execution profiles already point to the test config file in `test/config/config.yaml`.

#### Warning about RepeatModeler and RepeatMasker
If you have issues with the steps that run RepeatModeler and RepeatMasker you might need to 
run them inside the `dfam/tetools` container instead of the Conda environment. Doing this will likely solve the issue but will require more time to run.
To do this, in the `config/config.yaml` file in the `cnv` module set the `use_container` parameter to `True`, 
and in the `config/default/config.yaml` or `config/slurm/config.yaml` add the following parameters:
```
use-apptainer: True
apptainer-args: "--bind $(pwd):$(pwd)"
```
And use the environment `workflow/envs/snakemake-apptainer.yaml` instead of `workflow/envs/snakemake.yaml`.

If using the container your project directory **must be inside `FungalPop/`**. And for the input files you **must not use symlinks that point to files outside of `FungalPop/`**.

Note that the container and the Conda environment use different versions of the software:
| Software | Conda | Container |
| :---- |----: | ----: |
RepeatModeler  | 2.0.1 | 2.0.6
RepeatMasker | 4.1.2 | 4.1.7-p1