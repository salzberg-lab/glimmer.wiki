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
    <td align="right">2337</td>
    <td align="right"> 97.5%</td>
    <td align="right">1715</td>
    <td align="right">71.5%</td>
    <td align="right">156</td>
    <td align="right">+3</td>
    <td align="right">-85</td>
    <td align="right">-69</td>
    <td align="left"> -g 141 -o 67</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus anthracis</em></td>
    <td align="right">5.23Mb</td>
    <td align="right">35.4</td>
    <td align="right">5308</td>
    <td align="right">5110</td>
    <td align="right"> 96.3%</td>
    <td align="right">4379</td>
    <td align="right">82.5%</td>
    <td align="right">434</td>
    <td align="right">+7</td>
    <td align="right">+1097</td>
    <td align="right">-152</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Bacillus subtilis</em></td>
    <td align="right">4.21Mb</td>
    <td align="right">43.5</td>
    <td align="right">4095</td>
    <td align="right">4023</td>
    <td align="right"> 98.2%</td>
    <td align="right">3438</td>
    <td align="right">84.0%</td>
    <td align="right">559</td>
    <td align="right">+11</td>
    <td align="right">+1030</td>
    <td align="right">-732</td>
    <td align="left"> -g 102 -o 93</td>
  </tr>
  <tr>
    <td align="left"><em>Campylobacter jejuni</em></td>
    <td align="right">1.78Mb</td>
    <td align="right">30.3</td>
    <td align="right">1836</td>
    <td align="right">1790</td>
    <td align="right"> 97.5%</td>
    <td align="right">1649</td>
    <td align="right">89.8%</td>
    <td align="right">122</td>
    <td align="right">-1</td>
    <td align="right">+176</td>
    <td align="right">-68</td>
    <td align="left">   -g 111 -o 104</td>
  </tr>
  <tr>
    <td align="left"><em>Carboxydothermus hydrogenoformans</em></td>
    <td align="right">2.40Mb</td>
    <td align="right">42.0</td>
    <td align="right">2606</td>
    <td align="right">2466</td>
    <td align="right"> 94.6%</td>
    <td align="right">2179</td>
    <td align="right">83.6%</td>
    <td align="right">165</td>
    <td align="right">-20</td>
    <td align="right">+478</td>
    <td align="right">-191</td>
    <td align="left">-g 111 -o 70</td>
  </tr>
  <tr>
    <td align="left"><em>Caulobacter crescentus</em></td>
    <td align="right">4.02Mb</td>
    <td align="right">67.2</td>
    <td align="right">3737</td>
    <td align="right">3514</td>
    <td align="right"> 94.0%</td>
    <td align="right">2299</td>
    <td align="right">61.5%</td>
    <td align="right">255</td>
    <td align="right">-62</td>
    <td align="right">-321</td>
    <td align="right">-800</td>
    <td align="left">-g 123 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Chlorobium tepidum</em></td>
    <td align="right">2.15Mb</td>
    <td align="right">56.5</td>
    <td align="right">2252</td>
    <td align="right">1964</td>
    <td align="right"> 87.2%</td>
    <td align="right">1357</td>
    <td align="right">60.3%</td>
    <td align="right">160</td>
    <td align="right">-76</td>
    <td align="right">-174</td>
    <td align="right">-321</td>
    <td align="left">  -g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Clostridium perfringens</em></td>
    <td align="right">3.03Mb</td>
    <td align="right">28.6</td>
    <td align="right">2660</td>
    <td align="right">2638</td>
    <td align="right"> 99.2%</td>
    <td align="right">2408</td>
    <td align="right">90.5%</td>
    <td align="right">55</td>
    <td align="right">+5</td>
    <td align="right">+493</td>
    <td align="right">-26</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Colwellia psychrerythraea</em></td>
    <td align="right">5.37Mb</td>
    <td align="right">38.0</td>
    <td align="right">4902</td>
    <td align="right">4572</td>
    <td align="right"> 93.3%</td>
    <td align="right">3818</td>
    <td align="right">77.9%</td>
    <td align="right">241</td>
    <td align="right">-96</td>
    <td align="right">+334</td>
    <td align="right">-198</td>
    <td align="left">-g 93 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Dehalococcoides ethenogenes</em></td>
    <td align="right">1.47Mb</td>
    <td align="right">48.9</td>
    <td align="right">1579</td>
    <td align="right">1484</td>
    <td align="right"> 94.0%</td>
    <td align="right">1237</td>
    <td align="right">78.3%</td>
    <td align="right">86</td>
    <td align="right">-4</td>
    <td align="right">+137</td>
    <td align="right">-50</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Escherichia coli</em></td>
    <td align="right">4.64Mb</td>
    <td align="right">50.8</td>
    <td align="right">4231</td>
    <td align="right">4124</td>
    <td align="right"> 97.5%</td>
    <td align="right">3616</td>
    <td align="right">85.5%</td>
    <td align="right">412</td>
    <td align="right">+16</td>
    <td align="right">+881</td>
    <td align="right">-848</td>
    <td align="left">     -g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Geobacter sulfurreducens</em></td>
    <td align="right">3.81Mb</td>
    <td align="right">60.9</td>
    <td align="right">3438</td>
    <td align="right">3284</td>
    <td align="right"> 95.5%</td>
    <td align="right">2673</td>
    <td align="right">77.7%</td>
    <td align="right">218</td>
    <td align="right">-22</td>
    <td align="right">+750</td>
    <td align="right">-705</td>
    <td align="left">-g 126 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Haemophilus influenzae</em></td>
    <td align="right">1.83Mb</td>
    <td align="right">38.1</td>
    <td align="right">1649</td>
    <td align="right">1639</td>
    <td align="right"> 99.4%</td>
    <td align="right">1439</td>
    <td align="right">87.3%</td>
    <td align="right">187</td>
    <td align="right">0</td>
    <td align="right">+148</td>
    <td align="right">-126</td>
    <td align="left">-g 111 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Helicobacter pylori</em></td>
    <td align="right">1.67Mb</td>
    <td align="right">38.9</td>
    <td align="right">1556</td>
    <td align="right">1520</td>
    <td align="right"> 97.7%</td>
    <td align="right">1284</td>
    <td align="right">82.5%</td>
    <td align="right">178</td>
    <td align="right">0</td>
    <td align="right">+87</td>
    <td align="right">-101</td>
    <td align="left">   -g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Listeria monocytogenes</em></td>
    <td align="right">2.91Mb</td>
    <td align="right">38.0</td>
    <td align="right">2819</td>
    <td align="right">2752</td>
    <td align="right"> 97.6%</td>
    <td align="right">2480</td>
    <td align="right">88.0%</td>
    <td align="right">80</td>
    <td align="right">-7</td>
    <td align="right">+597</td>
    <td align="right">-46</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Methylococcus capsulatus</em></td>
    <td align="right">3.30Mb</td>
    <td align="right">63.6</td>
    <td align="right">2958</td>
    <td align="right">2845</td>
    <td align="right"> 96.2%</td>
    <td align="right">2090</td>
    <td align="right">70.7%</td>
    <td align="right">464</td>
    <td align="right">-24</td>
    <td align="right">+448</td>
    <td align="right">-894</td>
    <td align="left">-g 93 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Mycobacterium tuberculosis</em></td>
    <td align="right">4.40Mb</td>
    <td align="right">65.6</td>
    <td align="right">4189</td>
    <td align="right">3901</td>
    <td align="right"> 93.1%</td>
    <td align="right">2435</td>
    <td align="right">58.1%</td>
    <td align="right">476</td>
    <td align="right">-81</td>
    <td align="right">-267</td>
    <td align="right">-640</td>
    <td align="left">-g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Neisseria meningitidis</em></td>
    <td align="right">2.27Mb</td>
    <td align="right">51.5</td>
    <td align="right">2055</td>
    <td align="right">1891</td>
    <td align="right"> 92.0%</td>
    <td align="right">1493</td>
    <td align="right">72.7%</td>
    <td align="right">901</td>
    <td align="right">+10</td>
    <td align="right">+253</td>
    <td align="right">-860</td>
    <td align="left">-g 93 -o 89</td>
  </tr>
  <tr>
    <td align="left"><em>Porphyromonas gingivalis</em></td>
    <td align="right">2.34Mb</td>
    <td align="right">48.3</td>
    <td align="right">1909</td>
    <td align="right">1792</td>
    <td align="right"> 93.9%</td>
    <td align="right">1278</td>
    <td align="right">66.9%</td>
    <td align="right">399</td>
    <td align="right">-23</td>
    <td align="right">-79</td>
    <td align="right">-336</td>
    <td align="left">-g 114 -o 62</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas fluorescens</em></td>
    <td align="right">7.07Mb</td>
    <td align="right">63.3</td>
    <td align="right">6134</td>
    <td align="right">6044</td>
    <td align="right"> 98.5%</td>
    <td align="right">4677</td>
    <td align="right">76.2%</td>
    <td align="right">419</td>
    <td align="right">+11</td>
    <td align="right">+987</td>
    <td align="right">-2335</td>
    <td align="left">-g 108 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Pseudomonas putida</em></td>
    <td align="right">6.18Mb</td>
    <td align="right">61.5</td>
    <td align="right">5349</td>
    <td align="right">5165</td>
    <td align="right"> 96.6%</td>
    <td align="right">3881</td>
    <td align="right">72.6%</td>
    <td align="right">461</td>
    <td align="right">-71</td>
    <td align="right">+297</td>
    <td align="right">-1532</td>
    <td align="left">   -g 114 -o 101</td>
  </tr>
  <tr>
    <td align="left"><em>Ralstonia solanacearum</em></td>
    <td align="right">3.72Mb</td>
    <td align="right">67.0</td>
    <td align="right">3435</td>
    <td align="right">3346</td>
    <td align="right"> 97.4%</td>
    <td align="right">2700</td>
    <td align="right">78.6%</td>
    <td align="right">322</td>
    <td align="right">+452</td>
    <td align="right">+1378</td>
    <td align="right">-2295</td>
    <td align="left">-g 99 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Staphylococcus epidermidis</em></td>
    <td align="right">2.62Mb</td>
    <td align="right">32.1</td>
    <td align="right">2487</td>
    <td align="right">2343</td>
    <td align="right"> 94.2%</td>
    <td align="right">2123</td>
    <td align="right">85.4%</td>
    <td align="right">94</td>
    <td align="right">+4</td>
    <td align="right">+474</td>
    <td align="right">-28</td>
    <td align="left">-g 111 -o 75</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus agalactiae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">35.6</td>
    <td align="right">2122</td>
    <td align="right">2052</td>
    <td align="right"> 96.7%</td>
    <td align="right">1872</td>
    <td align="right">88.2%</td>
    <td align="right">90</td>
    <td align="right">+5</td>
    <td align="right">+337</td>
    <td align="right">-23</td>
    <td align="left">-g 114 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Streptococcus pneumoniae</em></td>
    <td align="right">2.16Mb</td>
    <td align="right">39.7</td>
    <td align="right">2093</td>
    <td align="right">1929</td>
    <td align="right"> 92.2%</td>
    <td align="right">1654</td>
    <td align="right">79.0%</td>
    <td align="right">267</td>
    <td align="right">-18</td>
    <td align="right">+98</td>
    <td align="right">-34</td>
    <td align="left">-g 114 -o 47</td>
  </tr>
  <tr>
    <td align="left"><em>Thermotoga maritima</em></td>
    <td align="right">1.86Mb</td>
    <td align="right">46.2</td>
    <td align="right">1854</td>
    <td align="right">1816</td>
    <td align="right"> 98.0%</td>
    <td align="right">1427</td>
    <td align="right">77.0%</td>
    <td align="right">90</td>
    <td align="right">-3</td>
    <td align="right">+137</td>
    <td align="right">-119</td>
    <td align="left"> -g 114 -o 56</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema denticola</em></td>
    <td align="right">2.84Mb</td>
    <td align="right">37.9</td>
    <td align="right">2761</td>
    <td align="right">2594</td>
    <td align="right"> 94.0%</td>
    <td align="right">2249</td>
    <td align="right">81.5%</td>
    <td align="right">96</td>
    <td align="right">-41</td>
    <td align="right">+380</td>
    <td align="right">-165</td>
    <td align="left">-g 111 -o 68</td>
  </tr>
  <tr>
    <td align="left"><em>Treponema pallidum</em></td>
    <td align="right">1.14Mb</td>
    <td align="right">52.8</td>
    <td align="right">1034</td>
    <td align="right">990</td>
    <td align="right"> 95.7%</td>
    <td align="right">619</td>
    <td align="right">59.9%</td>
    <td align="right">144</td>
    <td align="right">-11</td>
    <td align="right">-21</td>
    <td align="right">-272</td>
    <td align="left"> -g 111 -o 110</td>
  </tr>
  <tr>
    <td align="left"><em>Ureaplasma parvum</em></td>
    <td align="right">0.75Mb</td>
    <td align="right">25.5</td>
    <td align="right">614</td>
    <td align="right">605</td>
    <td align="right"> 98.5%</td>
    <td align="right">526</td>
    <td align="right">85.7%</td>
    <td align="right">16</td>
    <td align="right">-5</td>
    <td align="right">+13</td>
    <td align="right">-7</td>
    <td align="left">-g 111 -o 30</td>
  </tr>
  <tr>
    <td align="left"><em>Wolbachia endosymbiont</em></td>
    <td align="right">1.08Mb</td>
    <td align="right">34.2</td>
    <td align="right">805</td>
    <td align="right">790</td>
    <td align="right"> 98.1%</td>
    <td align="right">642</td>
    <td align="right">79.8%</td>
    <td align="right">391</td>
    <td align="right">-4</td>
    <td align="right">+28</td>
    <td align="right">-82</td>
    <td align="left">-g 126 -o 30</td>
  </tr>
  <tr>
    <td colspan="4" align="right">Averages:&nbsp;</td>
    <td>&nbsp;</td>
    <td align="right">95.8%</td>
    <td>&nbsp;</td>
    <td align="right">77.8%</td>
    <td>&nbsp;</td>
    <td align="right">-1.5</td>
    <td align="right">+336</td>
    <td align="right">-468</td>
    <td>&nbsp;</td>
  </tr>
</table>

Notes:

- Not all the genomes necessarily have carefully/accurately annotated start sites, so the results
  for number of correct starts may be suspect.
- Since *Ureaplasma* uses NCBI translation table 4 (TGA is not a stop codon), Glimmer3 must be run
  with an appropriate option ("-z 4" or "-Z taa,tag") and Glimmer2 must be modified and recompiled
  as described in its readme files in order to obtain these results.
