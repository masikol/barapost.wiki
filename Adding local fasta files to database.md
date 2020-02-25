### Adding local files to database

You can add sequences located in your local fasta files to database used by "barapost.py". You can do it either with `-l` option or by writing path to your file to `hits_to_download.tsv`.

You can add a taxonomy string in ID of your reference sequences in fasta format, so that "barapost.py" can parse this string and save to taxonomy file. It may be benefitial at sorting step: sorter will recognize saved taxonomy and will be able to apply "sorting sensitivity (`-s` option)" to query sequences, which align against your references sequences with the highest score.

Format of taxonomy string is following:

```
'[ANYTHING BEFORE] <Domain>;<Phylum>;<Class>;<Order>;<Family>;<Genus>;<species> [ANYTHING AFTER]'
```

 - Spaces inside the taxonomy string is NOT allowed.
 - If taxonomy string is located in the middle of ID, it must be flanked with spaces.

#### Examples:

1. Correct sequence ID in fasta format with taxonomy string for `CP027920`:

```
>This is Bacteria;Firmicutes;Bacilli;Bacillales;Bacillaceae;Bacillus;cereus it looks great
```

2. If any taxonomic rank is absent, you can merely omit it, like for `MN908947` (phylum, class and species are absent):

```
>This is horrible coronavirus Viruses;;;Nidovirales;Coronaviridae;Betacoronavirus; be aware
```

3. Incorrect sequence ID:

```
>This is Bacteria; Firmicutes; Bacilli;Bacillales;Bacillus;cereus it looks great
                  ^           ^                  ^
                space       space          family omitted
                                           but semicolon
                                             is absent
```

To make this ID correct, we will remove abandoned spaces and insert a semicolon before genus name in order to indicate that family name is missing:

```
>This is Bacteria;Firmicutes;Bacilli;Bacillales;;Bacillus;cereus it looks great
```

4. Incorrect sequence ID (AB723494):

```
>This is Bacteria;Firmicutes;Bacilli;Bacillales;Bacillaceae;Bacillus;sp A1 it looks great
                                                                       ^
                                                                  space breaks
                                                                  species name
```

It can be corrected with underscore:

```
>This is Bacteria;Firmicutes;Bacilli;Bacillales;Bacillaceae;Bacillus;sp_A1 it looks great
```