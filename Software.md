# Software
This page contains links to software we commonly use.

## Environment management
* [conda](https://www.anaconda.com/products/individual) is very useful for installing software and dependencies in your home directory.
* [Singularity](https://sylabs.io/guides/3.5/user-guide/) can run Docker containers in a cluster environment.

## Workflow management
* [nextflow](https://www.nextflow.io/) has incredible SLURM and Singularity support out of the box, but its workflow specification language is somewhat difficult to learn. **TODO** add an example nextflow.config file.
* [snakemake](https://snakemake.readthedocs.io/en/stable/) has less good SLURM support in Ed's experience, but its workflow language is very easy to learn if you are familiar with Makefiles and/or python.

## Genome Assembly
The [Vertebrate Genomes Project](https://github.com/VGP/vgp-assembly) is a great source of best-practices scripts for genome assembly, if you don't mind digging through shell scripts. Individual programs we like to use are below.

### Contig assembly
* [canu](https://github.com/marbl/canu) for vertebrate long-read assemblies. Has built-in SLURM support. Install locally using conda. **TODO** add example command for running on Lewis

### Polishing
Unless you used HiFi reads in the assembly, polishing long-read assemblies is necessary.

#### PacBio assemblies
* [gcpp](https://github.com/PacificBiosciences/gcpp) (formerly known as arrow). Full workflow, including alignment and parallelization over cluster nodes, available in [lab workflows repository](https://github.com/esrice/workflows)

#### Nanopore assemblies
* [PEPPER](https://github.com/kishwarshafin/pepper) for haploid (e.g., trio binning) assemblies. Full workflow available in [lab workflows repository](https://github.com/esrice/workflows).
* [HELEN](https://github.com/kishwarshafin/helen/) for diploid assemblies. [Workflow available here](https://github.com/esrice/workflows).

#### Short-read polishing
Short-read polishing is necessary for diploid long-read assemblies after long-read polishing. We use the [freebayes](https://github.com/ekg/freebayes) variant-caller. [Workflow available here](https://github.com/esrice/workflows). This step is not necessary for haploid (e.g., trio binning) assemblies.

### Removing haplotigs from a diploid assembly
When assembling a diploid genome, regions of high heterozygosity often end up in their own contigs. These need to be expunged or at least marked as duplicate sequence or they will cause problems with alignment later on. We use [purge_haplotigs](https://bitbucket.org/mroachawri/purge_haplotigs/src/master/) for this.

### Scaffolding
* We use [salsa2](https://github.com/marbl/SALSA) for scaffolding with Hi-C. A full pipeline for aligning Hi-C reads to an assembly and then getting them into the right format for salsa2 input, including dealing with ligation junctions etc., is available [here](https://github.com/esrice/slurm-hic).