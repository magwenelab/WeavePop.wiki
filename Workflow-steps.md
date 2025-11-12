### Graphs of rules in the workflow

A Snakemake rule is a step in the workflow. The graph below shows how the execution of the rules is organized in the workflow.

Graph of the workflow when the Database module and the annotation of the reference genomes are activated.  

<div style="text-align: center;">
  <img src="https://github.com/magwenelab/WeavePop/blob/main/.figs/rulegraph.png" alt="Diagram showing one box per rule, connected with arrows pointing to the rules that use the rule's output." />
</div>

Two trivial rules (ref_fasta_symlinks and agat_config) were omitted from the figure for simplicity.

### Diagram of the CNV calling process

<div style="text-align: center;">
  <img src="https://github.com/magwenelab/WeavePop/blob/main/.figs/cnv_calling_diagram.png" alt="CNV calling diagram" />
</div>