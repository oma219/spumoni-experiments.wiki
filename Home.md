Welcome to the SPUMONI-experiments wiki! This just contains some explanation regarding the details of the various experiments, and the contents of the repository.

## Table of Contents:
- [Installation](#installation)
- [Experiments](#experiments)
    - [Experiment 1](#exp1)
    - [Experiment 2](#exp2)
    - [Experiment 3](#exp3)
    - [Experiment 4](#exp4)
    - [Experiment 5](#exp5)
    - [Experiment 6](#exp6)
    - [Experiment 7](#exp7)
- [Helper Scripts](#helperscripts)

## Installation: <a name="installation"></a>

The experiments in this repo are ran by using `snakemake` and there is a custom environment that can be found `workflow/envs` that is being activated before running any experiments. The commands show how you can re-run these experiments assuming you are on a machine that does not have any of the dependencies installed already.

```sh
# Install miniconda from here
# https://docs.conda.io/en/latest/miniconda.html

bash <miniconda_install_script.sh>
conda install mamba
mamba env create -n spumoni_exps -f workflow/envs/spumoni_exps.yml

conda activate spumoni_exps
# Run experiment ...
```

## Experiments: <a name="experiments"></a>

### Experiment 1: Testing Out the Document Array <a name="exp1"></a>

- **Goal:** 
    - Test out the initial implementation of the document array. 
    - The goal is to see if when we include different classes of genomes into a single index, and then build a document array. Will the document number that we get in our output typically correspond to the sequences from that set of classes?
- **Setup:** 
    - I downloaded genomes from RefSeq for eight different species, the ones typically used in a bacterial mock community. Here is an example command for downloading 5% percent of genomes from RefSeq and decompressing, the python script will open a console where you can type in your species of interest: ```python3 src/download_genomes.py -r -o /path/to/work/dir/ -p 0.05 -d```

- **Run:**
    - For running experiment 1, you can set the following target as all, and then run `snakemake --cores 1`. This will generate the results of querying the document array with reads from each of the species with different read types.
```sh
rule all:
    input:
        expand("analysis_exp1/{type}_{output}_doc_analysis.csv", type=['illumina', 'ont'], 
               output=['ms', 'pml'])
```

### Experiment 2: Reduction in index size when digesting with minimizers <a name="exp2"></a>

- **Goal:** 
    - Motivate the usage of minimizers in SPUMONI to speed up queries.
    - Determining if we should use DNA-based or promoted-alphabet minimizers?

- **Setup:**
    - I downloaded genomes from different species using the `src/download_genomes.py` script.

- **Run:**
    - For running experiment 2, you can set the following target as all, and then run `snakemake --cores 1`.

```sh
rule all:
    input:
        "total_results/exp2_full_index_stats.csv",
        "total_results/exp2_index_stats.csv"
```

### Experiment 3: Binary read classification across minimizer schemes and KS-statistic analysis <a name="exp3"></a>

- **Goal:** 
    - Show why we choose promoted minimizers over DNA minimizers
    - Show why we choose a specific minimizer scheme

- **Setup:**
    - I downloaded 25 E. coli genomes using the `src/download_genomes.py` script, those will be indexed.
    - I also copy and pasted a human genome into the `data/dataset_null` folder, reads will be simulated from it.

- **Run:**
    - For running experiment 3, you can set the following target as all, and then run `snakemake --cores 1`.

```sh
rule all:
    input:
        "exp3_analysis/exp3_total_results.csv",
        "exp3_analysis/exp3_full_index_results.csv",
```

### Experiment 4: Analyzing the impact of KS-test region size on accuracy  <a name="exp4"></a>

- **Goal:** 
    - Show how the region size of KS-test impacts the accuracy of the binary read classification.
    - The hypothesis is that as the region size gets bigger, the accuracy should improve, and eventually plateau at some point.
    - In addition, it was interesting to see if the different between promoted and DNA minimizers could be reduced by using a larger region size with the DNA minimizers.

- **Setup:**
    - I downloaded E. coli genomes using the `src/download_genomes.py` script, those will be indexed. Those genomes will be saved in a folder called `data/dataset_1`. 
    - I copied over the CHM13 human genome into `data/dataset_null` in order to simulate human reads. I made sure the name is `chm13.fa`.


- **Run:**
    - For running experiment 4, you can set the following target as all, and then run `snakemake --cores 1`.

```sh
rule all:
    input:
        "exp4_analysis/exp4_total_results.csv"
```

### Experiment 5: Adaptively ONT sampling on Zymo Mock Community <a name="exp5"></a>

- **Goal:** 
    - Replicate the experiment from SPUMONI paper using SPUMONI2's DNA and promoted minimizers and comparing against minimap2

- **Setup:**
    - I downloaded the 7 microbial species using the `src/download_genomes.py` helper script which put the genomes in folders ranging from `data/dataset_1` to `data/dataset_7`.
    - I created a folder called `data/full_read_set` and copied `SRR11071395.fastq` into it from my data folder.
    - I created a folder called `data/true_set` and copied over the 8 Zymo Mock Community reference genomes (7 microbial + 1 yeast) into that folder. These genomes are used for splitting the FASTQ reads into microbial and yeast reads.


- **Run:**
    - For running experiment 5, you can set the following target as all, and then run `snakemake --cores 1`.
    - For adding specific minimizer schemes, I would edit rules like `collect_all_analysis_files_exp5` since that is where I specify the window sizes I would like to use.

```sh
rule all:
    input:
        "exp5_final_output/exp5_analysis.csv"
```

### Experiment 6: Re-running experiment 3 and analyzing the speed-up when using minimizer-based indexes <a name="exp6"></a>

- **Goal:** 
    - This experiment is meant to be a continuation of experiment 3 but focused on analyzing the time needed when using minimizer-based indexes compared to full-text indexes to show the speed-up you get.

- **Setup:**
    - I downloaded E. coli genomes using `src/download_genomes.py`. This genomes will be indexes and reads will be simulated from them as well.
    - In this experiment, I didn't not use human reads as well.

- **Run:**
    - For running experiment 6, you can set the following target as all, and then run `snakemake --cores 1`.

```sh
rule all:
    input:
        "exp6_analysis/exp6_total_results.csv",
        "exp6_analysis/exp6_full_index_results.csv"
```

### Experiment 7: Adaptive ONT sampling on human microbiome data <a name="exp7"></a>

- **Goal:** 
    - Replicate the experiment from SPUMONI paper using SPUMONI2's DNA and promoted minimizers and comparing against minimap2

- **Setup:**
    - I created a folder called `data/dataset_1` and copied over 10 human long-read assemblies (excluding Ashv2.0 and the Jain et al. assembly for contamination).
    - I created a folder called `data/human_genome` and copied over the CHM13 assembly to be used for simulation.
    - I created a folder called `data/microbiome_reads` and copied over this FASTQ file `SRR9847854_5000bp.fastq` which contain bacterial reads from a human microbiome, and it filtered to only include reads that are 5000 bp or more.

- **Run:**
    - For running experiment 7, you can set the following target as all, and then run `snakemake --cores 1`.

```sh
rule all:
    input:
        "exp7_final_output/exp7_analysis.csv"
```



## Helper Scripts: <a name="helperscripts"></a>

#### `download_genomes.py`:
- This script is generally used to download genomes from NCBI databases like GenBank and RefSeq. Its default behavior is to save the datasets into a `data/` in the folder provided to it over command-line. This fits into the expected directory structure for the snakemake workflow.

#### `random_reads.py`:
- This script takes in number of reads, and specified length and then will generate random reads using those options.

#### `grab_reads.py`:
- This script takes in an input FASTA file, along with number of reads, and length of reads. And just extracts reads from that input FASTA file. These are reads with no errors in them.

#### `classify_reads_sam`:
- This script is used in experiment 5, and it takes in a SAM file and parses out which reads are microbial reads and which are yeast reads, and writes them to two files: `pos_reads.fa` and `null_reads.fa`.

#### `extract_batch.py`:
- This script is used in experiment 5, and it will output a FASTA file representing the base-called signal from a ONT sequencer. It will take in options like the size of the batch as well as which batch number it is to make sure it extracts the correct data.

#### `process_minimap2_sam.py`:
- This script is used in experiment 5, and it will look at minimap2 SAM file from trying to align a particular batch of data, and it will determine which reads can be ejected, and which we should wait until the next batch for.

#### `process_spumoni_report.py`:
- This script is used in experiment 5, and it will look at SPUMONI's output report file and determine which reads will be ejected, and which reads we should continue to look at more batches of data for.

#### `remove_bad_reads.py`:
- This script is used in experiment 7, and it will essentially just remove an reads from a FASTA file that have non-ACTG characters in them.
