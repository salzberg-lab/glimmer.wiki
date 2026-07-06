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
    <td align="right">2398</td>
    <td align="right">2323</td>
    <td align="right"> 96.9%</td>
    <td align="right">1670</td>
    <td align="right">69.6%</td>
    <td align="right">144</td>
    <td align="right">0</td>
    <td align="right">-118</td>
    <td align="right">-64</td>
    <td align="left"> -g 141 -o 67</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus anthracis</em></td>
    <td align="right">5.23Mb</td>
    <td align="right">35.4</td>
    <td align="right">5308</td>
    <td align="right">5075</td>
    <td align="right"> 95.6%</td>
    <td align="right">4355</td>
    <td align="right">82.0%</td>
    <td align="right">394</td>
    <td align="right">+29</td>
    <td align="right">+1114</td>
    <td align="right">-101</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus subtilis</em></td>
    <td align="right">4.21Mb</td>
    <td align="right">43.5</td>
    <td align="right">4095</td>
    <td align="right">3997</td>
    <td align="right"> 97.6%</td>
    <td align="right">3438</td>
    <td align="right">84.0%</td>
    <td align="right">449</td>
    <td align="right">+25</td>
    <td align="right">+1045</td>
    <td align="right">-537</td>
    <td align="left"> -g 102 -o 93</td>
  </tr>
  <tr>
    <td align="left"><em>Campylobacter jejuni</em></td>
    <td align="right">1.78Mb</td>
    <td align="right">30.3</td>
    <td align="right">1836</td>
    <td align="right">1786</td>
    <td align="right"> 97.3%</td>
    <td align="right">1634</td>
    <td align="right">89.0%</td>
    <td align="right">115</td>
    <td align="right">-2</td>
    <td align="right">+162</td>
    <td align="right">-61</td>
    <td align="left">   -g 111 -o 104</td>
  </tr>
  <tr>
    <td align="left"><em>Carboxydothermus hydrogenoformans</em></td>
    <td align="right">2.40Mb</td>
    <td align="right">42.0</td>
    <td align="right">2606</td>
    <td align="right">2458</td>
    <td align="right"> 94.3%</td>
    <td align="right">2178</td>
    <td align="right">83.6%</td>
    <td align="right">159</td>
    <td align="right">-32</td>
    <td align="right">+462</td>
    <td align="right">-160</td>
    <td align="left">-g 111 -o 70</td>
  </tr>
  <tr>
    <td align="left"><em>Caulobacter crescentus</em></td>
    <td align="right">4.02Mb</td>
    <td align="right">67.2</td>
    <td align="right">3737</td>
    <td align="right">3500</td>
    <td align="right"> 93.7%</td>
    <td align="right">2254</td>
    <td align="right">60.3%</td>
    <td align="right">246</td>
    <td align="right">+45</td>
    <td align="right">-287</td>
    <td align="right">-233</td>
    <td align="left">-g 123 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Chlorobium tepidum</em></td>
    <td align="right">2.15Mb</td>
    <td align="right">56.5</td>
    <td align="right">2252</td>
    <td align="right">1909</td>
    <td align="right"> 84.8%</td>
    <td align="right">1306</td>
    <td align="right">58.0%</td>
    <td align="right">145</td>
    <td align="right">-23</td>
    <td align="right">-121</td>
    <td align="right">-163</td>
    <td align="left">  -g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Clostridium perfringens</em></td>
    <td align="right">3.03Mb</td>
    <td align="right">28.6</td>
    <td align="right">2660</td>
    <td align="right">2629</td>
    <td align="right"> 98.8%</td>
    <td align="right">2387</td>
    <td align="right">89.7%</td>
    <td align="right">52</td>
    <td align="right">+5</td>
    <td align="right">+480</td>
    <td align="right">-16</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Colwellia psychrerythraea</em></td>
    <td align="right">5.37Mb</td>
    <td align="right">38.0</td>
    <td align="right">4902</td>
    <td align="right">4562</td>
    <td align="right"> 93.1%</td>
    <td align="right">3828</td>
    <td align="right">78.1%</td>
    <td align="right">212</td>
    <td align="right">-79</td>
    <td align="right">+357</td>
    <td align="right">-165</td>
    <td align="left">-g 93 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Dehalococcoides ethenogenes</em></td>
    <td align="right">1.47Mb</td>
    <td align="right">48.9</td>
    <td align="right">1579</td>
    <td align="right">1485</td>
    <td align="right"> 94.0%</td>
    <td align="right">1255</td>
    <td align="right">79.5%</td>
    <td align="right">57</td>
    <td align="right">+1</td>
    <td align="right">+161</td>
    <td align="right">-43</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Escherichia coli</em></td>
    <td align="right">4.64Mb</td>
    <td align="right">50.8</td>
    <td align="right">4231</td>
    <td align="right">4126</td>
    <td align="right"> 97.5%</td>
    <td align="right">3639</td>
    <td align="right">86.0%</td>
    <td align="right">340</td>
    <td align="right">+22</td>
    <td align="right">+900</td>
    <td align="right">-600</td>
    <td align="left">     -g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Geobacter sulfurreducens</em></td>
    <td align="right">3.81Mb</td>
    <td align="right">60.9</td>
    <td align="right">3438</td>
    <td align="right">3261</td>
    <td align="right"> 94.9%</td>
    <td align="right">2673</td>
    <td align="right">77.7%</td>
    <td align="right">170</td>
    <td align="right">+22</td>
    <td align="right">+789</td>
    <td align="right">-375</td>
    <td align="left">-g 126 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Haemophilus influenzae</em></td>
    <td align="right">1.83Mb</td>
    <td align="right">38.1</td>
    <td align="right">1649</td>
    <td align="right">1636</td>
    <td align="right"> 99.2%</td>
    <td align="right">1445</td>
    <td align="right">87.6%</td>
    <td align="right">173</td>
    <td align="right">-1</td>
    <td align="right">+153</td>
    <td align="right">-108</td>
    <td align="left">-g 111 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Helicobacter pylori</em></td>
    <td align="right">1.67Mb</td>
    <td align="right">38.9</td>
    <td align="right">1556</td>
    <td align="right">1521</td>
    <td align="right"> 97.8%</td>
    <td align="right">1276</td>
    <td align="right">82.0%</td>
    <td align="right">158</td>
    <td align="right">-1</td>
    <td align="right">+68</td>
    <td align="right">-90</td>
    <td align="left">   -g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Listeria monocytogenes</em></td>
    <td align="right">2.91Mb</td>
    <td align="right">38.0</td>
    <td align="right">2819</td>
    <td align="right">2750</td>
    <td align="right"> 97.6%</td>
    <td align="right">2476</td>
    <td align="right">87.8%</td>
    <td align="right">60</td>
    <td align="right">-3</td>
    <td align="right">+591</td>
    <td align="right">-45</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Methylococcus capsulatus</em></td>
    <td align="right">3.30Mb</td>
    <td align="right">63.6</td>
    <td align="right">2958</td>
    <td align="right">2831</td>
    <td align="right"> 95.7%</td>
    <td align="right">2066</td>
    <td align="right">69.8%</td>
    <td align="right">405</td>
    <td align="right">+51</td>
    <td align="right">+477</td>
    <td align="right">-347</td>
    <td align="left">-g 93 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Mycobacterium tuberculosis</em></td>
    <td align="right">4.40Mb</td>
    <td align="right">65.6</td>
    <td align="right">4189</td>
    <td align="right">3884</td>
    <td align="right"> 92.7%</td>
    <td align="right">2355</td>
    <td align="right">56.2%</td>
    <td align="right">425</td>
    <td align="right">-1</td>
    <td align="right">-293</td>
    <td align="right">-365</td>
    <td align="left">-g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Neisseria meningitidis</em></td>
    <td align="right">2.27Mb</td>
    <td align="right">51.5</td>
    <td align="right">2055</td>
    <td align="right">1842</td>
    <td align="right"> 89.6%</td>
    <td align="right">1532</td>
    <td align="right">74.5%</td>
    <td align="right">704</td>
    <td align="right">+13</td>
    <td align="right">+323</td>
    <td align="right">-596</td>
    <td align="left">-g 93 -o 89</td>
  </tr>
  <tr>
    <td align="left"><em>Porphyromonas gingivalis</em></td>
    <td align="right">2.34Mb</td>
    <td align="right">48.3</td>
    <td align="right">1909</td>
    <td align="right">1783</td>
    <td align="right"> 93.4%</td>
    <td align="right">1281</td>
    <td align="right">67.1%</td>
    <td align="right">302</td>
    <td align="right">-20</td>
    <td align="right">-76</td>
    <td align="right">-221</td>
    <td align="left">-g 114 -o 62</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas fluorescens</em></td>
    <td align="right">7.07Mb</td>
    <td align="right">63.3</td>
    <td align="right">6134</td>
    <td align="right">6013</td>
    <td align="right"> 98.0%</td>
    <td align="right">4592</td>
    <td align="right">74.9%</td>
    <td align="right">361</td>
    <td align="right">+26</td>
    <td align="right">+951</td>
    <td align="right">-732</td>
    <td align="left">-g 108 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas putida</em></td>
    <td align="right">6.18Mb</td>
    <td align="right">61.5</td>
    <td align="right">5349</td>
    <td align="right">5118</td>
    <td align="right"> 95.7%</td>
    <td align="right">3797</td>
    <td align="right">71.0%</td>
    <td align="right">394</td>
    <td align="right">+28</td>
    <td align="right">+307</td>
    <td align="right">-614</td>
    <td align="left">   -g 114 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Ralstonia solanacearum</em></td>
    <td align="right">3.72Mb</td>
    <td align="right">67.0</td>
    <td align="right">3435</td>
    <td align="right">3319</td>
    <td align="right"> 96.6%</td>
    <td align="right">2665</td>
    <td align="right">77.6%</td>
    <td align="right">245</td>
    <td align="right">+127</td>
    <td align="right">+963</td>
    <td align="right">-398</td>
    <td align="left">-g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Staphylococcus epidermidis</em></td>
    <td align="right">2.62Mb</td>
    <td align="right">32.1</td>
    <td align="right">2487</td>
    <td align="right">2333</td>
    <td align="right"> 93.8%</td>
    <td align="right">2110</td>
    <td align="right">84.8%</td>
    <td align="right">87</td>
    <td align="right">-7</td>
    <td align="right">+461</td>
    <td align="right">-32</td>
    <td align="left">-g 111 -o 75</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus agalactiae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">35.6</td>
    <td align="right">2122</td>
    <td align="right">2045</td>
    <td align="right"> 96.4%</td>
    <td align="right">1863</td>
    <td align="right">87.8%</td>
    <td align="right">76</td>
    <td align="right">+8</td>
    <td align="right">+336</td>
    <td align="right">-29</td>
    <td align="left">-g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus pneumoniae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">39.7</td>
    <td align="right">2093</td>
    <td align="right">1918</td>
    <td align="right"> 91.6%</td>
    <td align="right">1637</td>
    <td align="right">78.2%</td>
    <td align="right">217</td>
    <td align="right">-20</td>
    <td align="right">+91</td>
    <td align="right">-31</td>
    <td align="left">-g 114 -o 47</td>
  </tr>
  <tr>
    <td align="left"><em>Thermotoga maritima</em></td>
    <td align="right">1.86Mb</td>
    <td align="right">46.2</td>
    <td align="right">1854</td>
    <td align="right">1813</td>
    <td align="right"> 97.8%</td>
    <td align="right">1426</td>
    <td align="right">76.9%</td>
    <td align="right">81</td>
    <td align="right">-4</td>
    <td align="right">+127</td>
    <td align="right">-115</td>
    <td align="left"> -g 114 -o 56</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema denticola</em></td>
    <td align="right">2.84Mb</td>
    <td align="right">37.9</td>
    <td align="right">2761</td>
    <td align="right">2584</td>
    <td align="right"> 93.6%</td>
    <td align="right">2246</td>
    <td align="right">81.3%</td>
    <td align="right">89</td>
    <td align="right">-32</td>
    <td align="right">+392</td>
    <td align="right">-133</td>
    <td align="left">-g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema pallidum</em></td>
    <td align="right">1.14Mb</td>
    <td align="right">52.8</td>
    <td align="right">1034</td>
    <td align="right">986</td>
    <td align="right"> 95.4%</td>
    <td align="right">651</td>
    <td align="right">63.0%</td>
    <td align="right">143</td>
    <td align="right">-15</td>
    <td align="right">+11</td>
    <td align="right">-243</td>
    <td align="left"> -g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Ureaplasma parvum</em></td>
    <td align="right">0.75Mb</td>
    <td align="right">25.5</td>
    <td align="right">614</td>
    <td align="right">607</td>
    <td align="right"> 98.9%</td>
    <td align="right">524</td>
    <td align="right">85.3%</td>
    <td align="right">13</td>
    <td align="right">0</td>
    <td align="right">+14</td>
    <td align="right">-16</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Wolbachia endosymbiont</em></td>
    <td align="right">1.08Mb</td>
    <td align="right">34.2</td>
    <td align="right">805</td>
    <td align="right">790</td>
    <td align="right"> 98.1%</td>
    <td align="right">650</td>
    <td align="right">80.7%</td>
    <td align="right">374</td>
    <td align="right">-4</td>
    <td align="right">+32</td>
    <td align="right">-95</td>
    <td align="left">-g 126 -o 30</td>
  </tr>
  <tr>
    <td colspan="4" align="right">Averages:&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">95.3%</td>
    <td>&nbsp;</td>
    <td align="right">77.5%</td>
    <td>&nbsp;</td>
    <td align="right">+5.3</td>
    <td align="right">+329</td>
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
