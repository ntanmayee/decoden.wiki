The `decoden preprocess` command pre-processes alignment files. 

## Options
### `--input_csv/-i`
Path to CSV file with information about  experimental conditions. Must contain `filepath`, `exp_name` and `is_control` columns.  Control/input should be the first condition. Input files can be in BED/BAM format.

### `--bin_size/-bs`
Size of genomic bin for tiling.  Recommended value is 10-200. Smaller bin size increases space and runtime, larger binsizes may occlude small variations. [default: 200]   

### `--num_jobs/-n`
Number of parallel jobs for preprocessing. [default: 1] 

### `--out_dir/-o`
Path to directory where all output files will be written