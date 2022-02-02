Welcome to the spumoni-experiments wiki! This just contains some explanation regarding the details of the various experiments, and the contents of the repository.

## Table of Contents:
- [Experiments](#experiments)
    - [Experiment 1](#exp1)
- [Helper Scripts](#helperscripts)

## Experiments: <a name="experiments"></a>

### Experiment 1: Testing Out the Document Array <a name="exp1"></a>

- **Goal:** Test out the initial implementation of the document array. The goal is to see if when we include different classes of genomes into a single index, and then build a document array. Will the document number that we get in our output typically correspond to the sequences from that set of classes? That would allow SPUMONI to handle multi-class classification.
- **Setup:** I downloaded genomes from RefSeq for eight different species, the ones typically used in a bacterial mock community.

## Helper Scripts: <a name="helperscripts"></a>

#### `download_genomes.py`:
- This script is generally used to download genomes from NCBI databases like GenBank and RefSeq. Its default behavior is to save the datasets into a `data/` in the folder provided to it over command-line. This fits into the expected directory structure for the snakemake workflow.