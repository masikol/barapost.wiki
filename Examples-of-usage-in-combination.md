
## Examples of usage in combination:

1. You can place all .py-files provided with by this toolkit in a directory that contains some FASTA and FASTQ files and run whole "pipeline" with default settings:

`./prober.py && ./barapost.py && ./fastQA5-sorter.py`

2. You can try these scripts on toy test dataset named `some_reads.fastq` (there are 4 reads):

`./prober.py some_reads.fastq -o some_outdir -g 561,10239 -p 2 -b 2`

`./barapost.py some_reads.fastq -r some_outdir`

`./fastQA5-sorter.py some_reads.fastq -r some_outdir -o some_sorted_reads`