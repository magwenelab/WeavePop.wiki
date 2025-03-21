### Data

* FASTQ files: Paired-end short-read FASTQ files, one forward and one reverse file for each sample. The names of these files should be the names used in the metadata sample column, followed by an extension specified in the `config/config.yaml`. These files can be gzip compressed. The FASTQ files for all samples should be in the same directory (e.g. `data/samples/`) and the path to it specified in the `config/config.yaml`.  
* Reference genomes:
  * `data/references/`: If you will use reference genomes with annotations: Provide the FASTA and GFF files for each reference genome. The names of the files must be the ones in the lineage column of the metadata (e.g. `VNI.fasta` and `VNI.gff`). Put all the files in the same directory. If you want to have a common naming scheme for the genes or don't have an annotation (GFF file) of your reference genomes you can provide one annotated main reference to annotate the reference genomes' assemblies using Liftoff. For this, provide the FASTA and GFF files for the main reference. And provide only the FASTA file for each reference genome. The names of the files must be the ones in the lineage column of the metadata, e.g. `VNI.fasta`. Put all of these files in the same directory. If you activate the annotation of the reference genomes, all of them will be annotated.  

### Tables

* `config/metadata.csv`: A comma-separated table with one sample per row. [Example](https://github.com/magwenelab/DiversityPipeline/blob/main/test/config/metadata.csv).  
Mandatory columns with these exact names:  
  * `sample`: sample ID used in the FASTQ file names (no special characters or spaces).  
  * `lineage`: lineage or group name that associates the sample with a reference genome (no special characters or spaces).  
  * `strain`: strain name (a "common name" for each sample, it can be the same as `sample` if you don't have a different one).  
If the plotting will be activated, you need one metadata column to color the samples. Specify the name of this column in `metadata2color` in `config/config.yaml`. More columns with free format are allowed.   

* `config/chromosomes.csv`: A comma-separated table with one row per chromosome per lineage. [Example](https://github.com/magwenelab/DiversityPipeline/blob/main/test/config/chromosomes.csv).  
Mandatory columns with these exact names:  
  * `lineage`: Lineage name (the same as in the metadata table and the names of the reference files)  
  * `accession`: Sequence ID of the chromosomes in the FASTA and GFF of the reference of each lineage. Make sure each chromosome ID is not repeated in this file.     
  * `chromosome`: Common name of the chromosome, e.g. chr01, 1, VNI_chr01.  

* `config/RepBase.fasta`: Database of repetitive sequences in FASTA format to use for RepeatMasker. Needed if the CNV, plotting, or database modules are activated.   
We recommend the [RepBase database](https://www.girinst.org/server/RepBase/). You need to download it, extract the files, and concatenate all in one FASTA file `config/RepBase.fasta`.
```
# Update the filename to the latest version and run the following commands
wget https://www.girinst.org/server/RepBase/protected/RepBase29.01.fasta.tar.gz
tar -xvzf RepBase29.01.fasta.tar.gz
cat RepBase29.01.fasta/*.ref > RepBase.fasta
cat RepBase29.01.fasta/appendix/*.ref >> RepBase.fasta
rm -rf RepBase29.01.fasta/ RepBase29.01.fasta.tar.gz
```

* `config/loci.csv`: If you want genetic features to be plotted in the depth and MAPQ plots, provide a comma-separated table with one row per gene. [Example](https://github.com/magwenelab/DiversityPipeline/blob/main/test/config/loci.csv).  
Mandatory columns with these exact names:    
  * `gene_id`: with the gene IDs (IDs of the reference genome's GFF).  
  * `feature`: name of the feature (locus, pathway, centromere, individual gene name, etc.) the gene belongs to. Max 8 features.    

* `config/exclude.txt`: If you want to exclude some of the samples in your metadata file from all analyses, you can provide a file with a list of sample names to exclude. Without a column name.  


