Welcome to the ascatNgs wiki!

We will aim to provide both FAQ and guides for generating custom SNP profiles on this site.

_**!! This package is only suitable for WGS analysis, NOT WXS (exome/pulldown) !!**_

## General

[Basic usage](Basic-usage)

## Reference data

Reference files for Human GRCh37 can be found [here](ftp://ftp.sanger.ac.uk/pub/cancer/support-files/CPIB/ascatNgs/Human/GRCh37/).

There are a couple of methods available to generate the relevant SNP loci.

### Generating reference files from public VCF datasets

The pages listed here are tried and tested methods of generating `SnpGcCorrections.tsv` files from public datasets.  Generally these include helper scripts or commands known to work with the file format at time of creation.

 * [Human reference files from 1000 genomes VCFs](Human-reference-files-from-1000-genomes-VCFs)
 * [Mouse reference files using Mouse Genome Project VCF files](Mouse-reference-files-from-Mouse-Genome-Project-VCFs)

### Generating reference files from BWA-mem mapped normal BAM/CRAM files

The following page describes a generic way to create a custom `SnpGcCorrections.tsv` from your own normal sample data.

 * [Reference files from normal sample data](Reference-files-from-normal-sample-data)