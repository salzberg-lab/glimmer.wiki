# Glimmer3

## Table 4: Train on long-orfs Output & Test on All Annotated Genes

This table shows the accuracy of Glimmer3 predictions on 30 microbial genomes from 
[RefSeq at GenBank](ftp://ftp.ncbi.nih.gov/genomes/Bacteria). The ICM training data for the Glimmer3 runs was
obtained by:

1.  running the Glimmer3 version of the *long-orfs* program (with -t 1.15 option) to find an initial
    set of orfs
2.  building an ICM for those orfs and running Glimmer3
3.  using these initial Glimmer3 predictions to determine start codon frequency and find a
    ribosome-binding site model.

The Glimmer2 training data was created by running the Glimmer2 version of the *long-orfs* program.

Both Glimmer3 and Glimmer2 were run with the same indicated options and the results compared to a
test set consisting of all annotated genes without frameshifts or in-frame stops and at least 90bp
long. Note that many genes in this test set are hypothetical, which often means the only evidence
for them is that they were predicted by a gene-finding program (which in many cases was Glimmer2).
It comes as no surprise, therefore, that for many genomes Glimmer3 has fewer matches than Glimmer2.

Glimmer2 predictions were filtered to remove those:

1.  marked as "NearReject", or
2.  contained within another prediction and having a lower score than the containing prediction.

The -g option is the minimum gene length and the -o option is the maximum overlap allowed. The -g
value was obtained by finding the shortest gene in the test set. The -o value was chosen as either
the maximum overlap between genes in the test set or 110, whichever was smaller.

"Matches" are predictions that had the same reading frame and stop codon as an annotated gene in the
test set. "Correct Starts" are predictions that are matches and also have the same start codon as
the matched gene. "Extra" are predictions that are not matches.

The columns labelled "*vs.* Glimmer2.13" are the Glimmer3 value minus the corresponding Glimmer2.13
value. For example, an entry of "+2" in the "Matches" column means that Glimmer3 had 2 more matches
than Glimmer2.13 on the genome for that row.

[Open HTML file](lotrain-cocmp-table.jun22.html)

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled
  as described in its readme files in order to obtain these results.
