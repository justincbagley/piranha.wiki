# 2. Distribution Structure & Pipelines

**What's new in this release?** 

Some of the changes included in the current official release are detailed below. However, refer to [changeLog.md](https://github.com/justincbagley/PIrANHA/blob/master/changeLog.md) for a full listing of updates to this repository since the last release (```PIrANHA``` v0.1.6.1).

## PIrANHA v0.1.7 (official minor version release) - February 19, 2019
- **February 19, 2019:** Improved ```phylipSubsampler.sh``` to check and account for differences in machine type. Now correctly accommodations UNIX (Mac) and LINUX systems.
- **February 2019:** Updated MAGNET script by adding a ```getBipartTrees``` function to the MAGNET pipeline, which organizes RAxML bipartitions trees for each locus (= best ML trees with bootstrap proportions along nodes the corresponding bootstrap searches search; resulting from ```-f a -x```options, which are included in all MAGNET calls to RAxML). Edited header and script banner to be prepped for future official release of MAGNET with versioning 0.1.9.
- **December 2018:** Added new MAGNET script updated to include --resume option, and to set raxml executable name one of two ways after detecting machine type (```raxml``` on Mac, ```raxmlHPC-SS3``` on Linux/supercomputer).
- **November 25, 2018:** Added to MAGNET/shell folder a new 'RAxMLRunChecker.sh' script v1.0, which counts the number of completed RAxML runs during the course of, or after, a MAGNET pipeline run, and also collates information on the dataset (e.g. number of patterns) and run (e.g. run time, optimum likelihood) for each locus/partition.
- **November 20, 2018 bug fix:** Updated MAGNET with edited 'MAGNET.sh' (now v0.1.7+) and 'NEXUS2gphocs.sh' (now v1.3+) scripts containing an important bug fix and some new code checking for whether the NEXUS to fasta file conversion succeeded.


*What is possible with PIrANHA?* *Who cares?*

**How PIrANHA scripts work together**

The goal of ```PIrANHA``` is to facilitate analysis pipelines that could be of interest to nearly anyone conducting evolutionary analyses of DNA sequence data using maximum-likelihood and Bayesian methods. **Figure 1** and **Figure 2** below demonstrate flow and interactions of the current partition scheme, population structure, and phylogenetics pipelines with **software** and **"file types"** used to generate input for PIrANHA in the left column, and the way these are processed within/using ```PIrANHA``` illustrated in the right column. External software programs are shown in balloons with names in black italic font, while ```PIrANHA``` scripts are given in blue. Arrows show the flow of files through different pipelines, which terminate in results (shown right of final arrows at far right of each diagram).

<a href="http://imgur.com/2at3b8P"><img src="http://i.imgur.com/2at3b8P.png" title="source: Justin C. Bagley" align="center" /></a>
**Figure 1**

<a href="http://imgur.com/3zSt2gC"><img src="http://i.imgur.com/3zSt2gC.png" title="source: Justin C. Bagley" align="center" /></a>
**Figure 2**

The following **Figure 3** illustrates new capacities of running and processing ∂a∂i (Gutenkunst et al. 2009) files in ```PIrANHA``` (note: the post-processing script is still under development).

<a href="http://imgur.com/UK0fI5j"><img src="http://i.imgur.com/UK0fI5j.png" title="source: Justin C. Bagley" align="center" /></a>
**Figure 3**
