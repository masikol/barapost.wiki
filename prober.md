
### Description

**prober.py** -- This script is designed for taxonomic classification of nucleotide sequences by finding the most similar sequence in NCBI Nucleotide database using BLAST web service.

Processing entire data set with "prober.py" is not expedient, since servers are in public use and handling a request can linger for a long time.

Therefore the main goal of this script is to submit a relatively small probing batch (see `-b` option) of sequences to NCBI BLAST service and discover, what Genbank records can be downloaded and used as reference sequences in a database stored on local machine. Further classification will be performed by "barapost.py" on local machine.

This script processes FASTQ and FASTA (as well as `.fastq.gz` and `.fasta.gz`) files.

If you have your own FASTA files that can be used as reference sequences database to align against, you can omit "prober.py" step and go to "barapost.py" (see `-l` option in "barapost.py" [description](https://www.github.com/masikol/barapost/wiki/barapost).

### Input files

- Input FASTA and FASTQ files should be specified as positional arguments (see [examples](#Examples) below).
- Input files must have different names. I.e. files `.../dir1/reads.fastq` and `.../dir2/reads.fastq` are not allowed.

### Default parameters

- if no input files are specified, "prober.py" processes
  all FASTQ and FASTA files in working directory;
- algorithm (see `-a` option): `0` (zero, i.e. megaBlast);
- probing batch size (see `-b` option): 200 sequences;
- algorithm (see `-a` option): `megaBlast`;
- database slices (see `-g` option): whole `nr/nt` database, i.e. no slices;
- output directory (`-o` option): directory named `barapost_result`
  nested in working directory;
- prober sends no email information (`-e` option) to NCBI;
- prober sends sequences intact
  (i.e. does not prune them before submission (see '-x' option));

### Options

```
    -h (--help) --- show help message.
       '-h' -- brief, '--help' -- full;

    -v (--version) --- show version;

    -d (--indir) --- directory which contains FASTQ or FASTA files meant to be processed.
       I.e. all FASTQ and FASTA files in this direcory will be processed;;

    -o (--outdir) --- output directory.
       Default value: `barapost_result`;

    -c (--packet-mode) --- indicates how prober calculates size of packet.
       Values:
       0 -- packet size equals number of sequences in it [default mode];
       1 -- packet size equals sum of lengths of sequences in it;
       Mode 1 performs better if input sequences are sorted by length within input file;

    -p (--packet-size) --- size of the packet (see option '-c' above for definition).
       It implies that "prober.py" can perform multiple requests during single run.
       Value: positive integer number.
       Default value:
       100 (sequences) for mode 0;
       20_000 (base pairs) for mode 1;

    -a (--algorithm) --- BLASTn algorithm to use for alignment.
       Available values: 0 for megaBlast, 1 for discoMegablast, 2 for blastn.
       Default is 0 (megaBlast);

 *  -g (--organisms) --- TaxIDs of organisms to align your sequences against. I.e. 'nr/nt' database slices.
       Format of value (see Examples #4 and #5 below.):
         <organism1_taxid>,<organism2_taxid>...
       Spaces are NOT allowed.
       Default value is full 'nr/nt' database, i.e. no slices.
       You can find your Taxonomy IDs here: 'https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi';

    -b (--probing-batch-size) --- total number of sequences that will be submitted to BLAST server
       during 'prober.py' run.
       You can specify '-b all' to process all your sequeces by 'prober.py'.
       Value: positive integer number.
       Default value is 200;

    -e (--email) --- your email. Please, specify your email when you run "prober.py",
       so that the NCBI can contact you if there is a problem. See EXAMPLE #2 below.

    -x (--max-seq-len) --- maximum length of a sequence that prober submits to NCBI BLAST service.
       It means that prober can prune your sequences before submission in order to spare NCBI servers.
       This feature is disabled by default;
```

\* - functionality of `-g` option is totally equal to "Organism" text boxes on this BLASTn page:
    https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome.

### Explanation of output files

- `"hits_to_download.tsv"` file in root of output directory. In this file you can find: accessions and names of Genbank records meant to be downloaded by "barapost.py" in order to create a database on your local machine.

- `"classification.tsv"` file in directory corresponding to a particular input file (for example, for input file `something.fastq` result directory name will be `something`). In this file you can find:

  - IDs of classified sequences;
  - classification (usually lineage);
  - accession(s) of best hit(s) divided with `&&`;
  - some alignment statistics;
  - quality information (for FASTQ files).

### Examples

Note for Windows users: `prober.py` won't work on Windows -- type `py -3 prober.py` instead.

  1. Process all FASTA and FASTQ files in working directory with default settings:
   prober.py

`prober.py`

  2. Process all files starting with "some_fasta" in the working directory with default settings.
   Provide NCBI with your email:

`prober.py some_fasta* -e my.email@sth.com`

  3. Process one file with default settings:

`prober.py reads.fastq`

  4. Process a FASTQ file and a FASTA file with discoMegablast, packet size of 100 sequences.
   Search only among Erwinia sequences (551 is *Erwinia* taxid):

`prober.py reads_1.fastq.gz some_sequences.fasta -a discoMegablast -p 100 -g 551`

  5. Process all FASTQ and FASTA files in directory named `some_dir`.
   Process 300 sequences, packet size is 100 sequnces (3 packets will be sent).
   Search only among *Escherichia* (taxid 561) and viral (taxid 10239) sequences:

`prober.py -d some_dir -g 561,10239 -o outdir -b 300 -p 100`