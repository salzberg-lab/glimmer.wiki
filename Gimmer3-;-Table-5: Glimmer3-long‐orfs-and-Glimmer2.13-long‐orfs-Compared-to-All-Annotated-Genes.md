# Glimmer3

## Table 5: Glimmer3 long-orfs and Glimmer2.13 long-orfs Compared to All Annotated Genes

This table compares the accuracy of the outputs of the Glimmer3 version of the **long-orfs** program
with the output of Glimmer2.13 **long-orfs**. Program **long-orfs** is used to create a set of orfs
that can be used to train the ICM model used by the main Glimmer gene-prediction program. The 30
microbial genomes were obtained from [RefSeq at GenBank](ftp://ftp.ncbi.nih.gov/genomes/Bacteria).
The test set of genes was all annotated genes at least 90bp long, without frameshifts or in-frame
stops.

Both versions of long-orfs were run in default mode, *i.e.*, they both computed the orf length *L*
that maximized the number of non-overlapping orfs of length *L* or greater. The Glimmer3 version of
**long-orfs** was run with a "-t 1.15" option to first filter the set of candidate orfs based on
amino-acid composition before computing *L*. For high-GC genomes in particular, this results in a
much larger training set of orfs.

"Matches" are predictions that had the same reading frame and stop codon as an annotated gene in the
test set. "Extra" are predictions that are not matches. Start-codon information is not included in
this table because the **long-orfs** programs automatically choose the most upstream start codon.

The columns labelled "*G3 vs.* G2.13" are the Glimmer3 value minus the corresponding Glimmer2.13
value. For example, an entry of "+2" in the "Matches" column means that Glimmer3 had 2 more matches
than Glimmer2.13 on the genome for that row.

[Open HTML file](newlo-v-oldlo.table.jun06.html)
