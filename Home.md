# TrinityFusion - Fusion and foreign transcript detection via RNA-seq de novo assembly

TrinityFusion leverages chimeric and unmapped reads to assemble fusion transcripts and transcripts of likely foreign origin (microbes and viruses), as a way of facilitating analysis of cancer transcriptomes.

TrinityFusion performs de novo transcriptome assembly from RNA-seq data using Trinity, and uses GMAP to identify candidate fusion transcripts.  Bowtie2 is finally used to capture the reads that support the fusion, and fusion candidates are filtered according to evidence support and characteristics of the fusion gene partners. An overview of the process is illustrated below:

<img src="images/TrinityFusion_overview.png" width=600 />

TrinityFusion has three execution modes:

* **TrinityFusion-C** uses only chimeric reads identified by the STAR aligner for de novo assembly and subsequent fusion detection.

* **TrinityFusion-UC** uses both the chimeric reads and reads that do not map to the genome as per the STAR aligner for de novo reconstruction followed by fusion detection.

* **TrinityFusion-D** uses all input reads for de novo assembly followed by fusion detection. 

>TrinityFusion-UC has been found to be most generally useful for both fusion detection and exploring the assembled unmapped reads for potential transcripts of foreign origin, such as tumor viruses and microbes. Note, TrinityFusion-D is included for the sake of completeness, but **TrinityFusion-C and TrinityFusion-UC were found far more impactful** and in most cases these alternative modes should be used. In particular, 

## Installing TrinityFusion

TrinityFusion can be downloaded from the [TrinityFusion Releases site](https://github.com/trinityrnaseq/TrinityFusion/releases).   Simply unpack the code and it's ready to use (no compilation necessary).

There are, however, other software dependencies:

* The [Trinity assembler](https://github.com/trinityrnaseq/trinityrnaseq/releases)
* [GMAP version 2017-11-15](http://research-pub.gene.com/gmap/src/gmap-gsnap-2017-11-15.tar.gz)
* [Bowtie2 aligner](https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.3.3.1/bowtie2-2.3.3.1-linux-x86_64.zip/download)

Preferably, user our [TrinityFusion Docker Image](https://hub.docker.com/r/trinityctat/trinityfusion), which comes with everything it needs fully installed.  The Dockerfile is included in the TrinityFusion source distribution, for those curious to see the full installation routine for building the Docker image.

## Running TrinityFusion

