# Glimmer3

## Table 1:  Train & Test on Non-Hypothetical Genes

This table shows the accuracy of Glimmer3 predictions on 30 microbial genomes from 
[RefSeq at GenBank](ftp://ftp.ncbi.nih.gov/genomes/Bacteria). For each genome the set of genes is those without
the word "hypothetical" in their function description, without frameshifts or in-frame stop codons,
and at least 90bp long. The ICM model was trained on these genes and then Glimmer3 was run with the
indicated options. The results are compared to the Glimmer2 predictions, but without those that
were:

1.  marked as "NearReject", or
2.  contained within another prediction and have a lower score than the containing prediction.

The -g option is the minimum gene length and the -o option is the maximum overlap allowed. The -g
value was obtained by finding the shortest gene in the training set. The -o value was chosen as
either the maximum overlap between genes in the training set or 110, whichever was smaller. Both
Glimmer3 and Glimmer2 were run with the same options.

"Matches" are predictions that had the same reading frame and stop codon as an annotated gene in the
test set. "Correct Starts" are predictions that are matches and also have the same start codon as
the matched gene. "Extra" are predictions that are not matches. Note that many of these would match
genes labelled "hypothetical" that were excluded from the test set.

The columns labelled "*vs.* Glimmer2.13" are the Glimmer3 value minus the corresponding Glimmer2.13
value. For example, an entry of "+2" in the "Matches" column means that Glimmer3 had 2 more matches
than Glimmer2.13 on the genome for that row.

[Open HTML file](nhtrain-nhcmp-table.jun06.html)  
<iframe src="nhtrain-nhcmp-table.jun06.html" width="100%" height="600"></iframe>

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled

  as described in its readme files in order to obtain these results.
