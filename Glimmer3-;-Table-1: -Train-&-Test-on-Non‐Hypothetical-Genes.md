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
    <td align="right">1162</td>
    <td align="right"> 99.7%</td>
    <td align="right">875</td>
    <td align="right">75.1%</td>
    <td align="right">1305</td>
    <td align="right">-2</td>
    <td align="right">-33</td>
    <td align="right">-62</td>
    <td align="left"> -g 141 -o 67</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus anthracis</em></td>
    <td align="right">5.23Mb</td>
    <td align="right">35.4</td>
    <td align="right">3132</td>
    <td align="right">3129</td>
    <td align="right"> 99.9%</td>
    <td align="right">2768</td>
    <td align="right">88.4%</td>
    <td align="right">2340</td>
    <td align="right">0</td>
    <td align="right">+763</td>
    <td align="right">-72</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus subtilis</em></td>
    <td align="right">4.21Mb</td>
    <td align="right">43.5</td>
    <td align="right">1576</td>
    <td align="right">1567</td>
    <td align="right"> 99.4%</td>
    <td align="right">1429</td>
    <td align="right">90.7%</td>
    <td align="right">2879</td>
    <td align="right">+3</td>
    <td align="right">+449</td>
    <td align="right">-515</td>
    <td align="left"> -g 102 -o 93</td>
  </tr>
  <tr>
    <td align="left"><em>Campylobacter jejuni</em></td>
    <td align="right">1.78Mb</td>
    <td align="right">30.3</td>
    <td align="right">1233</td>
    <td align="right">1233</td>
    <td align="right"> 100.0%</td>
    <td align="right">1149</td>
    <td align="right">93.2%</td>
    <td align="right">668</td>
    <td align="right">0</td>
    <td align="right">+124</td>
    <td align="right">-63</td>
    <td align="left">   -g 111 -o 104</td>
  </tr>
  <tr>
    <td align="left"><em>Carboxydothermus hydrogenoformans</em></td>
    <td align="right">2.40Mb</td>
    <td align="right">42.0</td>
    <td align="right">1753</td>
    <td align="right">1752</td>
    <td align="right"> 99.9%</td>
    <td align="right">1590</td>
    <td align="right">90.7%</td>
    <td align="right">865</td>
    <td align="right">0</td>
    <td align="right">+428</td>
    <td align="right">-192</td>
    <td align="left">-g 111 -o 70</td>
  </tr>
  <tr>
    <td align="left"><em>Caulobacter crescentus</em></td>
    <td align="right">4.02Mb</td>
    <td align="right">67.2</td>
    <td align="right">2192</td>
    <td align="right">2187</td>
    <td align="right"> 99.8%</td>
    <td align="right">1552</td>
    <td align="right">70.8%</td>
    <td align="right">1559</td>
    <td align="right">+10</td>
    <td align="right">+73</td>
    <td align="right">-198</td>
    <td align="left">-g 123 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Chlorobium tepidum</em></td>
    <td align="right">2.15Mb</td>
    <td align="right">56.5</td>
    <td align="right">1292</td>
    <td align="right">1289</td>
    <td align="right"> 99.8%</td>
    <td align="right">949</td>
    <td align="right">73.5%</td>
    <td align="right">765</td>
    <td align="right">+2</td>
    <td align="right">+35</td>
    <td align="right">-188</td>
    <td align="left">  -g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Clostridium perfringens</em></td>
    <td align="right">3.03Mb</td>
    <td align="right">28.6</td>
    <td align="right">1504</td>
    <td align="right">1503</td>
    <td align="right"> 99.9%</td>
    <td align="right">1385</td>
    <td align="right">92.1%</td>
    <td align="right">1178</td>
    <td align="right">+1</td>
    <td align="right">+269</td>
    <td align="right">-12</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Colwellia psychrerythraea</em></td>
    <td align="right">5.37Mb</td>
    <td align="right">38.0</td>
    <td align="right">3063</td>
    <td align="right">3060</td>
    <td align="right"> 99.9%</td>
    <td align="right">2663</td>
    <td align="right">86.9%</td>
    <td align="right">1714</td>
    <td align="right">-1</td>
    <td align="right">+422</td>
    <td align="right">-243</td>
    <td align="left">-g 93 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Dehalococcoides ethenogenes</em></td>
    <td align="right">1.47Mb</td>
    <td align="right">48.9</td>
    <td align="right">1069</td>
    <td align="right">1059</td>
    <td align="right"> 99.1%</td>
    <td align="right">929</td>
    <td align="right">86.9%</td>
    <td align="right">483</td>
    <td align="right">+2</td>
    <td align="right">+146</td>
    <td align="right">-44</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Escherichia coli</em></td>
    <td align="right">4.64Mb</td>
    <td align="right">50.8</td>
    <td align="right">3603</td>
    <td align="right">3553</td>
    <td align="right"> 98.6%</td>
    <td align="right">3150</td>
    <td align="right">87.4%</td>
    <td align="right">913</td>
    <td align="right">+15</td>
    <td align="right">+806</td>
    <td align="right">-593</td>
    <td align="left">     -g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Geobacter sulfurreducens</em></td>
    <td align="right">3.81Mb</td>
    <td align="right">60.9</td>
    <td align="right">2351</td>
    <td align="right">2340</td>
    <td align="right"> 99.5%</td>
    <td align="right">1974</td>
    <td align="right">84.0%</td>
    <td align="right">1091</td>
    <td align="right">+13</td>
    <td align="right">+617</td>
    <td align="right">-366</td>
    <td align="left">-g 126 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Haemophilus influenzae</em></td>
    <td align="right">1.83Mb</td>
    <td align="right">38.1</td>
    <td align="right">1170</td>
    <td align="right">1170</td>
    <td align="right"> 100.0%</td>
    <td align="right">1054</td>
    <td align="right">90.1%</td>
    <td align="right">639</td>
    <td align="right">0</td>
    <td align="right">+130</td>
    <td align="right">-109</td>
    <td align="left">-g 111 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Helicobacter pylori</em></td>
    <td align="right">1.67Mb</td>
    <td align="right">38.9</td>
    <td align="right">915</td>
    <td align="right">914</td>
    <td align="right"> 99.9%</td>
    <td align="right">805</td>
    <td align="right">88.0%</td>
    <td align="right">765</td>
    <td align="right">+1</td>
    <td align="right">+57</td>
    <td align="right">-92</td>
    <td align="left">   -g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Listeria monocytogenes</em></td>
    <td align="right">2.91Mb</td>
    <td align="right">38.0</td>
    <td align="right">1966</td>
    <td align="right">1965</td>
    <td align="right"> 99.9%</td>
    <td align="right">1797</td>
    <td align="right">91.4%</td>
    <td align="right">845</td>
    <td align="right">0</td>
    <td align="right">+442</td>
    <td align="right">-48</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Methylococcus capsulatus</em></td>
    <td align="right">3.30Mb</td>
    <td align="right">63.6</td>
    <td align="right">2015</td>
    <td align="right">2005</td>
    <td align="right"> 99.5%</td>
    <td align="right">1542</td>
    <td align="right">76.5%</td>
    <td align="right">1231</td>
    <td align="right">+21</td>
    <td align="right">+384</td>
    <td align="right">-317</td>
    <td align="left">-g 93 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Mycobacterium tuberculosis</em></td>
    <td align="right">4.40Mb</td>
    <td align="right">65.6</td>
    <td align="right">2217</td>
    <td align="right">2205</td>
    <td align="right"> 99.5%</td>
    <td align="right">1493</td>
    <td align="right">67.3%</td>
    <td align="right">2104</td>
    <td align="right">+3</td>
    <td align="right">+46</td>
    <td align="right">-369</td>
    <td align="left">-g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Neisseria meningitidis</em></td>
    <td align="right">2.27Mb</td>
    <td align="right">51.5</td>
    <td align="right">1232</td>
    <td align="right">1217</td>
    <td align="right"> 98.8%</td>
    <td align="right">1042</td>
    <td align="right">84.6%</td>
    <td align="right">1329</td>
    <td align="right">+2</td>
    <td align="right">+258</td>
    <td align="right">-585</td>
    <td align="left">-g 93 -o 89</td>
  </tr>
  <tr>
    <td align="left"><em>Porphyromonas gingivalis</em></td>
    <td align="right">2.34Mb</td>
    <td align="right">48.3</td>
    <td align="right">1200</td>
    <td align="right">1198</td>
    <td align="right"> 99.8%</td>
    <td align="right">933</td>
    <td align="right">77.8%</td>
    <td align="right">887</td>
    <td align="right">0</td>
    <td align="right">+84</td>
    <td align="right">-241</td>
    <td align="left">-g 114 -o 62</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas fluorescens</em></td>
    <td align="right">7.07Mb</td>
    <td align="right">63.3</td>
    <td align="right">4535</td>
    <td align="right">4503</td>
    <td align="right"> 99.3%</td>
    <td align="right">3577</td>
    <td align="right">78.9%</td>
    <td align="right">1871</td>
    <td align="right">+10</td>
    <td align="right">+881</td>
    <td align="right">-716</td>
    <td align="left">-g 108 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas putida</em></td>
    <td align="right">6.18Mb</td>
    <td align="right">61.5</td>
    <td align="right">3633</td>
    <td align="right">3596</td>
    <td align="right"> 99.0%</td>
    <td align="right">2825</td>
    <td align="right">77.8%</td>
    <td align="right">1916</td>
    <td align="right">+13</td>
    <td align="right">+491</td>
    <td align="right">-599</td>
    <td align="left">   -g 114 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Ralstonia solanacearum</em></td>
    <td align="right">3.72Mb</td>
    <td align="right">67.0</td>
    <td align="right">2512</td>
    <td align="right">2487</td>
    <td align="right"> 99.0%</td>
    <td align="right">2061</td>
    <td align="right">82.0%</td>
    <td align="right">1077</td>
    <td align="right">+57</td>
    <td align="right">+760</td>
    <td align="right">-328</td>
    <td align="left">-g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Staphylococcus epidermidis</em></td>
    <td align="right">2.62Mb</td>
    <td align="right">32.1</td>
    <td align="right">1650</td>
    <td align="right">1649</td>
    <td align="right"> 99.9%</td>
    <td align="right">1511</td>
    <td align="right">91.6%</td>
    <td align="right">771</td>
    <td align="right">+1</td>
    <td align="right">+345</td>
    <td align="right">-40</td>
    <td align="left">-g 111 -o 75</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus agalactiae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">35.6</td>
    <td align="right">1441</td>
    <td align="right">1438</td>
    <td align="right"> 99.8%</td>
    <td align="right">1336</td>
    <td align="right">92.7%</td>
    <td align="right">683</td>
    <td align="right">+3</td>
    <td align="right">+258</td>
    <td align="right">-24</td>
    <td align="left">-g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus pneumoniae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">39.7</td>
    <td align="right">1359</td>
    <td align="right">1355</td>
    <td align="right"> 99.7%</td>
    <td align="right">1214</td>
    <td align="right">89.3%</td>
    <td align="right">780</td>
    <td align="right">+1</td>
    <td align="right">+169</td>
    <td align="right">-52</td>
    <td align="left">-g 114 -o 47</td>
  </tr>
  <tr>
    <td align="left"><em>Thermotoga maritima</em></td>
    <td align="right">1.86Mb</td>
    <td align="right">46.2</td>
    <td align="right">1092</td>
    <td align="right">1090</td>
    <td align="right"> 99.8%</td>
    <td align="right">892</td>
    <td align="right">81.7%</td>
    <td align="right">804</td>
    <td align="right">-1</td>
    <td align="right">+105</td>
    <td align="right">-118</td>
    <td align="left"> -g 114 -o 56</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema denticola</em></td>
    <td align="right">2.84Mb</td>
    <td align="right">37.9</td>
    <td align="right">1463</td>
    <td align="right">1463</td>
    <td align="right"> 100.0%</td>
    <td align="right">1332</td>
    <td align="right">91.0%</td>
    <td align="right">1210</td>
    <td align="right">+3</td>
    <td align="right">+286</td>
    <td align="right">-168</td>
    <td align="left">-g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema pallidum</em></td>
    <td align="right">1.14Mb</td>
    <td align="right">52.8</td>
    <td align="right">575</td>
    <td align="right">572</td>
    <td align="right"> 99.5%</td>
    <td align="right">425</td>
    <td align="right">73.9%</td>
    <td align="right">557</td>
    <td align="right">-1</td>
    <td align="right">+75</td>
    <td align="right">-257</td>
    <td align="left"> -g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Ureaplasma parvum</em></td>
    <td align="right">0.75Mb</td>
    <td align="right">25.5</td>
    <td align="right">327</td>
    <td align="right">327</td>
    <td align="right"> 100.0%</td>
    <td align="right">300</td>
    <td align="right">91.7%</td>
    <td align="right">293</td>
    <td align="right">+1</td>
    <td align="right">+25</td>
    <td align="right">-17</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Wolbachia endosymbiont</em></td>
    <td align="right">1.08Mb</td>
    <td align="right">34.2</td>
    <td align="right">628</td>
    <td align="right">627</td>
    <td align="right"> 99.8%</td>
    <td align="right">528</td>
    <td align="right">84.1%</td>
    <td align="right">537</td>
    <td align="right">0</td>
    <td align="right">+40</td>
    <td align="right">-99</td>
    <td align="left">-g 126 -o 30</td>
  </tr>
  <tr>
    <td colspan="4" align="right">Averages:&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">99.6%</td>
    <td>&nbsp;</td>
    <td align="right">84.3%</td>
    <td>&nbsp;</td>
    <td align="right">+5.2</td>
    <td align="right">+297</td>
    <td align="right">-224</td>
    <td>&nbsp;</td>
  </tr>
</table>

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled

  as described in its readme files in order to obtain these results.
