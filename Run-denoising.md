The `decoden denoise` command runs the denoising step of DecoDen on suitably preprocessed data. Use `decoden denoise --help` for more info.

## Options
### `--files_reference/-f`
Path to JSON file with experiment conditions.  If you used DecoDen for pre-processing, use the `experiment_conditions.json` file 

### `--control_label/-con`
The label for the control/input samples. [default: control] 

### `--out_dir/-o`
Path to directory where all output files will be written 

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