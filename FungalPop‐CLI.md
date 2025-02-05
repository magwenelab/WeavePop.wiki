### Use FungalPop-CLI to extract information from the database

FungalPop-CLI has the following commands:  
* annotation : Provides the functional annotation of all reference genomes.
* cnv : Provides the copy-number variants.
* metadata : Provides the metadata table.
* query : Query the database with a customized SQL query.
* sequences : Provides FASTA files of the sequences.
* variants : Provides the details and effects of the variants.

1) Install the environment  
It is the same environment used for FungalPop-Shiny
```
mamba env create --file query_database/shiny.yaml
```
2) Activate the environment  
```
conda activate shiny
```

To know the options and available filters of each command run:  
```
python fungalpop_cli.py <command> --help
```

Examples:  
1) Get the DNA sequence of one gene of one strain:
```
python fungalpop_cli.py sequences --db ../database.db --gene_id CNAG_00001 --strain NRH5076
```
```
>NRH5076|CNAG_00001-mR1 sample=SRS8318901 gene_id=CNAG_00001 gene_name=None chromosome=13 accession=chr13_Ftc555-1
ATGGTGAGAGGGGTGGGCAAGATGGAAAGGAAAGGCTGGCGATGGAGAATATAGGGTGTG
GATGGAGAGGAGTTTGCGGATGGCTCATTTTCAATGTTCACCCTCGACTGCATCCGACTC
GACTGCATCCCACGCCGCATGCCCCATTCGAATTCGCTTTCCTCACTAGCGACTCTACAC
TCGACACTCGGCTATCCCTCAACGCCCGACGCATTTGCTCGGTTACTCCTCAACATCGCT
ACTCCTCAACATCCGACCCATCACACCCAACTCGTTCACTCTCACTCGGCTACCCCTCCA
CGCTGGCTCAACTACGCGACAGATGA
```

2) Get the CNVs of in a chromosome of a strain:
```
python fungalpop_cli.py cnv --db ../database.db  --strain NRH5084 --chromosome 1
```
```
strain  sample  lineage chromosome      start   end     cnv     region_size     repeat_fraction
NRH5084 SRS8318900      VNBI    1       1       8000    deletion        8000    0.66
NRH5084 SRS8318900      VNBI    1       2240501 2242557 deletion        2057    0.96
```

3) Make a customized query to get a table with genes with high normalized depth and save it in a file.

```
python fungalpop_cli.py query --db ../database.db --query "SELECT sample,gene_id,gene_name,mean_depth_normalized FROM mapq_depth JOIN gff ON gff.feature_id = mapq_depth.feature_id WHERE mapq_depth.primary_tag = 'gene' AND mean_depth_normalized > 5" --output high_depth_genes.tsv
```