The main function of DecoDen is `decoden run` which runs all steps of the pipeline. To get a conceptual overview, [see here](https://github.com/ntanmayee/decoden/wiki/Overview-of-DecoDen).

All additional options are listed here. You can also see this by typing `decoden run -h`. 

## Options
### `--input_csv/-i`
Path to CSV file with information about  experimental conditions. Must contain `filepath`, `exp_name` and `is_control` columns.  Control/input should be the first condition. Input files can be in BED/BAM format.

### `--bin_size/-bs`
Size of genomic bin for tiling.  Recommended value is 10-200. Smaller bin size increases space and runtime, larger binsizes may occlude small variations. [default: 200]   

### `--num_jobs/-n`
Number of parallel jobs for preprocessing. [default: 1] 

### `--out_dir/-o`
Path to directory where all output files will be written 

### `--genome_size/-gs`
Size of genome. Give an integer value. Alternatively, `hs` for Homo sapien and `mm` for Mus musculus are also supported.

### `--blacklist_file/-bl`
Path to blacklist file. Make sure to use the blacklist that is appropriate for the genome assembly/organism.

### `--alpha_W/-aW`
Regularisation for the signal matrix. [default: 0.01]

### `--alpha_H/-aH`
Regularisation for the mixing matrix. [default: 0.001] 

### `--control_cov_threshold/-cov`
Threshold for coverage in control samples. Only genomic bins above this threshold will be used.  It is recommended to choose a value larger than 1/bin_size. [default: 0.1]

### `--n_train_bins/-nt`
Number of genomic bins to be used for training. [default: 50000] 

### `--chunk_size/-ch`
Chunk size for processing the signal matrix. Should be smaller than `n_train_bins`. [default: 50000]

### `--seed/-s`
Random state. [default: 0]

### `--plotting/-p`                 
Plot sanity checks for extracted matrices.

## DecoDen outputs

All the results produced by DecoDen are saved in the output directory specified through the `-o` option.

The *NMF* folder contains the intermediate results produced by the factorization step. Optionally, with the `--plotting` argument several plots for the extracted matrices are produced. This step is a valuable sanity check to verify the choice of regularization parameters.

The *output_bedgraph_files* directory contains the outputs of DecoDen for each histone modification (if run in `consolidate` mode) or for each replicate (if run in `replicates` mode) in .bdg files. These files can directly be uploaded to the [UCSC Genome Browser](https://genome.ucsc.edu/) for visualization.

If the DecoDen pipeline was run in `replicates` mode, the output folder will also contain a directory `called_peaks` that contains the peaks detected from the adjusted replicates in *.bed* format, where the score represent -log10(pval).