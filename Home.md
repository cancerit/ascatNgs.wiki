Welcome to the ascatNgs wiki!

We will aim to provide both FAQ and guides for generating custom SNP profiles on this site.

_**!! This package is only suitable for WGS analysis, NOT WXS (exome/pulldown) !!**_

## General

* [Current protocols in Bioinformatics paper](http://onlinelibrary.wiley.com/doi/10.1002/cpbi.17/full)
  * [Protocol Correction format of copynumber.caveman.csv](Protocol-Correction---format-of-copynumber.caveman.csv)
* [Basic usage](Basic-usage)

## Reference data

Please ensure that any reference files you use have the appropriate contig naming conventions.  The GRCh37 examples here do not have a `chr` prefix.  You can simply update the names appropriately.

Reference files for Human GRCh37 can be found [here](ftp://ftp.sanger.ac.uk/pub/cancer/support-files/CPIB/ascatNgs/Human/GRCh37/).

For Human GRCh38 the relevant reference file can be obtained as described [here](https://github.com/cancerit/ascatNgs/issues/79#issuecomment-756138808)

There are a couple of methods available to generate the relevant SNP loci.

### Generating reference files from public VCF datasets

The pages listed here are tried and tested methods of generating `SnpGcCorrections.tsv` files from public datasets.  Generally these include helper scripts or commands known to work with the file format at time of creation.

 * [Human reference files from 1000 genomes VCFs](Human-reference-files-from-1000-genomes-VCFs)
 * [Mouse reference files using Mouse Genome Project VCF files](Mouse-reference-files-from-Mouse-Genome-Project-VCFs)

### Generating reference files from BWA-mem mapped normal BAM/CRAM files

The following page describes a generic way to create a custom `SnpGcCorrections.tsv` from your own normal sample data.

 * [Reference files from normal sample data](Reference-files-from-normal-sample-data)

### Generating species specific gender loci file
If you wish the program to do automatic gender detection then specify gender loci file to option `-locus`  
Create a species and build specific gender loci file in following format [ e.g., GRCh37d5_Y.loci]
```
Y       4546684
Y       2934912
Y       4550107
Y       4549638
``` 
 

