## 5 minute tutorial

After installation, clone this repository if you have not done so and run the following.

```sh 
git clone https://github.com/bluenote-1577/sylph
cd sylph

## install sylph. see installation instructions
# cargo install --path . --root ~/.cargo
## OR
# conda install -c bioconda sylph

# sketch reads and genomes. fastq -> samples, fasta -> queries
sylph sketch test_files/o157_reads.fastq test_files/e.coli*.fa -o database

# query for ANI; *.sylqueries are queried against samples for ANI.
sylph contain o157_reads.fastq.sylsp database.syldb

# ALTERNATIVE: lazy containment without pre-sketching also works 
sylph contain test_files/*
```
There are two types of files: `*.sylqueries` and `*.sylsample`.
- **FASTQ files** are treated as **samples** and turn into `*.sylsp` 
- **FASTA files** are treated as **genomes** and turn into `*.syldb`
- For other behaviour, see the `--sample-force`, `--query-force` and `-1, -2` options. 

Genomes are aggregated into one `syldb` file, and each genome is queried against all `sylsp`s. 

You'll see something like the following

```sh
Sample_file	Genome_file	Adjusted_ANI	Eff_cov	ANI_5-95_percentile	Eff_lambda	Lambda_5-95_percentile	Median_cov	Mean_cov_geq1	Containment_ind	Naive_ANI	Contig_name
test_files/o157_reads.fastq	test_files/e.coli-o157.fasta	99.73	0.360	99.62-99.91	0.360	0.33-0.38	1	1.185	6208/21899	96.02	NZ_CP017438.1 Escherichia coli O157:H7 strain 2159 chromosome, complete genome
test_files/o157_reads.fastq	test_files/e.coli-EC590.fasta	98.25	0.319	98.04-98.54	0.319	0.29-0.34	1	1.170	3122/19330	94.29	NZ_CP016182.2 Escherichia coli strain EC590 chromosome, complete genome
test_files/o157_reads.fastq	test_files/e.coli-K12.fasta	98.16	0.327	97.97-98.48	0.327	0.29-0.35	1	1.169	3114/19485	94.26	NC_007779.1 Escherichia coli str. K-12 substr. W3110, complete sequence
```

The o157_reads.fastq is a "sample" containing only E. coli O157 with 1x coverage, 95% identity reads. We checked the containment of the database within this sample using the `contain` option. This can be interpreted as nearest-neighbour ANI searching for each genome within the database. 

1. The 3rd column gives the coverage adjusted ANI between the genome and this sample. **This is the main number you should care about**.
2. The second last column is the Naive ANI -- what you would approximately get without sylph's statistical adjustment (i.e. if you used Mash or Sourmash).

Notice the big difference between 1. and 2. This is because the reads are only 1x coverage: **MinHash k-mer methods like mash screen and sourmash give biased ANI when coverage is low**. 

However, the Eff_cov gives smaller than 1x: **this is because Eff_cov takes into account sequencing error**. Sequencing error reduces the k-mer based coverages (sequencing errors make k-mers erroneous). 

Here are the ANIs computed by [skani](https://github.com/bluenote-1577/skani) between the three genomes:

```sh
test_files/e.coli-EC590.fasta	100.00	99.39	98.14
test_files/e.coli-K12.fasta	99.39	100.00	98.09
**test_files/e.coli-o157.fasta	98.14	98.09	100.00**
```

So the ANIs should be 98.14, 98.09, and 100.0 for EC590, K12, and O157 respectively against the sample. As you can see, sylphs estimates are quite good and much more reasonable than the Naive ANI.  

### Taxonomic profiling instead of nearest neighbour ANI

In the above example, notice that querying each E. coli genome gave a high ANI value. However, only one E. coli genome is present in the sample, not all three. Thus `sylph contain` is not a taxonomic classifier; it does not tell you **what genomes** are in your sample, just **how close** your query genome is to the genomes within the sample. 

To remove this redundancy, we can use the `sylph profile` instead. 

```sh
> sylph profile test_files/*  
...
...
Sample_file	Genome_file	Taxonomic_abundance	Sequence_abundance	Adjusted_ANI	Eff_cov	ANI_5-95_percentile	Eff_lambda	Lambda_5-95_percentile	Median_cov	Mean_cov_geq1	Containment_ind	Naive_ANI	Contig_name
test_files/o157_reads.fastq	test_files/e.coli-o157.fasta	100.0000	100.0000	99.73	0.360	99.62-99.91	0.360	0.33-0.38	1	1.185	6208/21899	96.02	NZ_CP017438.1 Escherichia coli O157:H7 strain 2159 chromosome, complete genome
```

Notice the new `Sequence_abundance` and `Taxonomic_abundance` columns, which gives the relative abundances as a percentage. See https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8184642/ for how taxonomic and sequence abundance differ.

There is only 1 genome in the sample, so it has 100% abundance. 
