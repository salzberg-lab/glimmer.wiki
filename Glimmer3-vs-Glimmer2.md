# Glimmer3 vs Glimmer2

This page describes the differences between Glimmer version 2.13 and Glimmer version 3, and also
gives some results comparing the performance of the two versions.  
  
# What Changed from Glimmer2 to Glimmer3

Glimmer3 makes several algorithmic changes to reduce the number of false positive predictions and to
improve the accuracy of start-site predictions. Changes also have been made in some program
parameters and options, and in output formats. Some specific differences are:

1.  Glimmer2 used a set of rules to attempt to resolve overlaps between candidate orfs. When the
    overlap could not be resolved, both orfs were included in the prediction list, resulting in a
    high false-positive rate.  
    Glimmer3 uses a dynamic programming algorithm to select the highest-scoring set of predictions
    consistent with the maximimum allowed overlap. This reduces the number of false positive
    predictions with little or no increase in the number of false negative predictions.
2.  Glimmer3 scores orfs in the reverse direction, *i.e.*, from stop to start. This improves the
    accuracy of scores near the start codon because the trailing context of the ICM is within the
    coding region.
3.  The **long-orfs** program now uses an amino-acid distribution model to filter the set of
    candidate orfs before a set of long, non-overlapping orfs is selected.
4.  The **make** system and directory structure has been revised to separate source, object and
    executable files.
5.  Program options are now specified before required parameters (Unix style), rather than after
    (DOS style).
6.  The **glimmer3** program produces two separate output files: a **.detail** file with information
    about all orfs (like the first part of Glimmer2 output); and a **.predict** file containing just
    the final predictions (like the last part of Glimmer2 output). **glimmer3** requires a third
    parameter which is used to prefix the names of these files.
7.  Glimmer3 prediction coordinates now include the stop codon, and hence will differ from Glimmer2
    values by 3.
8.  The **glimmer3** program will process a multi-fasta sequence file. The outputs for each sequence
    are preceded by the fasta-header line in both the **.detail** and **.predict** files.

For more information on Glimmer3 see the [Version 3.02 Release Notes](ftp://ftp.ccb.jhu.edu/pub/software/glimmer+/glim302notes.pdf)

# Glimmer3 vs. Glimmer2.13 Accuracy

Below are links to some comparisons of the results of Glimmer3 and Glimmer2 on 30 microbial genomes
from [RefSeq at GenBank](ftp://ftp.ncbi.nih.gov/genomes/Bacteria).

1.  [Table 1.](g3.table1.jun01) Probability models trained on genes with annotated function.
    Predictions compared to the same set.
2.  [Table 2.](g3.table2.jun01) Probability models trained on genes with annotated function.
    Predictions compared to *all* annotated genes.
3.  [Table 3.](g3.table3.jun01) Probability models trained on the output of the **long-orfs**
    program. Predictions compared to genes with annotated function.
4.  [Table 4.](g3.table4.jun01) Probability models trained on the output of the **long-orfs**
    program. Predictions compared to *all* annotated genes.
5.  [Table 5.](g3.table5.jun01) Glimmer2.13 **long-orfs** output and Glimmer3 **long-orfs**
    output compared to all annotated genes.
  

# Obtaining Glimmer

Glimmer is [OSI Certified Open Source Software](https://www.opensource.org/docs/definition.php) .
[<img src="/img/osi-certified-60x50.png" style="vertical-align:middle;" height="50" />](https://www.opensource.org/docs/definition.php)

Click here for [Glimmer3.02](Home).  
Click here for [Glimmer2.13](Glimmer2).

# References

For descriptions of the three major versions of Glimmer see our papers:

- S. Salzberg, A. Delcher, S. Kasif, and O. White. 
  [Microbial gene identification using interpolated Markov models](https://ccb.jhu.edu/papers/glimmer-nar.pdf), *Nucleic Acids Research* 26:2 (1998), 544-548.
- A.L. Delcher, D. Harmon, S. Kasif, O. White, and S.L. Salzberg. 
  [Improved microbial gene identification with GLIMMER](https://ccb.jhu.edu/papers/glimmer2.pdf), *Nucleic Acids Research* 27:23 (1999),
  4636-4641.
- A.L. Delcher, K.A. Bratke, E.C. Powers, and S.L. Salzberg. 
  [Identifying bacterial genes and endosymbiont DNA with Glimmer](https://ccb.jhu.edu/papers/glimmer3.pdf), *Bioinformatics* 23:6 (2007), 673-679.

# Acknowledgements

Glimmer is currently supported by the [National Library of Medicine](https://www.nlm.nih.gov) at NIH
under grant R01-LM007938. It was previously supported by the [National Science Foundation](https://www.nsf.gov/) 
under grants IRI-9530462 and IIS-9902923, and by the 
[National Institutes of Health](https://www.nih.gov/) under grant R01-LM06845.
