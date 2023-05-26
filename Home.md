Welcome to the Barapost wiki!

The **Barapost** command line toolkit is designed for binning FASTA, FASTQ and FAST5 files (i.e. separation into different files) according to taxonomic classification of nucleotide sequences stored in them. Classification is implemented as finding the most similar reference sequence in a nucleotide database: remotely using NCBI BLAST web serveice or on a local machine with BLAST+ toolkit.

## Applications (possible use cases)

- Demultiplexing whole genome sequencing reads (basically, “long” reads) without barcoding. This demultiplexing is based on taxonomic annotation, therefore organisms of interest should be distant (having in mind naive classification algorithm and lateral gene transfer). Usually, it is enough for organisms to belong to different genera.
- Genome assembly: Barapost can detect and remove contigs assembled from cross-talks. You might have seen such contigs: they are short and have low coverage, they don't belong to genome of interest and should be removed.
- Comparing different sets of contigs of the same genome (see [Example 7](https://www.github.com/masikol/barapost/wiki/barapost-local#examples) on barapost-local page).
- I dare to surmise this list isn't complete :-)

## The workflow and what Barapost does

1. **barapost-prober.py** -- this script submits several sequences (i.e. only a part of your data set) to NCBI BLAST server in order to determine what taxons are present in data set. `barapost-prober.py` saves accession numbers of best hit(s) of each submitted input sequence. Processing all sequences in this way takes too much time, what leads us to `barapost-local.py`.

2. **barapost-local.py** -- this script firstly downloads best hits “discovered” by `barapost-prober.py` from GenBank, then composes a database from downloaded reference sequences on local machine and finally classifies the major part of data using created database. `barapost-local.py` creates a database and BLASTs input sequences with the BLAST+ toolkit.

3. **barapost-binning.py** -- this script bins (divides into separate files) nucleotide sequences according to results of `barapost-prober.py` and/or `barapost-local.py`

![](https://github.com/masikol/barapost/blob/master/imgs/Barapost-wokflow.png)

## Wiki table of contents

- [Pre-requirements](https://www.github.com/masikol/barapost/wiki/Pre-requirements)
- [Installation](https://www.github.com/masikol/barapost/wiki/Installation)
- [1. barapost-prober](https://www.github.com/masikol/barapost/wiki/barapost-prober)
  - [Options](https://www.github.com/masikol/barapost/wiki/barapost-prober#options)
  - [Explanation of output files](https://www.github.com/masikol/barapost/wiki/barapost-prober#explanation-of-output-files)
  - [Examples](https://www.github.com/masikol/barapost/wiki/barapost-prober#examples)
- [2. barapost-local](https://www.github.com/masikol/barapost/wiki/barapost-local)
  - [Options](https://www.github.com/masikol/barapost/wiki/barapost-local#options)
  - [Explanation of output files](https://www.github.com/masikol/barapost/wiki/barapost-local#explanation-of-output-files)
  - [Examples](https://www.github.com/masikol/barapost/wiki/barapost-local#examples)
- [3. barapost-binning](https://www.github.com/masikol/barapost/wiki/barapost-binning)
  - [Options](https://www.github.com/masikol/barapost/wiki/barapost-binning#options)
  - [Explanation of output files](https://www.github.com/masikol/barapost/wiki/barapost-binning#explanation-of-output-files)
  - [Examples](https://www.github.com/masikol/barapost/wiki/barapost-binning#examples)
  - [FAST5 binning](https://www.github.com/masikol/barapost/wiki/barapost-binning#FAST5-binning)
  - [FAST5 untwisting](https://www.github.com/masikol/barapost/wiki/barapost-binning#FAST5-untwisting)
  - [BCsummarizer](https://www.github.com/masikol/barapost/wiki/BCsummarizer)
- [Adding local fasta files to database](https://www.github.com/masikol/barapost/wiki/Adding-local-fasta-files-to-database)
- [Workflow examples](https://www.github.com/masikol/barapost/wiki/Workflow-examples)
- [Using on Windows](https://www.github.com/masikol/barapost/wiki/Using-on-Windows)