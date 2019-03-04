## GETTING STARTED

### Dependencies

```PIrANHA```, and especially the ```MAGNET``` package ([here](https://github.com/justincbagley/MAGNET) or [here](https://github.com/justincbagley/PIrANHA/tree/master/MAGNET-0.1.9)) within ```PIrANHA```, relies on several software dependencies. These dependencies are described in some detail in README files for different scripts or packages; however, I provide a full list of them below, with asterisk marks preceding those already included in the "MAGNET-0.1.9" subdirectory of the current release. Of course, you can usually get away with not installing dependencies or software that are unrelated to the analysis you are conducting with ```PIrANHA```, but it is recommended that you install all dependencies to take full advantage of PIrANHA's capabilities, or be prepared for any analysis!

- ```PartitionFinder```
- ```BEAST``` v1.8.3++ and v2.4.2++ (or newer; available at: http://beast.community and http://beast2.org, respectively)
	* Updated ```Java```, appropriate Java virtual machine / jdk required
	* ```BEAGLE``` in beagle-lib (```libhmsbeagle```\* files) required
	* default ```BEAST``` packages required
	* ```SNAPP``` package addon required
- ```MrBayes``` v3.2++ (available at: http://mrbayes.sourceforge.net/download.php)
- ```ExaBayes``` (available at: http://sco.h-its.org/exelixis/web/software/exabayes/)
- ```RAxML``` (available at: http://sco.h-its.org/exelixis/web/software/raxml/index.html)
- ```Perl``` (available at: https://www.perl.org/get.html).
- \*Nayoki Takebayashi's file conversion Perl scripts (available at: http://raven.iab.alaska.edu/~ntakebay/teaching/programming/perl-scripts/perl-scripts.html; note: some, but not all of these, come packaged within MAGNET)
- ```Python``` v2.7 and/or 3++ (available at: https://www.python.org/downloads/)
	* ```Numpy``` (available at: http://www.numpy.org/)
	* ```Scipy``` (available at: http://www.scipy.org/)
	* ```Cython``` (available at: http://cython.org/)
	* GNU Scientific Library (available at: http://www.gnu.org/software/gsl/)
	* ```bioscripts.convert``` v0.4 ```Python``` package (available at: https://pypi.python.org/pypi/bioscripts.convert/0.4; also see README for ```'NEXUS2gphocs.sh'```)
- ```fastSTRUCTURE``` v1.0 (available at: https://rajanil.github.io/fastStructure/)
- ```∂a∂i``` v1.7.0++ (or v1.6.3; available at: https://bitbucket.org/gutenkunstlab/dadi/overview)
- ```R``` v3++ (available at: https://cran.r-project.org/)

Users must install all software not included in ```PIrANHA```, and ensure that it is available via the command line on their supercomputer and/or local machine (best practice is to simply install all software in both places). For more details, see the ```MAGNET``` README.

### Installation

:computer: As ```PIrANHA``` is primarily composed of UNIX shell scripts and customized R scripts, it is well suited for running on a variety of types of machines, especially UNIX/LINUX-like systems that are now commonplace in personal computing and dedicated supercomputer cluster facilities. The UNIX shell is common to all Linux systems and mac OS X. Using ```PIrANHA``` is thus very straightforward, because these systems come with the shell preinstalled. To install ```PIrANHA```, simply clone this repository and modify permissions, as follows:

```
$ cd ~
$ git clone https://github.com/justincbagley/PIrANHA.git
$ cd ./PIrANHA/
$ chmod u+x ./*.sh; chmod u+x ./*/*.sh; chmod u+x ./*/*.pl
```
After doing this, ```PIrANHA``` should run "out-of-the-box" from most any folder on your machine. :thumbsup:


### IMPORTANT! - Passwordless SSH Access

```PIrANHA``` largely focuses on allowing users with access to a remote supercomputing cluster to take advantage of that resource in an automated fashion. Thus, it is implicitly assumed in most scripts and documentation that the user has set up passowordless ssh access to a supercomputer account. 

:hand: If you have not done this, or are unsure about this, then you should set up passwordless acces by creating and organizing appropriate and secure public and private ssh keys on your machine and the remote supercomputer prior to using PIrANHA. By "secure," I mean that, during this process, you should have closed write privledges to authorized keys by typing "chmod u-w authorized keys" after setting things up using ssh-keygen. 

:exclamation: Setting up passwordless SSH access is **VERY IMPORTANT** as ```PIrANHA``` scripts and pipelines will not work without setting this up first. The following links provide a list of useful tutorials/discussions that can help users set up passwordless SSH access:

- https://www.msi.umn.edu/support/faq/how-do-i-setup-ssh-keys
- https://coolestguidesontheplanet.com/make-passwordless-ssh-connection-osx-10-9-mavericks-linux/ 
- https://www.tecmint.com/ssh-passwordless-login-using-ssh-keygen-in-5-easy-steps/

### Input and Output File Formats

:page_facing_up: ```PIrANHA``` scripts accept a number of different input file types, which are listed in Table 1 below. These can be generated by hand or are output by specific upstream software programs. As far as *output file types* go, ```PIrANHA``` outputs various text, PDF, and other kinds of graphical output from software that are linked through ```PIrANHA``` pipelines.

| Input file types       | Software (from)                           |
| :--------------------- |:------------------------------------------|
| .partitions            | ```pyRAD``` / ```ipyrad```                            |
| .phy                   | ```pyRAD``` / ```ipyrad``` / by hand                  |
| .str                   | ```pyRAD``` / ```ipyrad```                            |
| .gphocs                | ```pyRAD``` / ```ipyrad``` / ```MAGNET``` (```NEXUS2gphocs.sh```) |
| .loci                  | ```pyRAD``` / ```ipyrad```                            |
| .nex                   | ```pyRAD``` / ```ipyrad``` / by hand                  |
| .trees                 | ```BEAST```                                     |
| .species.trees         | ```BEAST```                                     |
| .log                   | ```BEAST```                                     |
| .mle.log               | ```BEAST```                                     |
| .xml                   | ```BEAUti```                                    |
| .sfs                   | ```easySFS```                                   |
| Exabayes\_topologies.\* | ```ExaBayes```                                  |
| Exabayes\_parameters.\* | ```ExaBayes```                                  |

[<< Back (Review existing pipelines)](https://github.com/justincbagley/PIrANHA/wiki/Distribution-Structure-&-Pipelines) | [Next >>]()
