#### MetaPhlAn-like or CAMI-like outputs

sylph's default output can be combined with taxonomy information to give outputs like:

```
#SampleID       biofilm_reads/SRR24442552_1.fastq.gz
#clade_name     relative_abundance      sequence_abundance      ANI (if strain-level)
d__Bacteria     99.99999999999997       3.4775000000000014      NA
d__Bacteria|p__Actinomycetota   1.7266  0.0414  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia 1.3727  0.0313  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales     1.3727  0.0313  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae       1.3727  0.0313  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae|g__Casp-actino5       1.0267  0.0172  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae|g__Casp-actino5|s__Casp-actino5       1.0267  0.0172  NA
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae|g__Casp-actino5|s__Casp-actino5|t__GCA_017859785.1    1.0267  0.0172  98.54
d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae|g__Ilumatobacter      0.346   0.0141  NA
....
```

There are four important columns:
1. `clade_name`: A string like `d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae` that describes the clade
2. `relative_abundance`: the taxonomic relative abundance of the clade
3. `sequence_abundance`: the sequence abundance of the clade, i.e. the % of reads assigned
4. `ANI`: this is `NA` except for at the strain level, for example, `d__Bacteria|p__Actinomycetota|c__Acidimicrobiia|o__Acidimicrobiales|f__Ilumatobacteraceae|g__Casp-actino5|s__Casp-actino5|t__GCA_017859785.1    1.0267  0.0172  98.54` has 98.54% ANI to the sample. 

## How to generate taxonomic outputs for the GTDB-R214 database

sylph currently supports the GTDB-R214 dereplicated database (i.e. the 85,205 representative genomes): see https://gtdb.ecogenomic.org/. The pre-sketched version is available here: https://storage.googleapis.com/sylph-stuff/v0.3-c200-gtdb-r214.syldb

In the `sylph/scripts/` folder, the `sylph/scripts/sylph_to_taxprof.py` can be used as follows

```sh
sylph profile sample.sylsp gtdb-r214.syldb -o result.tsv
python sylph/scripts/sylph_to_taxprof.py -s result.tsv -m sylph/scripts/gtdb_r214_metadata.tsv.gz
ls *.sylphmpa
```

The script `sylph_to_taxprof.py` requires Python and pandas. It groups all of your results by sample name, and then outputs a file called `sample.sylphmpa` with the above format for each sample. The `gtdb_r214_metadata.tsv.gz` file links the GTDB taxonomy to each genome. 

## TLDR: Custom taxonomies

Let's say you want to add genome1.fa and genome2.fa, two new MAGs not in the GTDB database, to the GTDB taxonomy. Instead of using the `gtdb_r214_metadata.tsv` file, change it to look like this by appending two new lines:

```
...
...
GCA_945889495.1	d__Bacteria;p__Desulfobacterota_B;c__Binatia;o__UBA9968;f__UBA9968;g__DP-20;s__DP-20 sp945889495
GCA_934500585.1	d__Bacteria;p__Bacillota_A;c__Clostridia;o__UBA1381;f__UBA1381;g__RQCD01;s__RQCD01 sp008668455
genome1.fa d__Archaea;(...);s__My new species name`
genome2.fa d__Bacteria;(...);g__My_genus_name;s__My species name2`
```
and use it for the `-m` option in the python script. 

**READ IF USING REFSEQ GENOMES**: **If '_genomic' is in your genome file name, e.g. GCF_002863645.1_ASM286364v1_genomic.fna.gz, use "GCF_002863645.1_ASM286364v1", instead of the whole file name in the first column.**

## Explanation 

The `gtdb_r214_metadata.tsv` file specified by the `-m` option is a file with two columns. The first column is the name of your fasta file, and the second column is a taxonomy string that looks like `d__Archaea;p__Methanobacteriota_B;c__Thermococci;o__Thermococcales;f__Thermococcaceae;g__Thermococcus_A;s__Thermococcus_A alcaliphilus`.

The `sylph_to_taxprof.py` file is really quite simple. If you're serious about creating a new taxonomy, it should be short enough to read. All it does is

1. takes each genome name in your sylph result, and finds the corresponding tax string in the metadata file. 
* WARNING: files with the string `_genomic` in them are processed differently
2. Uses the tax string information to create the `.sylphmpa` file. 
