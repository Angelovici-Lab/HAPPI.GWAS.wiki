## An overview of yaml file

HAPPI GWAS needs a configuration file, which is the yaml file, to run different set of tasks, such as generate BLUP dataset, generate BLUE dataset, or use GAPIT3 to run different models on your dataset. The purpose of the yaml file is for users to specify the input and output files, and parameters that will be used when running those tasks. The yaml file are divided into six sections which are Raw Data, BLUP or BLUE, GAPIT3, Haploview, Match Gene Start and Stop, and Output Directory Sections. Here, we will use our Demo_GLM.yaml as an example.

``` r
#######################################################################
## Raw Data
#######################################################################
raw_data: 
by_column:
- 1
- 2
start_column: 3

#######################################################################
## BLUP or BLUE
#######################################################################
BLUP: ./Demo/mdp_traits.txt
BLUP_by_column:
- 1
BLUP_start_column: 2

#######################################################################
## Gapit3
#######################################################################
GAPIT_kinship_matrix: 
GAPIT_covariates: 
GAPIT_hapmap:
GAPIT_genotype_data_numeric:
GAPIT_genotype_map_numeric:
GAPIT_hapmap_file_extension: hmp.txt
GAPIT_genotype_data_numeric_file_extension: 
GAPIT_genotype_map_numeric_file_extension: 
GAPIT_hapmap_filename: mdp_genotype_chr
GAPIT_genotype_data_numeric_filename: 
GAPIT_genotype_map_numeric_filename: 
GAPIT_genotype_file_path: ./Demo/
GAPIT_genotype_file_named_sequentially_from: 1
GAPIT_genotype_file_named_sequentially_to: 10
GAPIT_model: 
 - GLM
# - MLM
# - MLMM
# - SUPER
# - FarmCPU
GAPIT_SNP_MAF: 0.05
GAPIT_PCA_total: 3
GAPIT_Model_selection: TRUE
GAPIT_SNP_test: TRUE
GAPIT_file_output: TRUE
GAPIT_p_value_threshold:
GAPIT_p_value_fdr_threshold: 0.05
GAPIT_LD_number: 100000

#######################################################################
## Haploview
#######################################################################
Haploview_file_path: ./Demo/
Haploview_file_name: mdp_genotype_haploview_chr
Haploview_file_extension: txt
Haploview_file_named_sequentially_from: 1
Haploview_file_named_sequentially_to: 10

#######################################################################
## Match Gene Start and Stop
#######################################################################
GFF_file_path: ./Demo/
GFF_file_name: gene_chr
GFF_file_extension: gff.txt
GFF_file_named_sequentially_from: 1
GFF_file_named_sequentially_to: 10

#######################################################################
## Output Directory
#######################################################################
output: ../output/demo_output_GLM
```

### Raw Data

If users plan to use best linear unbiased prediction (BLUP) or best linear unbiased estimation (BLUE) to generate dataset, they have to fill in this section. First, they have to fill in the path of their raw data to _raw_data_. After that, they have to fill in the variable column index numbers to the _by_column_. Next, they have to fill in the index number of the starting trait column to _start_column_. If the _generateBLUP_ argument is used, column 1 will be considered a random effect. Conversely, if the _generateBLUE_ argument is used, column 1 will be considered a fixed effect. The rest of the columns in _by_column_ are always random effect regardless _generateBLUP_ argument or _generateBLUE_ argument is used.

##### Raw Data Section Example 1:

```{r}
#######################################################################
## Raw Data
#######################################################################
raw_data: /path/to/raw_data.txt
by_column:
- 1
- 2
start_column: 3
```

##### Raw Data Section Example 2:

```{r}
#######################################################################
## Raw Data
#######################################################################
raw_data: /path/to/raw_data.txt
by_column:
- 1
- 2
- 3
- 4
start_column: 5
```

### BLUP or BLUE

If users are planning to use the _GAPIT_ argument to run different models such as GLM, MLM, and FarmCPU, they must fill in this section and keep the _raw_data_ field in the Raw Data section empty. The _by_column_ in this section takes in the index number of the variable column, and the _start_column_ in this section is for the index number of the starting traits in your dataset. Users can refer to Demo_GLM.yaml for this section. 

### GAPIT3

In this section, values of _GAPIT_kinship_matrix, GAPIT_covariates, GAPIT_hapmap, GAPIT_genotype_data_numeric, GAPIT_genotype_map_numeric, GAPIT_hapmap_file_extension, GAPIT_genotype_data_numeric_file_extension, GAPIT_genotype_map_numeric_file_extension, GAPIT_hapmap_filename, GAPIT_genotype_data_numeric_filename, GAPIT_genotype_map_numeric_filename, GAPIT_genotype_file_path, GAPIT_genotype_file_named_sequentially_from, GAPIT_genotype_file_named_sequentially_to_ are passed directly to the GAPIT3 package. In the Demo_GLM.yaml, the reference files used to run GLM model are in hapmap format and splitted into chunks. Therefore, _GAPIT_hapmap_file_extension, GAPIT_hapmap_filename, GAPIT_genotype_file_path, GAPIT_genotype_file_named_sequentially_from, GAPIT_genotype_file_named_sequentially_to_ were filled. If users plan to use reference file that is in hapmap format and not splitted into chunks, they need put a file path of the reference file to _GAPIT_hapmap_. On the other hand, if reference files used are genotype data and genotype map splitted into chunks, _GAPIT_genotype_data_numeric_file_extension, GAPIT_genotype_map_numeric_file_extension, GAPIT_genotype_data_numeric_filename, GAPIT_genotype_map_numeric_filename, GAPIT_genotype_file_path, GAPIT_genotype_file_named_sequentially_from, GAPIT_genotype_file_named_sequentially_to_ need to be filled. If reference files used are genotype data and genotype map not splitted into chunks, only _GAPIT_genotype_data_numeric, GAPIT_genotype_map_numeric_ need to be filled.   

The value of _GAPIT_model_ is passed into GAPIT3 directly as well. The only different is users do not need to specify a file path here; instead, they need to choose a model from the list by un-commenting the model they want and leave the rest of the models commented. 

_GAPIT_p_value_threshold_ and _GAPIT_p_value_fdr_threshold_ can filter significant SNPs based on FDR or P-value. A user-defined P-value threshold can be added at _GAPIT_p_value_threshold_ while _GAPIT_p_value_fdr_threshold_ is left blank. If a FDR cutoff is desired, a user-defined FDR threshold can be added at _GAPIT_p_value_fdr_threshold_ while _GAPIT_p_value_threshold_ is left blank. To filter by a Bonferroni cutoff, simply take the desired P-value threshold and divide it by the total number of SNPs. Put this calculated number (Bonferroni corrected P-value threshold) under _GAPIT_p_value_threshold_.     
     
Gallery of GWAS input parameters in GAPIT:   
<table>
<tr>
<th>Parameter</th>
<th>Default</th>
<th>Option</th>
<th>Description</th>
</tr>
<tr>
<td>GAPIT_kinship_matrix</td>
<td>NULL</td>
<td>User</td>
<td>Kinship matrix</td>
</tr>
<tr>
<td>GAPIT_covariates</td>
<td>NULL</td>
<td>User</td>
<td>Covariate Variables</td>
</tr>
<tr>
<td>GAPIT_hapmap</td>
<td>NULL</td>
<td>User</td>
<td>Genotype data in Hapmap format</td>
</tr>
<tr>
<td>GAPIT_genotype_data_numeric</td>
<td>NULL</td>
<td>User</td>
<td>Genotype data in numeric format</td>
</tr>
<tr>
<td>GAPIT_genotype_map_numeric</td>
<td>NULL</td>
<td>User</td>
<td>Genotype Map file in Hapmap format</td>
</tr>
<tr>
<td>GAPIT_hapmap_file_extension</td>
<td>hmp.txt</td>
<td>User</td>
<td>File extension for Hapmap file</td>
</tr>
<tr>
<td>GAPIT_genotype_data_numeric_file_extension</td>
<td>NULL</td>
<td>User</td>
<td>File extension for genotype data in numeric format</td>
</tr>
<tr>
<td>GAPIT_genotype_map_numeric_file_extension</td>
<td>NULL</td>
<td>User</td>
<td>File extension for genotype data in Hapmap format</td>
</tr>
<tr>
<td>GAPIT_hapmap_filename</td>
<td>NULL</td>
<td>User</td>
<td>File name for genotype data in Hapmap format</td>
</tr>
<tr>
<td>GAPIT_genotype_data_numeric_filename</td>
<td>NULL</td>
<td>User</td>
<td>File name for genotype data in numeric format</td>
</tr>
<tr>
<td>GAPIT_genotype_file_path</td>
<td>./Demo/</td>
<td>User</td>
<td>Path to genotype file</td>
</tr>
<tr>
<td>GAPIT_genotype_file_named_sequentially_from</td>
<td>1</td>
<td>User</td>
<td>Starting number of sequentially named genotype files</td>
</tr>
<tr>
<td>GAPIT_genotype_file_named_sequentially_to</td>
<td>10</td>
<td>User</td>
<td>Ending number of sequentially named genotype files</td>
</tr>
<tr>
<td>GAPIT_model</td>
<td>MLM</td>
<td>GLM<br>MLM<br>MLMM<br>SUPER<br>FarmCPU</td>
<td>GWAS model</td>
</tr>
<tr>
<td>GAPIT_SNP_MAF</td>
<td>0.05</td>
<td>>0 and <1</td>
<td>Minor allele frequency to filter SNPs</td>
</tr>
<tr>
<td>GAPIT_PCA_total</td>
<td>0</td>
<td>>0</td>
<td>Number of PC’s as covariates</td>
</tr>
<tr>
<td>GAPIT_Model_selection</td>
<td>TRUE</td>
<td>TRUE/FALSE</td>
<td>Forward model selection is done using Bayesian information criterion (BIC) to determine optimal PC/Covariables.</td>
</tr>
<tr>
<td>GAPIT_SNP_test</td>
<td>TRUE</td>
<td>TRUE/FALSE</td>
<td>Perform SNP testing</td>
</tr>
<tr>
<td>GAPIT_file_output</td>
<td>TRUE</td>
<td>TRUE/FALSE</td>
<td>Provides automatic GAPIT output files</td>
</tr>
<tr>
<td>GAPIT_p_value_threshold</td>
<td>NULL</td>
<td>>0 and <1</td>
<td>P-value threshold used to filter significant SNPs</td>
</tr>
<tr>
<td>GAPIT_p_value_fdr_threshold</td>
<td>0.05</td>
<td>>0 and <1</td>
<td>FDR threshold used to filter significant SNPs</td>
</tr>
<tr>
<td>GAPIT_LD_number</td>
<td>100000</td>
<td>>1</td>
<td>Range (in bp) around significant SNP for LD analysis</td>
</tr>
</table>

### Haploview

If users are planning to use the _extractHaplotype_ argument which depends on the _GAPIT_ argument, all the fields in this section need to be filled. The reference files used in this section need to be splitted into chunks by chromosome. 

### Match Gene Start and Stop

If users are planning to use the _searchGenes_ argument which depends on the _GAPIT_ argument, all the fields in this section need to be filled. The reference files used in this section need to be splitted into chunks by chromosome. 

### Output Directory

This section holds the output directory where all the output files will go when the tool is running. This section is definitely required to be completed in order for HAPPI GWAS to run.   
   
   
---
---
   
   
## Side Notes

1. It is always a good idea to read the user manual. The user manual is written in a more detail form, and it can gives users more explanation and guidance.   
2. In the yaml file, it is a practice to use absolute path, and it is recommended by the developer of this project. Using relative path is not entirely bad, just that users have to understand which directory the relative path is relative to.   
