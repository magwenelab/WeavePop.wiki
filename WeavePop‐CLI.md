### Use WeavePop-CLI to extract information from the database

WeavePop-CLI has the following commands:  
* annotation : Provides the functional annotation of all reference genomes.
* cnv : Provides the copy-number variants.
* metadata : Provides the metadata table.
* query : Query the database with a customized SQL query.
* ref-sequences : Provides the FASTA files of the reference genomes.
* sequences : Provides FASTA files of the sequences.
* variants : Provides the details and effects of the variants.

1) Install the environment  
It is the same environment used for WeavePop-Shiny
```
mamba env create --file query_database/shiny.yaml
```
2) Activate the environment  
```
conda activate shiny
```

To know the options and available filters of each command, run:  
```
python weavepop_cli.py <command> --help
```

Examples:  
1) Get the DNA sequence of one gene of one strain:
```
python weavepop_cli.py sequences --db ../database.db --gene_id CNAG_00001 --strain strainA
```
```
>strainA|CNAG_00001-mR1 sample=sample1 gene_id=CNAG_00001 gene_name=None chromosome=1 accession=chr01_Ftc555-1
ATGGTGAGAGGGGTGGGCAAGATGGAAAGGAAAGGCTGGCGATGGAGAATATAGGGTGTG
GATGGAGAGGAGTTTGCG
```

2) Get the CNVs of a chromosome of a strain:
```
python weavepop_cli.py cnv --db ../database.db  --strain strainA --chromosome 2
```
```
strain  sample  ref_genome chromosome      start   end     region_size     cnv     depth   norm_depth      smooth_depth    repeat_fraction        overlap_bp      feature_id
strainA sample1 VNBI    2       285001  395000  110000  deletion        0.0     0.0     0.0     0.01    1157    CNAG_07466
```

3) Make a customized query to get a table with genes with high normalized depth and save it in a file.

```
python weavepop_cli.py query --db ../database.db --query "SELECT sample,gene_id,gene_name,mean_depth_normalized FROM mapq_depth JOIN gff ON gff.feature_id = mapq_depth.feature_id WHERE mapq_depth.primary_tag = 'gene' AND mean_depth_normalized > 4" --output high_depth_genes.tsv
```