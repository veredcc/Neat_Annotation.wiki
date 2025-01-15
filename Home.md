# Neat_Annotation Tutorial
## General
**Neat_Annotation** is a collection of scripts for preparing files for RNA-Seq and proteomics analyses. These scripts retrieve and integrate gene and protein information, making the data ready for use in [Neat_RNA-Seq](https://github.com/veredcc/Neat_RNA-Seq) and [Neat_Proteomics](https://github.com/veredcc/Neat_Proteomics).

The files are typically prepared once per organism or transcriptome assembly and should be updated periodically to ensure they remain up to date.
The prepared files are of two types, according to their purpose:
1.	**Descriptive Annotation Files**: These files contain detailed annotations for each gene or protein ID. The annotations are displayed in result tables (e.g., Excel files) and visualizations.
2.	**Files for Enrichment Analyses**: These files are formatted specifically for enrichment analyses, such as over-representation analysis and Gene Set Enrichment Analysis (GSEA) against gene ontology (GO), KEGG or other functional themes.
## File format
### Descriptive Annotation File
The **Descriptive Annotation File** is a tab-delimited file. Column names may contain alphanumeric characters and underscores (_), but not spaces or special characters.

The first column should contain gene or protein IDs, which correspond to the IDs used in the RNA-Seq or proteomics result files.

You can include any number of additional columns with annotations you find useful. Examples include gene type, gene symbol, gene description, IDs in other databases and pathways in which the gene is involved.
### Files for Enrichment Analyses
To use the **ClusterProfiler** package for enrichment analyses, several files need to be prepared in specific formats. For Neat_RNA-Seq and Neat_Proteomics these files must be tab-delimited and have the .tab extension. Below are the required file types and their expected structures:
#### KEGG Pathway Files
##### KEGG_pathway2gene.tab
**Columns**: pathway ID, gene ID

**Example**:
```
v1	index
map00010	TRINITY_DN101478_c0_g1
map00010	TRINITY_DN10259_c5_g1
map00010	TRINITY_DN10322_c0_g1
map00010	TRINITY_DN103626_c0_g1
```
##### KEGG_pathway2name.tab

**Columns**: pathway ID, pathway name

**Example**:

```
pathway	info
map01100	Metabolic pathways
map01110	Biosynthesis of secondary metabolites
map01120	Microbial metabolism in diverse environments
map01200	Carbon metabolism 
```
#### GO Annotation Files
#####  GO2gene_BP.tab, GO2gene_MF.tab, GO2gene_CC.tab
**Columns**: GO term, Gene ID

**Example**:
```
GO	Gene
GO:0006139	ENSMUSG00000118991
GO:0006139	ENSMUSG00000028518
GO:0006139	ENSMUSG00000087598
GO:0006139	ENSMUSG00000022708
```
##### GO2name_BP.tab, GO2name_MF.tab, GO2name_CC.tab
**Columns**: GO term, term description

**Example**:
```
GO	Term
GO:0006139	nucleobase-containing compound metabolic process
GO:0006163	purine nucleotide metabolic process
GO:0006725	cellular aromatic compound metabolic process
GO:0006753	nucleoside phosphate metabolic process 
```
## General approach to annotation preparation
My approach to preparing annotation files emphasizes using data directly downloaded from original resource websites and servers whenever possible. These sources, such as Ensembl, NCBI, Uniprot and KEGG, are frequently updated and to my understanding provide the most reliable and current annotations. 

Scripts are applied only in cases where direct downloads are not feasible or to further process the data into the specific formats required for downstream analyses. While tools like AnnotationHub provide convenient access to annotation data, they may not always reflect the most recent updates, especially for rapidly evolving databases. 

Needless to say, users who prefer to create the annotation files fully programmatically are welcome to do so. I will be happy to include any contributed scripts in this repository.
## Annotation file preparation
### Organisms with a known genome that is available in Ensembl
For organisms with a known genome available in Ensembl, and assuming that the RNA-Seq pipeline aligned the reads to a reference genome annotated by Ensembl, the following steps outline how to prepare annotation files:
#### Descriptive Annotation File:
You can prepare the descriptive annotation file using one of the following alternatives:
-	**Download from BioMart**: Use the BioMart web server, accessible from [Ensembl](https://www.ensembl.org/) and [Ensembl Genomes](https://ensemblgenomes.org/) websites, to retrieve gene annotation data. Recommended features to download include: Gene stable ID, Gene name, Gene type and Gene description.
-	**Script**: `retrieve_go_annot_ensembl.Rmd`. This script retrieves data from the [AnnotationHub](https://www.bioconductor.org/packages/release/bioc/html/AnnotationHub.html) server and generates a descriptive annotation file (Annotation.tab) alongside files for GO enrichment analysis.

#### Files for GO enrichment analysis:
-	**Script**: `retrieve_go_annot_ensembl.Rmd`. In addition to creating a descriptive annotation file, this script retrieves GO annotations from the [AnnotationHub](https://www.bioconductor.org/packages/release/bioc/html/AnnotationHub.html) server. It expands the retrieved GO terms to include indirect parental terms using clusterProfiler::buildGOmap, ensuring a comprehensive annotation for enrichment analysis.
#### Files for KEGG enrichment analysis:
-	**Script**: `Retrieve_KEGG_annot_ensembl.pl`. This script maps Ensembl IDs to KEGG IDs using data manually downloaded from the [KEGG REST API](https://www.kegg.jp/kegg/rest/keggapi.html) and the [UniProt](https://www.uniprot.org/) website. It performs direct mapping (via the KEGG REST API) and indirect mapping (via UniProt IDs). The mapping process is refined by comparing gene symbols from KEGG and Ensembl, applying additional rules to ensure accurate associations. Detailed usage instructions are included in the script.
### Organisms with a known proteome available in Uniprot
For organisms with a known proteome available in UniProt, and assuming that the proteomics results used UniProt sequences of the same organism as a reference, the following steps outline how to prepare annotation files:
#### Descriptive Annotation File:
-	**MaxQuant Results**: In most cases, proteomics results from MaxQuant already include protein annotations.
-	**Additional Annotations from UniProt**: If more detailed annotations are needed, retrieve them from the [UniProt](https://www.uniprot.org/) website. Use the Advanced Search to specify the organism's taxonomy, customize the columns to select annotations of interest, press "Save" to apply, and then use the "Download" option on the results page.
#### Files for GO enrichment analysis:
-	**Script**: `retrieve_go_annot_uniprot.Rmd`: This script uses files manually downloaded from the [Gene Ontology](https://geneontology.org/) website to prepare files for GO enrichment analysis. Detailed instructions for its use are included within the script.
#### Files for KEGG enrichment analysis:
-	**Script**: `Retrieve_KEGG_annot_uniprot.pl`: This script maps UniProt IDs to KEGG IDs using files manually downloaded from the [KEGG REST API](https://www.kegg.jp/kegg/rest/keggapi.html) and the [UniProt](https://www.uniprot.org/) website. The script relies on mapping between Uniprot and KEGG gene IDs from KEGG REST API and refines the results by comparing gene symbols retrieved from both KEGG and Uniprot. Detailed usage instructions are provided within the script.
### Organism with a known genome available in NCBI
For organisms with a known genome available in NCBI, and assuming that the RNA-Seq pipeline aligned the reads to a reference genome from the NCBI Genomes database, the following steps outline how to prepare annotation files. This procedure was developed specifically for newly discovered genomes, where the GTF file may be the most comprehensive resource for the descriptive annotation file, and GO and KEGG annotations need to be generated from scratch. For more established genomes, additional resources in NCBI may provide the necessary information for GO and KEGG annotations.
#### Descriptive Annotation File:
-	**Scripts**: Use `Extract_annotation_and_mapping_from_RefSeq_gtf.pl` followed by `Construct_integrated_annot_file_from_RefSeq_gtf.pl`. These scripts process NCBI's GTF file, which can be downloaded from the NCBI [Genomes](https://www.ncbi.nlm.nih.gov/home/genomes/) database.
#### Files for GO enrichment analysis
-	**Trinotate**: Run [Trinotate](https://github.com/Trinotate/Trinotate/wiki) on the organism’s protein sequences from NCBI. Use the gene_ontology columns in the Trinotate result file to prepare the files for GO enrichment analysis. A script to automate this process will be made available at a later stage.
#### Files for KEGG enrichment analysis
-	**KEGG-KAAS**: Run [KEGG-KAAS](https://www.genome.jp/kegg/kaas/) on the organism’s protein sequences from NCBI. Then use the script `Retrieve_KEGG_annot_nonmodel_org.pl` to prepare the files for KEGG enrichment analysis. The script requires additional files downloaded from the KEGG REST API. Instructions are available within the script.
### Organisms without a known genome

For organisms without a known genome, whose transcriptome was assembled using Trinity or a similar tool, or downloaded from an external resource, the following steps outline how to prepare annotation files.

It is recommended to perform transcriptome annotation using [Trinotate](https://github.com/Trinotate/Trinotate/wiki), for example, through the [NeatSeq-Flow non-model pipeline](https://neatseq-flow.readthedocs.io/projects/neatseq-flow-modules/en/latest/Workflow_docs/RNA_seq_non_model.html). The Trinotate result file can be used directly within Neat_RNA-Seq to retrieve the descriptive annotation for the RNA-Seq genes.

The Trinotate result file also includes indirect assignments of KEGG and GO terms through annotation transfer based on BLAST hits and PFAM domain matches. A script for preparing files for GO enrichment analysis from Trinotate results is not yet available. For KEGG assignments, direct annotation via the [KEGG-KAAS server](https://www.genome.jp/kegg/kaas/) is recommended. KEGG-KAAS performs sequence homology searches of the transcriptome sequences against KEGG protein databases and assigns KO (KEGG Orthology) identifiers. Once the KAAS result file is obtained, the script Retrieve_KEGG_annot_nonmodel_org.pl can be used to prepare files for KEGG enrichment analysis.
#### Descriptive annotation file
-	**Trinotate Result File**: Use the Trinotate result file (e.g., project_name.trino_anno_rep.xls produced through the NeatSeq-Flow non-model pipeline) and set the USE_TRINOTATE_ANNOTATION parameter in the Global_parameters.R file of Neat_RNA-Seq to TRUE.
#### Files for GO enrichment analysis:
-	**Script**: A script is not yet available. In principle, the files can be prepared based on the gene_ontology columns of the Trinotate result file.
#### Files for KEGG enrichment analysis:
-	**Script**: `Retrieve_KEGG_annot_nonmodel_org.pl`: This script processes result files from the [KEGG-KAAS](https://www.genome.jp/kegg/kaas/) web server and additional files downloaded manually from the [KEGG REST API](https://www.kegg.jp/kegg/rest/keggapi.html). Usage instructions are available within the script.
## GO expansion
In the GO tree, GO terms are organized in a hierarchical structure, where more specific child terms are nested under broader parent terms. A well-annotated gene (or protein) may be associated with a specific GO term such as "hexose biosynthetic process," while a less-annotated gene might be linked to a broader term higher in the hierarchy, such as "monosaccharide biosynthetic process" or even "biosynthetic process."

GO annotations from various resources often include only the direct terms explicitly associated with a gene. However, for GO enrichment analysis, we may wish to consider all levels of the GO hierarchy. For example, the gene mentioned above would be associated not only with "hexose biosynthetic process" (its direct association) but also with its parental terms "monosaccharide biosynthetic process" and "biosynthetic process."
#### Script for GO Expansion
-	**Script**: `Expand_GO.Rmd`: This script uses clusterProfiler::buildGOmap to expand GO annotations by including indirect parental terms. It takes as input files formatted for GO enrichment analysis (as described above) and generates corresponding files with the expanded GO annotations.
## Further processing of KEGG results
Alongside calculating KEGG enrichment, users may wish to perform additional processing of KEGG annotations to visualize pathway involvement and to summarize gene distribution across pathways. The following script facilitates these tasks:
#### Script for Processing KEGG Results
-	**Script**: `create_colored_KEGG_maps_and_summarize_per_path_ensembl.pl`: This script performs two key functions:
1.	Creates files for upload to the [KEGG Mapper – Color](https://www.genome.jp/kegg/mapper/color.html) tool, enabling pathway visualization with color-coded gene or protein expression data.
2.	Counts the number of genes per pathway for each cluster of co-expressed genes.
This script considers all pathways, not only those identified as enriched, providing a broader view of pathway involvement.
