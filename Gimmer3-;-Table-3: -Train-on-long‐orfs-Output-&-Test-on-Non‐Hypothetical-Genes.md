# Glimmer3

## Table 3:  Train on long-orfs Output & Test on Non-Hypothetical Genes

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
test set consisting of all annotated genes without the word "hypothetical" in their function
description, without frameshifts or in-frame stops and at least 90bp long. Glimmer2 predictions were
filtered to remove those:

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

It is important to note that the test set here includes genes labelled as "hypothetical" whose
validity may be suspect. In fact, the annotation for some of these genomes was produced using
Glimmer2, which will artificially inflate the number of matches for that program.


<table border="1" cellspacing="1" cellpadding="2" align=center>
  <tr>
    <td colspan="4" align="center">Genome</td>
    <td colspan="5" align="center">Glimmer3 Predictions</td>
    <td colspan="3" align="center"><em>vs.</em> Glimmer2.13</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td align="center">Organism</td>
    <td align="center">Length</td>
    <td align="center">GC%</td>
    <td align="center"># Genes</td>
    <td colspan="2" align="center">Matches</td>
    <td colspan="2" align="center">Correct Starts</td>
    <td align="center">Extra</td>
    <td align="center">Matches</td>
    <td align="center">Correct Starts</td>
    <td align="center">Extra</td>
    <td align="center">Options</td>
  </tr>
  <tr>
    <td align="left"><em>Archaeoglobus fulgidus</em></td>
    <td align="right">2.18Mb</td>
    <td align="right">48.6</td>
    <td align="right">1165</td>
    <td align="right">1161</td>
    <td align="right"> 99.7%</td>
    <td align="right">873</td>
    <td align="right">74.9%</td>
    <td align="right">1332</td>
    <td align="right">-2</td>
    <td align="right">-34</td>
    <td align="right">-64</td>
    <td align="left"> -g 141 -o 67</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus anthracis</em></td>
    <td align="right">5.23Mb</td>
    <td align="right">35.4</td>
    <td align="right">3132</td>
    <td align="right">3125</td>
    <td align="right"> 99.8%</td>
    <td align="right">2751</td>
    <td align="right">87.8%</td>
    <td align="right">2419</td>
    <td align="right">-1</td>
    <td align="right">+752</td>
    <td align="right">-144</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus subtilis</em></td>
    <td align="right">4.21Mb</td>
    <td align="right">43.5</td>
    <td align="right">1576</td>
    <td align="right">1562</td>
    <td align="right"> 99.1%</td>
    <td align="right">1391</td>
    <td align="right">88.3%</td>
    <td align="right">3020</td>
    <td align="right">+3</td>
    <td align="right">+421</td>
    <td align="right">-724</td>
    <td align="left"> -g 102 -o 93</td>
  </tr>
  <tr>
    <td align="left"><em>Campylobacter jejuni</em></td>
    <td align="right">1.78Mb</td>
    <td align="right">30.3</td>
    <td align="right">1233</td>
    <td align="right">1233</td>
    <td align="right"> 100.0%</td>
    <td align="right">1150</td>
    <td align="right">93.3%</td>
    <td align="right">679</td>
    <td align="right">+1</td>
    <td align="right">+128</td>
    <td align="right">-70</td>
    <td align="left">   -g 111 -o 104</td>
  </tr>
  <tr>
    <td align="left"><em>Carboxydothermus hydrogenoformans</em></td>
    <td align="right">2.40Mb</td>
    <td align="right">42.0</td>
    <td align="right">1753</td>
    <td align="right">1750</td>
    <td align="right"> 99.8%</td>
    <td align="right">1580</td>
    <td align="right">90.1%</td>
    <td align="right">881</td>
    <td align="right">+5</td>
    <td align="right">+427</td>
    <td align="right">-216</td>
    <td align="left">-g 111 -o 70</td>
  </tr>
  <tr>
    <td align="left"><em>Caulobacter crescentus</em></td>
    <td align="right">4.02Mb</td>
    <td align="right">67.2</td>
    <td align="right">2192</td>
    <td align="right">2187</td>
    <td align="right"> 99.8%</td>
    <td align="right">1546</td>
    <td align="right">70.5%</td>
    <td align="right">1582</td>
    <td align="right">+4</td>
    <td align="right">+75</td>
    <td align="right">-866</td>
    <td align="left">-g 123 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Chlorobium tepidum</em></td>
    <td align="right">2.15Mb</td>
    <td align="right">56.5</td>
    <td align="right">1292</td>
    <td align="right">1289</td>
    <td align="right"> 99.8%</td>
    <td align="right">934</td>
    <td align="right">72.3%</td>
    <td align="right">835</td>
    <td align="right">+3</td>
    <td align="right">+26</td>
    <td align="right">-400</td>
    <td align="left">  -g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Clostridium perfringens</em></td>
    <td align="right">3.03Mb</td>
    <td align="right">28.6</td>
    <td align="right">1504</td>
    <td align="right">1501</td>
    <td align="right"> 99.8%</td>
    <td align="right">1383</td>
    <td align="right">92.0%</td>
    <td align="right">1192</td>
    <td align="right">-1</td>
    <td align="right">+267</td>
    <td align="right">-20</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Colwellia psychrerythraea</em></td>
    <td align="right">5.37Mb</td>
    <td align="right">38.0</td>
    <td align="right">3063</td>
    <td align="right">3057</td>
    <td align="right"> 99.8%</td>
    <td align="right">2625</td>
    <td align="right">85.7%</td>
    <td align="right">1756</td>
    <td align="right">-2</td>
    <td align="right">+395</td>
    <td align="right">-292</td>
    <td align="left">-g 93 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Dehalococcoides ethenogenes</em></td>
    <td align="right">1.47Mb</td>
    <td align="right">48.9</td>
    <td align="right">1069</td>
    <td align="right">1049</td>
    <td align="right"> 98.1%</td>
    <td align="right">903</td>
    <td align="right">84.5%</td>
    <td align="right">521</td>
    <td align="right">+5</td>
    <td align="right">+134</td>
    <td align="right">-59</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Escherichia coli</em></td>
    <td align="right">4.64Mb</td>
    <td align="right">50.8</td>
    <td align="right">3603</td>
    <td align="right">3534</td>
    <td align="right"> 98.1%</td>
    <td align="right">3112</td>
    <td align="right">86.4%</td>
    <td align="right">1002</td>
    <td align="right">+11</td>
    <td align="right">+784</td>
    <td align="right">-843</td>
    <td align="left">     -g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Geobacter sulfurreducens</em></td>
    <td align="right">3.81Mb</td>
    <td align="right">60.9</td>
    <td align="right">2351</td>
    <td align="right">2337</td>
    <td align="right"> 99.4%</td>
    <td align="right">1933</td>
    <td align="right">82.2%</td>
    <td align="right">1165</td>
    <td align="right">+7</td>
    <td align="right">+575</td>
    <td align="right">-734</td>
    <td align="left">-g 126 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Haemophilus influenzae</em></td>
    <td align="right">1.83Mb</td>
    <td align="right">38.1</td>
    <td align="right">1170</td>
    <td align="right">1169</td>
    <td align="right"> 99.9%</td>
    <td align="right">1046</td>
    <td align="right">89.4%</td>
    <td align="right">657</td>
    <td align="right">-1</td>
    <td align="right">+125</td>
    <td align="right">-125</td>
    <td align="left">-g 111 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Helicobacter pylori</em></td>
    <td align="right">1.67Mb</td>
    <td align="right">38.9</td>
    <td align="right">915</td>
    <td align="right">910</td>
    <td align="right"> 99.5%</td>
    <td align="right">795</td>
    <td align="right">86.9%</td>
    <td align="right">788</td>
    <td align="right">+2</td>
    <td align="right">+57</td>
    <td align="right">-103</td>
    <td align="left">   -g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Listeria monocytogenes</em></td>
    <td align="right">2.91Mb</td>
    <td align="right">38.0</td>
    <td align="right">1966</td>
    <td align="right">1961</td>
    <td align="right"> 99.7%</td>
    <td align="right">1778</td>
    <td align="right">90.4%</td>
    <td align="right">871</td>
    <td align="right">+1</td>
    <td align="right">+429</td>
    <td align="right">-54</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Methylococcus capsulatus</em></td>
    <td align="right">3.30Mb</td>
    <td align="right">63.6</td>
    <td align="right">2015</td>
    <td align="right">2006</td>
    <td align="right"> 99.6%</td>
    <td align="right">1532</td>
    <td align="right">76.0%</td>
    <td align="right">1303</td>
    <td align="right">+13</td>
    <td align="right">+365</td>
    <td align="right">-931</td>
    <td align="left">-g 93 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Mycobacterium tuberculosis</em></td>
    <td align="right">4.40Mb</td>
    <td align="right">65.6</td>
    <td align="right">2217</td>
    <td align="right">2201</td>
    <td align="right"> 99.3%</td>
    <td align="right">1465</td>
    <td align="right">66.1%</td>
    <td align="right">2176</td>
    <td align="right">-2</td>
    <td align="right">+38</td>
    <td align="right">-719</td>
    <td align="left">-g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Neisseria meningitidis</em></td>
    <td align="right">2.27Mb</td>
    <td align="right">51.5</td>
    <td align="right">1232</td>
    <td align="right">1214</td>
    <td align="right"> 98.5%</td>
    <td align="right">978</td>
    <td align="right">79.4%</td>
    <td align="right">1578</td>
    <td align="right">+4</td>
    <td align="right">+208</td>
    <td align="right">-854</td>
    <td align="left">-g 93 -o 89</td>
  </tr>
  <tr>
    <td align="left"><em>Porphyromonas gingivalis</em></td>
    <td align="right">2.34Mb</td>
    <td align="right">48.3</td>
    <td align="right">1200</td>
    <td align="right">1196</td>
    <td align="right"> 99.7%</td>
    <td align="right">894</td>
    <td align="right">74.5%</td>
    <td align="right">995</td>
    <td align="right">+2</td>
    <td align="right">+57</td>
    <td align="right">-361</td>
    <td align="left">-g 114 -o 62</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas fluorescens</em></td>
    <td align="right">7.07Mb</td>
    <td align="right">63.3</td>
    <td align="right">4535</td>
    <td align="right">4510</td>
    <td align="right"> 99.4%</td>
    <td align="right">3598</td>
    <td align="right">79.3%</td>
    <td align="right">1953</td>
    <td align="right">+35</td>
    <td align="right">+895</td>
    <td align="right">-2359</td>
    <td align="left">-g 108 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas putida</em></td>
    <td align="right">6.18Mb</td>
    <td align="right">61.5</td>
    <td align="right">3633</td>
    <td align="right">3600</td>
    <td align="right"> 99.1%</td>
    <td align="right">2825</td>
    <td align="right">77.8%</td>
    <td align="right">2026</td>
    <td align="right">-10</td>
    <td align="right">+482</td>
    <td align="right">-1593</td>
    <td align="left">   -g 114 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Ralstonia solanacearum</em></td>
    <td align="right">3.72Mb</td>
    <td align="right">67.0</td>
    <td align="right">2512</td>
    <td align="right">2485</td>
    <td align="right"> 98.9%</td>
    <td align="right">2028</td>
    <td align="right">80.7%</td>
    <td align="right">1183</td>
    <td align="right">+341</td>
    <td align="right">+1044</td>
    <td align="right">-2184</td>
    <td align="left">-g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Staphylococcus epidermidis</em></td>
    <td align="right">2.62Mb</td>
    <td align="right">32.1</td>
    <td align="right">1650</td>
    <td align="right">1646</td>
    <td align="right"> 99.8%</td>
    <td align="right">1514</td>
    <td align="right">91.8%</td>
    <td align="right">791</td>
    <td align="right">+8</td>
    <td align="right">+358</td>
    <td align="right">-32</td>
    <td align="left">-g 111 -o 75</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus agalactiae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">35.6</td>
    <td align="right">1441</td>
    <td align="right">1436</td>
    <td align="right"> 99.7%</td>
    <td align="right">1326</td>
    <td align="right">92.0%</td>
    <td align="right">706</td>
    <td align="right">+4</td>
    <td align="right">+250</td>
    <td align="right">-22</td>
    <td align="left">-g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus pneumoniae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">39.7</td>
    <td align="right">1359</td>
    <td align="right">1346</td>
    <td align="right"> 99.0%</td>
    <td align="right">1203</td>
    <td align="right">88.5%</td>
    <td align="right">850</td>
    <td align="right">-1</td>
    <td align="right">+164</td>
    <td align="right">-51</td>
    <td align="left">-g 114 -o 47</td>
  </tr>
  <tr>
    <td align="left"><em>Thermotoga maritima</em></td>
    <td align="right">1.86Mb</td>
    <td align="right">46.2</td>
    <td align="right">1092</td>
    <td align="right">1086</td>
    <td align="right"> 99.5%</td>
    <td align="right">881</td>
    <td align="right">80.7%</td>
    <td align="right">820</td>
    <td align="right">-2</td>
    <td align="right">+104</td>
    <td align="right">-120</td>
    <td align="left"> -g 114 -o 56</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema denticola</em></td>
    <td align="right">2.84Mb</td>
    <td align="right">37.9</td>
    <td align="right">1463</td>
    <td align="right">1457</td>
    <td align="right"> 99.6%</td>
    <td align="right">1309</td>
    <td align="right">89.5%</td>
    <td align="right">1233</td>
    <td align="right">+1</td>
    <td align="right">+268</td>
    <td align="right">-207</td>
    <td align="left">-g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema pallidum</em></td>
    <td align="right">1.14Mb</td>
    <td align="right">52.8</td>
    <td align="right">575</td>
    <td align="right">567</td>
    <td align="right"> 98.6%</td>
    <td align="right">391</td>
    <td align="right">68.0%</td>
    <td align="right">567</td>
    <td align="right">-2</td>
    <td align="right">+50</td>
    <td align="right">-281</td>
    <td align="left"> -g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Ureaplasma parvum</em></td>
    <td align="right">0.75Mb</td>
    <td align="right">25.5</td>
    <td align="right">327</td>
    <td align="right">324</td>
    <td align="right"> 99.1%</td>
    <td align="right">295</td>
    <td align="right">90.2%</td>
    <td align="right">297</td>
    <td align="right">-1</td>
    <td align="right">+21</td>
    <td align="right">-11</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Wolbachia endosymbiont</em></td>
    <td align="right">1.08Mb</td>
    <td align="right">34.2</td>
    <td align="right">628</td>
    <td align="right">622</td>
    <td align="right"> 99.0%</td>
    <td align="right">517</td>
    <td align="right">82.3%</td>
    <td align="right">559</td>
    <td align="right">0</td>
    <td align="right">+37</td>
    <td align="right">-86</td>
    <td align="left">-g 126 -o 30</td>
  </tr>
  <tr>
    <td colspan="4" align="right">Averages:&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">99.4%</td>
    <td>&nbsp;</td>
    <td align="right">83.1%</td>
    <td>&nbsp;</td>
    <td align="right">+14.2</td>
    <td align="right">+296</td>
    <td align="right">-484</td>
    <td>&nbsp;</td>
  </tr>
</table>

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled
  as described in its readme files in order to obtain these results.
