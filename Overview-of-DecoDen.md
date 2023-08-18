![DecoDen Schematic](https://github.com/ntanmayee/DecoDen/blob/main/utils/decoden_schematic.png?raw=true)

DecoDen uses replicates and multi-histone ChIP-Seq experiments for a target cell type to learn and remove shared biases from fragmentation, PCR amplification and seqeunce mappability. 

Details about DecoDen are in the paper [**Multi-histone ChIP-Seq Analysis with DecoDen**](https://www.biorxiv.org/content/10.1101/2022.10.18.512665v1).

## Decoden Pipeline

DecoDen is employed to denoise ChIP-seq experiments, starting from *.bam* files.
The pipeline involves three main steps, which can be run separately or all at once: preprocessing, denoising, and peak calling.

In the *preprocessing* setp, the *.bam* files are processed to filted duplicate reads, extend reads and finally tile the measured counts to obtain a binned signal. DecoDen makes use of the external tools BEDOPS, bedtools, and some preprocessing functionalities from MACS2.

This functionality is covered by the `decoden preprocess` command:

```sh
# Print the possible arguments for the preprocess command
decoden preprocess --help

# Example of a call to run the preprocessing step
decoden preprocess -i "samples.csv" -o "output_directory" -bs 200 -n 1
```


The *denoising* procedure is the core of the DecoDen algorithm. It involves a sequential use of Non-negative Matrix Factorization (NMF) and Half-Sibling Regression (HSR).
The denoising step is available with two distinct functionalities: **denoise consolidate** performs the two aforementioned steps to generate a consolidated signal for each experimental condition (i.e. histone modification), while **denoise replicates** results in an adjusted signal for each input replicate. 

This process is available through the commands `decoden denoise consolidate` and `decoden denoise replicates`:

```sh
# Print the possible arguments for the denoising commands
decoden denoise consolidate --help
decoden denoise replicates --help


# Example of calls to denoise the preprocessed data
decoden denoise consolidate --files_reference "output_directory/experiment_conditions.json" \
        --control_label "control" \
        --out_dir "output_directory" \
        --blacklist_file "data/annotations/hg19-blacklist.v2.bed" \
        --plotting

decoden denoise replicates --files_reference "output_directory/experiment_conditions.json" \
        --control_label "control" \
        --out_dir "output_directory" \
        --blacklist_file "data/annotations/hg19-blacklist.v2.bed" \
        --plotting
```

Finally, the peak calling step is available only for signals processed using the **denoise replicates** command, as it requires multiple replicates for statistical hypothesis testing. 

To run the detection process use the command `decoden detect`:

```sh
# Print the possible arguments for the preprocess command
decoden detect --help

#TODO example
```


The full DecoDen pipeline can be run using the `decoden run` command, which is available in the two modalities for consolidation or adjusting individual replicates:


```sh
# Print the possible arguments for the complete pipeline commands
decoden run conoslidate --help
decoden run replicates --help


# Example of calls to run the full DecoDen pipeline
decoden run consolidate -i "samples.csv" -o "output_directory" -bs 200 -n 2 \
    --blacklist_file "hg19-blacklist.v2.bed" \
    --plotting

decoden run replicates -i "samples.csv" -o "output_directory" -bs 200 -n 2 \
    --blacklist_file "hg19-blacklist.v2.bed" \
    --plotting
```