# TrinityFusion - Fusion and foreign transcript detection via RNA-seq de novo assembly

TrinityFusion leverages chimeric and unmapped reads to assemble fusion transcripts and transcripts of likely foreign origin (microbes and viruses), as a way of facilitating analysis of cancer transcriptomes.

TrinityFusion performs de novo transcriptome assembly from RNA-seq data using Trinity, and uses GMAP to identify candidate fusion transcripts.  Bowtie2 is finally used to capture the reads that support the fusion, and fusion candidates are filtered according to evidence support and characteristics of the fusion gene partners. An overview of the process is illustrated below:

<img src="images/TrinityFusion_overview.png" width=450 />


