Welcome to the SPUMONI-experiments wiki! This just contains some explanation regarding the details of the various experiments, and the contents of the repository.

## Table of Contents:
- [Installation](#installation)
- [Experiments](#experiments)
    - [Experiment 1](#exp1)
    - [Experiment 2](#exp2)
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

## Helper Scripts: <a name="helperscripts"></a>

#### `download_genomes.py`:
- This script is generally used to download genomes from NCBI databases like GenBank and RefSeq. Its default behavior is to save the datasets into a `data/` in the folder provided to it over command-line. This fits into the expected directory structure for the snakemake workflow.