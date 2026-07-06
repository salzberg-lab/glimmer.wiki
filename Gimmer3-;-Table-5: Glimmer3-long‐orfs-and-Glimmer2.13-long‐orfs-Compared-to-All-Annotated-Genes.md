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

<table border="1" cellspacing="1" cellpadding="2" align=center>
  <tr>
    <td colspan="4" align="center">Genome</td>
    <td colspan="3" align="center">&nbsp;Glimmer3 long-orfs&nbsp;</td>
    <td colspan="3" align="center">Glimmer2.13 long-orfs</td>
    <td colspan="3" align="center">G3 <em>vs.</em> G2.13</td>
  </tr>
  <tr>
    <td align="center">Organism</td>
    <td align="center">Length</td>
    <td align="center">GC%</td>
    <td align="center"># Genes</td>
    <td colspan="2" align="center">Matches</td>
    <td align="center">Extra</td>
    <td colspan="2" align="center">Matches</td>
    <td align="center">Extra</td>
    <td colspan="2" align="center">Matches</td>
    <td align="center">Extra</td>
  </tr>
  <tr>
    <td align="left"><em>Archaeoglobus fulgidus</em></td>
    <td align="right">2.18Mb</td>
    <td align="right">48.6</td>
    <td align="right">2398</td>
    <td align="right">1083</td>
    <td align="right"> 45.2%</td>
    <td align="right">26</td>
    <td align="right">706</td>
    <td align="right"> 29.4%</td>
    <td align="right">18</td>
    <td align="right">+377</td>
    <td align="right">+15.7%</td>
    <td align="right">+8</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus anthracis</em></td>
    <td align="right">5.23Mb</td>
    <td align="right">35.4</td>
    <td align="right">5308</td>
    <td align="right">3494</td>
    <td align="right"> 65.8%</td>
    <td align="right">194</td>
    <td align="right">2934</td>
    <td align="right"> 55.3%</td>
    <td align="right">160</td>
    <td align="right">+560</td>
    <td align="right">+10.6%</td>
    <td align="right">+34</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus subtilis</em></td>
    <td align="right">4.21Mb</td>
    <td align="right">43.5</td>
    <td align="right">4095</td>
    <td align="right">2647</td>
    <td align="right"> 64.6%</td>
    <td align="right">21</td>
    <td align="right">2062</td>
    <td align="right"> 50.4%</td>
    <td align="right">21</td>
    <td align="right">+585</td>
    <td align="right">+14.3%</td>
    <td align="right">0</td>
  </tr>
  <tr>
    <td align="left"><em>Campylobacter jejuni</em></td>
    <td align="right">1.78Mb</td>
    <td align="right">30.3</td>
    <td align="right">1836</td>
    <td align="right">1347</td>
    <td align="right"> 73.4%</td>
    <td align="right">58</td>
    <td align="right">743</td>
    <td align="right"> 40.5%</td>
    <td align="right">43</td>
    <td align="right">+604</td>
    <td align="right">+32.9%</td>
    <td align="right">+15</td>
  </tr>
  <tr>
    <td align="left"><em>Carboxydothermus hydrogenoformans</em></td>
    <td align="right">2.40Mb</td>
    <td align="right">42.0</td>
    <td align="right">2606</td>
    <td align="right">1587</td>
    <td align="right"> 60.9%</td>
    <td align="right">42</td>
    <td align="right">1181</td>
    <td align="right"> 45.3%</td>
    <td align="right">27</td>
    <td align="right">+406</td>
    <td align="right">+15.6%</td>
    <td align="right">+15</td>
  </tr>
  <tr>
    <td align="left"><em>Caulobacter crescentus</em></td>
    <td align="right">4.02Mb</td>
    <td align="right">67.2</td>
    <td align="right">3737</td>
    <td align="right">1578</td>
    <td align="right"> 42.2%</td>
    <td align="right">53</td>
    <td align="right">388</td>
    <td align="right"> 10.4%</td>
    <td align="right">87</td>
    <td align="right">+1190</td>
    <td align="right">+31.8%</td>
    <td align="right">-34</td>
  </tr>
  <tr>
    <td align="left"><em>Chlorobium tepidum</em></td>
    <td align="right">2.15Mb</td>
    <td align="right">56.5</td>
    <td align="right">2252</td>
    <td align="right">943</td>
    <td align="right"> 41.9%</td>
    <td align="right">37</td>
    <td align="right">438</td>
    <td align="right"> 19.4%</td>
    <td align="right">30</td>
    <td align="right">+505</td>
    <td align="right">+22.4%</td>
    <td align="right">+7</td>
  </tr>
  <tr>
    <td align="left"><em>Clostridium perfringens</em></td>
    <td align="right">3.03Mb</td>
    <td align="right">28.6</td>
    <td align="right">2660</td>
    <td align="right">2111</td>
    <td align="right"> 79.4%</td>
    <td align="right">16</td>
    <td align="right">1885</td>
    <td align="right"> 70.9%</td>
    <td align="right">16</td>
    <td align="right">+226</td>
    <td align="right">+8.5%</td>
    <td align="right">0</td>
  </tr>
  <tr>
    <td align="left"><em>Colwellia psychrerythraea</em></td>
    <td align="right">5.37Mb</td>
    <td align="right">38.0</td>
    <td align="right">4902</td>
    <td align="right">3543</td>
    <td align="right"> 72.3%</td>
    <td align="right">31</td>
    <td align="right">3143</td>
    <td align="right"> 64.1%</td>
    <td align="right">21</td>
    <td align="right">+400</td>
    <td align="right">+8.2%</td>
    <td align="right">+10</td>
  </tr>
  <tr>
    <td align="left"><em>Dehalococcoides ethenogenes</em></td>
    <td align="right">1.47Mb</td>
    <td align="right">48.9</td>
    <td align="right">1579</td>
    <td align="right">807</td>
    <td align="right"> 51.1%</td>
    <td align="right">33</td>
    <td align="right">595</td>
    <td align="right"> 37.7%</td>
    <td align="right">20</td>
    <td align="right">+212</td>
    <td align="right">+13.4%</td>
    <td align="right">+13</td>
  </tr>
  <tr>
    <td align="left"><em>Escherichia coli</em></td>
    <td align="right">4.64Mb</td>
    <td align="right">50.8</td>
    <td align="right">4231</td>
    <td align="right">2754</td>
    <td align="right"> 65.1%</td>
    <td align="right">39</td>
    <td align="right">1815</td>
    <td align="right"> 42.9%</td>
    <td align="right">17</td>
    <td align="right">+939</td>
    <td align="right">+22.2%</td>
    <td align="right">+22</td>
  </tr>
  <tr>
    <td align="left"><em>Geobacter sulfurreducens</em></td>
    <td align="right">3.81Mb</td>
    <td align="right">60.9</td>
    <td align="right">3438</td>
    <td align="right">1432</td>
    <td align="right"> 41.7%</td>
    <td align="right">59</td>
    <td align="right">553</td>
    <td align="right"> 16.1%</td>
    <td align="right">61</td>
    <td align="right">+879</td>
    <td align="right">+25.6%</td>
    <td align="right">-2</td>
  </tr>
  <tr>
    <td align="left"><em>Haemophilus influenzae</em></td>
    <td align="right">1.83Mb</td>
    <td align="right">38.1</td>
    <td align="right">1649</td>
    <td align="right">1281</td>
    <td align="right"> 77.7%</td>
    <td align="right">51</td>
    <td align="right">1088</td>
    <td align="right"> 66.0%</td>
    <td align="right">41</td>
    <td align="right">+193</td>
    <td align="right">+11.7%</td>
    <td align="right">+10</td>
  </tr>
  <tr>
    <td align="left"><em>Helicobacter pylori</em></td>
    <td align="right">1.67Mb</td>
    <td align="right">38.9</td>
    <td align="right">1556</td>
    <td align="right">1141</td>
    <td align="right"> 73.3%</td>
    <td align="right">20</td>
    <td align="right">831</td>
    <td align="right"> 53.4%</td>
    <td align="right">10</td>
    <td align="right">+310</td>
    <td align="right">+19.9%</td>
    <td align="right">+10</td>
  </tr>
  <tr>
    <td align="left"><em>Listeria monocytogenes</em></td>
    <td align="right">2.91Mb</td>
    <td align="right">38.0</td>
    <td align="right">2819</td>
    <td align="right">2005</td>
    <td align="right"> 71.1%</td>
    <td align="right">29</td>
    <td align="right">1607</td>
    <td align="right"> 57.0%</td>
    <td align="right">21</td>
    <td align="right">+398</td>
    <td align="right">+14.1%</td>
    <td align="right">+8</td>
  </tr>
  <tr>
    <td align="left"><em>Methylococcus capsulatus</em></td>
    <td align="right">3.30Mb</td>
    <td align="right">63.6</td>
    <td align="right">2958</td>
    <td align="right">1053</td>
    <td align="right"> 35.6%</td>
    <td align="right">60</td>
    <td align="right">302</td>
    <td align="right"> 10.2%</td>
    <td align="right">70</td>
    <td align="right">+751</td>
    <td align="right">+25.4%</td>
    <td align="right">-10</td>
  </tr>
  <tr>
    <td align="left"><em>Mycobacterium tuberculosis</em></td>
    <td align="right">4.40Mb</td>
    <td align="right">65.6</td>
    <td align="right">4189</td>
    <td align="right">1500</td>
    <td align="right"> 35.8%</td>
    <td align="right">44</td>
    <td align="right">866</td>
    <td align="right"> 20.7%</td>
    <td align="right">37</td>
    <td align="right">+634</td>
    <td align="right">+15.1%</td>
    <td align="right">+7</td>
  </tr>
  <tr>
    <td align="left"><em>Neisseria meningitidis</em></td>
    <td align="right">2.27Mb</td>
    <td align="right">51.5</td>
    <td align="right">2055</td>
    <td align="right">994</td>
    <td align="right"> 48.4%</td>
    <td align="right">70</td>
    <td align="right">537</td>
    <td align="right"> 26.1%</td>
    <td align="right">50</td>
    <td align="right">+457</td>
    <td align="right">+22.2%</td>
    <td align="right">+20</td>
  </tr>
  <tr>
    <td align="left"><em>Porphyromonas gingivalis</em></td>
    <td align="right">2.34Mb</td>
    <td align="right">48.3</td>
    <td align="right">1909</td>
    <td align="right">950</td>
    <td align="right"> 49.8%</td>
    <td align="right">54</td>
    <td align="right">639</td>
    <td align="right"> 33.5%</td>
    <td align="right">34</td>
    <td align="right">+311</td>
    <td align="right">+16.3%</td>
    <td align="right">+20</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas fluorescens</em></td>
    <td align="right">7.07Mb</td>
    <td align="right">63.3</td>
    <td align="right">6134</td>
    <td align="right">2873</td>
    <td align="right"> 46.8%</td>
    <td align="right">71</td>
    <td align="right">579</td>
    <td align="right"> 9.4%</td>
    <td align="right">129</td>
    <td align="right">+2294</td>
    <td align="right">+37.4%</td>
    <td align="right">-58</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas putida</em></td>
    <td align="right">6.18Mb</td>
    <td align="right">61.5</td>
    <td align="right">5349</td>
    <td align="right">2616</td>
    <td align="right"> 48.9%</td>
    <td align="right">121</td>
    <td align="right">836</td>
    <td align="right"> 15.6%</td>
    <td align="right">99</td>
    <td align="right">+1780</td>
    <td align="right">+33.3%</td>
    <td align="right">+22</td>
  </tr>
  <tr>
    <td align="left"><em>Ralstonia solanacearum</em></td>
    <td align="right">3.72Mb</td>
    <td align="right">67.0</td>
    <td align="right">3435</td>
    <td align="right">1133</td>
    <td align="right"> 33.0%</td>
    <td align="right">42</td>
    <td align="right">157</td>
    <td align="right"> 4.6%</td>
    <td align="right">131</td>
    <td align="right">+976</td>
    <td align="right">+28.4%</td>
    <td align="right">-89</td>
  </tr>
  <tr>
    <td align="left"><em>Staphylococcus epidermidis</em></td>
    <td align="right">2.62Mb</td>
    <td align="right">32.1</td>
    <td align="right">2487</td>
    <td align="right">1797</td>
    <td align="right"> 72.3%</td>
    <td align="right">40</td>
    <td align="right">1480</td>
    <td align="right"> 59.5%</td>
    <td align="right">27</td>
    <td align="right">+317</td>
    <td align="right">+12.7%</td>
    <td align="right">+13</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus agalactiae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">35.6</td>
    <td align="right">2122</td>
    <td align="right">1589</td>
    <td align="right"> 74.9%</td>
    <td align="right">44</td>
    <td align="right">1224</td>
    <td align="right"> 57.7%</td>
    <td align="right">38</td>
    <td align="right">+365</td>
    <td align="right">+17.2%</td>
    <td align="right">+6</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus pneumoniae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">39.7</td>
    <td align="right">2093</td>
    <td align="right">1289</td>
    <td align="right"> 61.6%</td>
    <td align="right">67</td>
    <td align="right">1001</td>
    <td align="right"> 47.8%</td>
    <td align="right">50</td>
    <td align="right">+288</td>
    <td align="right">+13.8%</td>
    <td align="right">+17</td>
  </tr>
  <tr>
    <td align="left"><em>Thermotoga maritima</em></td>
    <td align="right">1.86Mb</td>
    <td align="right">46.2</td>
    <td align="right">1854</td>
    <td align="right">797</td>
    <td align="right"> 43.0%</td>
    <td align="right">20</td>
    <td align="right">448</td>
    <td align="right"> 24.2%</td>
    <td align="right">14</td>
    <td align="right">+349</td>
    <td align="right">+18.8%</td>
    <td align="right">+6</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema denticola</em></td>
    <td align="right">2.84Mb</td>
    <td align="right">37.9</td>
    <td align="right">2761</td>
    <td align="right">1839</td>
    <td align="right"> 66.6%</td>
    <td align="right">18</td>
    <td align="right">1426</td>
    <td align="right"> 51.6%</td>
    <td align="right">16</td>
    <td align="right">+413</td>
    <td align="right">+15.0%</td>
    <td align="right">+2</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema pallidum</em></td>
    <td align="right">1.14Mb</td>
    <td align="right">52.8</td>
    <td align="right">1034</td>
    <td align="right">507</td>
    <td align="right"> 49.0%</td>
    <td align="right">7</td>
    <td align="right">379</td>
    <td align="right"> 36.7%</td>
    <td align="right">6</td>
    <td align="right">+128</td>
    <td align="right">+12.4%</td>
    <td align="right">+1</td>
  </tr>
  <tr>
    <td align="left"><em>Ureaplasma parvum</em></td>
    <td align="right">0.75Mb</td>
    <td align="right">25.5</td>
    <td align="right">614</td>
    <td align="right">400</td>
    <td align="right"> 65.1%</td>
    <td align="right">0</td>
    <td align="right">338</td>
    <td align="right"> 55.0%</td>
    <td align="right">9</td>
    <td align="right">+62</td>
    <td align="right">+10.1%</td>
    <td align="right">-9</td>
  </tr>
  <tr>
    <td align="left"><em>Wolbachia endosymbiont</em></td>
    <td align="right">1.08Mb</td>
    <td align="right">34.2</td>
    <td align="right">805</td>
    <td align="right">536</td>
    <td align="right"> 66.6%</td>
    <td align="right">43</td>
    <td align="right">441</td>
    <td align="right"> 54.8%</td>
    <td align="right">41</td>
    <td align="right">+95</td>
    <td align="right">+11.8%</td>
    <td align="right">+2</td>
  </tr>
  <tr>
    <td colspan="4" align="right">Averages:&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">57.4%</td>
    <td>&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">38.9%</td>
    <td>&nbsp;</td>
    <td align="right">+566</td>
    <td align="right">+18.6%</td>
    <td align="right">+2</td>
  </tr>
</table>
