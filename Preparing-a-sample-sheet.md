## Input data


Running decoden requires three inputs:
- The *.bam* or *.bed* files for your ChIP-seq experiments
- A file with the annotations for the ChIP-seq experiments files in *.csv* format
- (Optional) a *.bed* file with the blacklisted regions to exclude for the target genome alignment

The annotations .csv must contain the following columns:

| Column | Description |
|---|---|
| `filepath` | the path pointing to the .bam file for the sample. It can be either an absolute path, or a relative path from the directory where the .csv file is saved |
| `exp_name` | the label for the histone modification corresponding to the sample (e.g. "control", "H3K4me3") |
| `is_control` | a binary indicator to mark the control/input samples. It should be 1 for the control samples and 0 for the treatment samples |
| `replicate` | the numbering of the replicate corresponding to the samples. For N replicates corresponding to the same condition (`exp_name`) it should not present repeated values.
| `cell_type` | the cell type of the sample assayed. Used to generate the output file names if `sample_label` is not provided.
| `sample_label` (OPTIONAL) | if provided, it is used to name the output files corresponding to the sample.


An example of a suitable annotation .csv is as follows:

|filepath                      |exp_name|is_control|replicate|cell_type       |sample_label      |
|------------------------------|--------|----------|---------|----------------|------------------|
|wce/ENCFF234NNJ_chr21.bam     |control |1         |1        |transverse colon|MySample1_WCE     |
|wce/ENCFF346JZT_chr21.bam     |control |1         |2        |transverse colon|MySample1_WCE     |
|h3k4me3/ENCFF404DOT_chr21.bam |h3k4me3 |0         |1        |transverse colon|MySample2_H3K4me3 |
|h3k4me3/ENCFF779XRN_chr21.bam |h3k4me3 |0         |2        |transverse colon|MySample2_H3K4me3 |
|h3k27me3/ENCFF623DRR_chr21.bam|h3k27me3|0         |1        |transverse colon|MySample3_H3K27me3|
|h3k27me3/ENCFF228ABC_chr21.bam|h3k27me3|0         |2        |transverse colon|MySample3_H3K27me3|


A skeleton file for the sample annotation, which can then be edited, can be generated using the command `decoden create_csv`:

```sh
# Create an annotation csv with the correct structure
decoden create_csv --sample_label
```