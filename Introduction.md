<!-- *Taking steps towards automating stuff during analyses of genetic data in phylogenomics & phylogeography...* -->
*Automating the boring stuff during evolutionary analyses of genetic data in phylogenomics & phylogeography...*

**PIrANHA v0.4a** is a repository of functions that is designed to help automate file processing and analysis of DNA sequence or SNP data in phylogenetics and phylogeography research projects (Avise 2000; Felsenstein 2004). PIrANHA is fully command line-based and, rather than being structured as a single pipeline, it contains a series of functions, some of which run pipelines or analysis routines, for aiding or completing tasks during evolutionary analyses of genetic data. Some of these functions conduct custom analyses, while many of them are wrappers around existing software, allowing for rapid automation of common analyses in evolutionary genetics. Currently, PIrANHA facilitates running or linking the following software programs:

- **```pyRAD```** (Eaton 2014) or **```ipyrad```** (Eaton and Overcast 2016)
- **```PartitionFinder```** (Lanfear et al. 2012, 2016)
- **```BEAST```** (Drummond et al. 2012; Bouckaert et al. 2014)
- **```starBEAST```** (Heled & Drummond 2010)
- **```SNAPP```** (Bryant et al. 2012)
- **```MrBayes```** (Ronquist et al. 2012)
- **```ExaBayes```** (Aberer et al. 2014)
- **```RAxML```** (Stamatakis 2014)
- **```∂a∂i```** (Gutenkunst et al. 2009)
- **```fastSTRUCTURE```** (Raj et al. 2014)
- **```PhyloMapper```** (Lemmon and Lemmon 2008)
- **```RogueNaRok```** (Aberer et al. 2013)

Regarding its file processing capabilities, PIrANHA is extremely useful for file format conversions, which are commonplace in phylogenetics and phylogeography workflows. Several different functions are available to easily automate conversion between DNA sequence alignment formats (**Table 1** _below_), usually starting from NEXUS or PHYLIP multiple sequence alignment (MSA) files. PIrANHA also contains functions for extracting taxon names from alignments, renaming taxa, and splitting PHYLIP alignments. In addition to alignment files, PIrANHA also deals with variant call format (VCF), with current capabilities including subsampling VCF files and converting from FASTA multiple sequence alignments to VCF format.

**Table 1: Main input file types with file format conversion functions available in PIrANHA.**

| Input file types          | Extension(s)                              | Info             |
| :------------------------ |:------------------------------------------|:-----------------|
| NEXUS                     | '.nex' (preferred), '.NEX'                | link             |
| PHYLIP                    | '.phy' (preferred)                        | link             |
| FASTA                     | '.fas' (preferred), '.FAS', '.fasta'      | link             |
| Mega                      | '.meg'                                    | link             |
| Variant call format (VCF) | '.vcf'                                    | v4.0+, link      |

<!--
PIrANHA tools include interactive/non-interactive functions focusing on (1) custom analyses of single-locus or multilocus DNA sequence data and SNPs; (2) automating running these data types through common software programs on the user's personal machine (e.g. [MAGNET](https://github.com/justincbagley/piranha/tree/master/bin/MAGNET-1.1.1) pipeline and [pyRAD2PartitionFinder](https://github.com/justincbagley/PIrANHA/tree/master/bin/pyRAD2PartitionFinder) scripts) or a remote supercomputer; and (3) automating typical file processing steps, including automation of genetic data file format conversions, and conducting post-processing of the results from #1 and #2 above. 

Most functions have been written and tested with large multilocus, often genome-scale datasets. The expected use case is often many SNPs or nuclear loci generated from massively parallel sequencing runs on reduced representation genomic libraries, e.g. from ddRAD-seq (Peterson et al. 2012) or targeted sequence capture (UCEs, Hyb-Seq loci, etc.) experiments.
-->

The current code in PIrANHA has been written largely with a focus on 1) analyses of DNA sequence data and SNPs or SNP loci generated from massively parallel sequencing runs on different genome-reduction-type libraries including ddRAD-seq genomic libraries (e.g. Peterson et al. 2012) and ultraconserved elements (UCEs; Faircloth <REFs>), and 2) automating running these software programs on the user's personal machine (e.g. [MAGNET](https://github.com/justincbagley/PIrANHA/tree/master/bin/MAGNET-1.1.0) pipeline and [pyRAD2PartitionFinder](https://github.com/justincbagley/PIrANHA/tree/master/bin/pyRAD2PartitionFinder) scripts) or a remote supercomputer machine. Several functions are also designed specifically for post-processing of the results of phylogenetic analyses. In particular, a number of functions have been written with sections allowing them to be run (or cause other software to be called) on a supercomputing cluster, using code suitable for [SLURM](https://slurm.schedmd.com) or [TORQUE](http://www.adaptivecomputing.com/products/open-source/torque/) (PBS; [Portable Batch System](https://en.wikipedia.org/wiki/Portable_Batch_System)) resource management systems. 
<!-- (in some cases, this functionality is noted by adding "Super" in the script filename, as in ```Super-pyRAD2PartitionFinder.sh```). -->

### Acknowledgements

I thank Nayoki Takebayashi, who wrote and freely provided some Perl scripts I have used in PIrANHA. I also thank the Brigham Young University Fulton Supercomputing Lab (FSL) for providing computational resources used during the development of this software. During this research, J.C.B. received stipend support from a Ciência Sem Fronteiras (Science Without Borders) postdoctoral fellowship from the Brazilian Conselho Nacional de Desenvolvimento Científico e Tecnológico (CNPq; Processo 314724/2014-1) and from different U.S. National Science Foundation (NSF) grants to PIs at Virginia Commonwealth University and the University of Missouri–St. Louis. Lab and computer space was also supplied by The University of Alabama, during an internship in the Lozier Lab in the UA Department of Biological Sciences.

### References

- Aberer A, Krompass D, Stamatakis A (2013) Pruning rogue taxa improves phylogenetic accuracy: an efficient algorithm and webservice. Systematic Biology, 62(1), 162–166.
- Aberer AJ, Kobert K, Stamatakis A (2014) ExaBayes: massively parallel Bayesian tree inference for the whole-genome era. Molecular Biology and Evolution, 31, 2553-2556.
- Avise JC (2000) Phylogeography: the history and formation of species. Cambridge, MA: Harvard University Press.
- Baele G, Lemey P, Bedford T, Rambaut A, Suchard MA, Alekseyenko AV (2012) Improving the accuracy of demographic and molecular clock model comparison while accommodating phylogenetic uncertainty. Molecular Biology and Evolution, 29, 2157-2167.
- Bouckaert R, Heled J, Künert D, Vaughan TG, Wu CH, Xie D, Suchard MA, Rambaut A, Drummond AJ (2014) BEAST2: a software platform for Bayesian evolutionary analysis. PLoS Computational Biology, 10, e1003537.
- Bryant D, Bouckaert R, Felsenstein J, Rosenberg NA, RoyChoudhury A (2012) Inferring species trees directly from biallelic genetic markers: bypassing gene trees in a full coalescent analysis. Molecular Biology and Evolution, 29, 1917–1932.
- Eaton DA (2014) PyRAD: assembly of de novo RADseq loci for phylogenetic analyses. Bioinformatics, 30, 1844-1849.
- Eaton DAR, Overcast I (2016) ipyrad: interactive assembly and analysis of RADseq data sets. Available at: <http://ipyrad.readthedocs.io/>.
- Drummond AJ, Suchard MA, Xie D, Rambaut A (2012) Bayesian phylogenetics with BEAUti and the BEAST 1.7. Molecular Biology and Evolution, 29, 1969-1973.
- Felsenstein J (2004) Inferring phylogenies. Sunderland, MA: Sinauer Associates.
- Heled J, Drummond AJ (2010) Bayesian inference of species trees from multilocus data. Molecular Biology and Evolution, 27, 570–580.
- Lanfear R, Calcott B, Ho SYW, Guindon S (2012) PartitionFinder: combined selection of partitioning schemes and substitution models for phylogenetic analyses. Molecular Biology and Evolution, 29,1695-1701.
- Lanfear R, Frandsen PB, Wright AM, Senfeld T, Calcott B (2016) PartitionFinder 2: new methods for selecting partitioned models of evolution for molecular and morphological phylogenetic analyses. Molecular Biology and Evolution.
- Lemmon AR, Lemmon E (2008) A likelihood framework for estimating phylogeographic history on a continuous landscape. Systematic Biology, 57, 544–561.
- Peterson BK, Weber JN, Kay EH, Fisher HS, Hoekstra HE (2012) Double digest RADseq: an inexpensive method for de novo SNP discovery and genotyping in model and non-model species. PLoS One, 7, e37135.
- Raj A, Stephens M, and Pritchard JK (2014) fastSTRUCTURE: Variational Inference of Population Structure in Large SNP Data Sets. Genetics, 197, 573-589.
- Ronquist F, Teslenko M, van der Mark P, Ayres D, Darling A, et al. (2012) MrBayes v. 3.2: efficient Bayesian phylogenetic inference and model choice across a large model space. Systematic Biology, 61, 539-542.
- Stamatakis A (2014) RAxML version 8: a tool for phylogenetic analysis and post-analysis of large phylogenies. Bioinformatics, 30, 1312-1313.

April 13, 2020
Justin C. Bagley, St. Louis, MO, USA

[<< Previous (Home)](https://github.com/justincbagley/piranha/wiki) | [Next (Distribution Structure) >>](https://github.com/justincbagley/PIrANHA/wiki/Distribution-Structure)