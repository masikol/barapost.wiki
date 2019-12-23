
### Description

**prober.py** -- this script is designed for determination the taxonomic position
of nucleotide sequences by sending each of them to NCBI BLAST server and regarding the best hit (and several hits, if Bit scores of several hits are equal).

The main goal of this script is to send a probing batch (see `-b` option) of sequences to NCBI BLAST server and discover, what Genbank records can be downloaded and used for building a database on your local machine by "barapost.py".

It means that you should not process all your data by "prober.py' -- it would take long time. "barapost.py" will process the rest of you sequences in the same way like "prober.py", but on your local computer.

Obviously, a probing batch cannot cover all variety of a data set, so some sequences can be spuriously recognized as "unknown" while processing by "barapost.py". But you always can run "prober.py" again on "unknown" sequences.

This script processes FASTQ and FASTA (as well as '.fastq.gz' and '.fasta.gz') files.

If you have your own FASTA files that can be used as database to align against, you can omit "prober.py" step and go to "barapost.py" (see `-l` option in "barapost.py" description).


### Default parameters

- all FASTQ and FASTA files in current directory will be processed;
- packet size (see `-p` option): 100 sequences;
- probing batch size (see `-b` option): 200 sequences;
- algorithm (see `-a` option): `megaBlast`;
- databse slices (see `-g` option): full `nt` database, i.e. no slices;
- output directory (`-o` option): directory named `barapost_result`
  nested in current directory;
- no email information (`-e` option) is send to NCBI;
- prober sends sequences intact (i.e. does not prune them (see `-x` option));

### Options

- Files that you want "prober.py" to process should be specified as positional arguments (see EXAMPLE #2 below).
  Wildcards do work: `./prober.py my_directory/*` will process all files in `'my_directory'`.

```
    -h (--help) --- show help message.
        '-h' -- brief, '--help' -- full;

    -v (--version) --- show version;

    -d (--indir) --- directory which contains FASTQ or FASTA files meant to be processed.
        I.e. all FASTQ and FASTA files in this direcory will be processed. Files can be gzipped;

    -o (--outdir) --- output directory.
        Default value: `barapost_result`;

    -p (--packet-size) --- number of sequence to send to NCBI BLAST server in one request.
        It means there can be miltiple requests during one prober run.
        E.g. processing 100 sequences you can send 2 requests 50 sequeneces both.
        Value: integer number [1, 500]. Default value is 100;

    -a (--algorithm) --- BLASTn algorithm to use for aligning.
        Available values: 'megaBlast', 'discoMegablast', 'blastn'.
        Default is megaBlast;

    -g (--organisms) --- TaxIDs of organisms to align your sequences against. I.e. 'nt' database slices.
        You can find your Taxonomy IDs here: https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi
        Format of value (TaxIDs separated by comma): 
          <organism1_name>,<organism2_taxid>...
        See Examples #4 and #5 below.
        Spaces are not allowed.
        Default is: full 'nt' database, i.e. no slices.

    -b (--probing-batch-size) --- total number of sequences that will be sent to BLAST server
        during 'prober.py' run.
        You can specify '-b all' to process all your sequeces by 'prober.py'.
        Value: positive integer number.
        Default value is 200;

    -e (--email) --- your email. Please, specify your email when you run "prober.py",
        so that the NCBI can contact you if there is a problem. See EXAMPLE #2 below.

    -x (--max-seq-len) --- maximum length of a sequence that will be sent to NCBI BLAST.
        It means that prober can prune your sequences before sending in order to spare NCBI servers.
        This feature is disabled by default;
```

- More clearly, functionality of `-g` option is totally equal to "Organism" text boxes on this BLASTn page:
    https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome.

### Explanation of output files

- `"hits_to_download.tsv"` file in root of output directory. In this file you can find: accessions, GI numbers and definitions of Genbank records meant to be downloaded by "barapost.py" in order to make a database on your local machine.

- `"classification.tsv"` file in directory corresponding to a particular input file (for example, for input file `something.fastq` result directory name will be `something`). In this file you can find:

  - ID of classified sequence;
  - classification (usually lineage);
  - accession(s) of best hit(s) divided with `&&`;
  - some alignment statistics;
  - quality information (for FASTQ files).

### Examples

Note for Windows users: `./prober.py` won't work on Windows -- type `py -3 prober.py` instead.

Assumming that scripts are in the working directory, examples are following:

  1. Process all FASTA and FASTQ files in working directory with default settings:

`./prober.py`

  2. Process all files in the working directory that start with "some_my_fasta".
Provide NCBI with your email. Use default settings:

`./prober.py some_my_fasta* -e my.email@smth.com`

  3. Process one file with default settings:

`./prober.py reads.fastq`

  4. Process a FASTQ file and a FASTA file with discoMegablast, packet size of 100 sequences.
Search only among Erwinia sequences (551 is Erwinia taxid):

`./prober.py reads_1.fastq.gz some_sequences.fasta -a discoMegablast -p 100 -g 551`

  5. Process all FASTQ and FASTA files in directory named `some_dir`. Process 300 sequences, packet size is 100 sequnces (3 packets will be sent).
Search only among Escherichia (taxid 561) and viral (taxid 10239) sequences:

`./prober.py -d some_dir -g 561,10239 -o outdir -b 300 -p 100`