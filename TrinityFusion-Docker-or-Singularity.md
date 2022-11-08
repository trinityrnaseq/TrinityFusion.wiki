# Run TrinityFusion Using Docker or Singularity

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/docker_logo.svg" width=500 />

If you have [Docker](https://www.docker.com/) installed, you can pull [our image from DockerHub](https://hub.docker.com/r/trinityctat/trinityfusion), which contains Trinity and all software used for downstream analyses supported within the larger Trinity framework.

Pull the latest Docker image for TrinityFusion like so:

    % docker pull trinityctat/trinityfusion


Run TrinityFusion like so (eg. as shown where with a very small test data set):

```
    % docker run --rm \
      -v `pwd`:/data \
      -v /path/to/ctat_genome_lib_build_dir:/ctat_genome_lib:ro \
      trinityctat/trinityfusion \
      /usr/local/src/TrinityFusion/TrinityFusion \
      --left_fq /data/reads_1.fq.gz \
      --right_fq /data/reads_2.fq.gz  \
      --output_dir /data/TrinityFusion-UC_outdir-Docker \
      --chimeric_junctions /data/Chimeric.out.junction \
      --aligned_bam /data/Aligned.out.bam \
      --genome_lib_dir /ctat_genome_lib
```

<a name='trinity_singularity'></a>
# Running TrinityFusion Using Singularity

<img src="https://raw.githubusercontent.com/wiki/trinityrnaseq/trinityrnaseq/images/singularity_logo.png" width=200 >

Singularity is easier and safer to use than Docker, and is our preferred method for running TrinityFusion. All modern releases of TrinityFusion have a Singularity image (.simg) offered for download from the [CTAT Singularity download site](https://data.broadinstitute.org/Trinity/CTAT_SINGULARITY/TrinityFusion/).  If you have [Singularity](https://sylabs.io/docs/) installed and the .simg file downloaded, you can run Trinity like so:

```

    %  singularity exec -e \
          -B /path/to/ctat_genome_lib_build_dir:/ctat_genome_lib:ro \
          TrinityFusion.simg \
          /usr/local/src/TrinityFusion/TrinityFusion \
          --left_fq reads_1.fq.gz \
          --right_fq reads_2.fq.gz \
          --output_dir TrinityFusion-UC_outdir-Singularity \
          --chimeric_junctions Chimeric.out.junction \
          --aligned_bam Aligned.out.bam \
          --genome_lib_dir /ctat_genome_lib

```


