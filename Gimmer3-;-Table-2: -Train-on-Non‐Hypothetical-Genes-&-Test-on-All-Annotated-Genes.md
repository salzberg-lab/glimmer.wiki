# Glimmer3

## Table 2:  Train on Non-Hypothetical Genes & Test on All Annotated Genes

This table shows the accuracy of Glimmer3 predictions on 30 microbial genomes from 
[RefSeq at GenBank](ftp://ftp.ncbi.nih.gov/genomes/Bacteria). For each genome the ICM model was trained on the
set of annotated genes without the word "hypothetical" in their function description, without
frameshifts or in-frame stop codons, and at least 90bp long. Both Glimmer3 and Glimmer2 were run
with the same indicated options and the results compared to a test set consisting of all annotated
genes without frameshifts or in-frame stops and at least 90bp long. The results are compared to the
Glimmer2 predictions, but without those that were:

1.  marked as "NearReject", or
2.  contained within another prediction and have a lower score than the containing prediction.

The -g option is the minimum gene length and the -o option is the maximum overlap allowed. The -g
value was obtained by finding the shortest gene in the training set. The -o value was chosen as
either the maximum overlap between genes in the training set or 110, whichever was smaller. Both
Glimmer3 and Glimmer2 were run with the same options.

"Matches" are predictions that had the same reading frame and stop codon as an annotated gene in the
test set. "Correct Starts" are predictions that are matches and also have the same start codon as
the matched gene. "Extra" are predictions that are not matches.

It is important to note that the test set here includes genes labelled as "hypothetical" whose
validity may be suspect. In fact, the annotation for some of these genomes was produced using
Glimmer2, which will artificially inflate the number of matches for that program.

[Open HTML file](nhtrain-cocmp-table.jun06.html)

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled
  as described in its readme files in order to obtain these results.
