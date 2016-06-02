The human GRCh37 SnpGcCorrection file can be found here

If you wish it is possible to build a custom version using the [1000 genomes](http://www.1000genomes.org/) dataset.  A very simplistic approach would be:

````
$ export TG_DATA=ftp://ftp.ensembl.org/pub/grch37/release-83/variation/vcf/homo_sapiens/1000GENOMES-phase_3.vcf.gz
$ curl -sSL $TG_DATA | zgrep -F 'E_Multiple_observations' | grep -F 'TSA=SNV' |\
 perl -ane '\
 next if($F[0] !~ m/^\d+$/ && $F[0] !~ m/^[XY]$/); \
 next if($F[0] eq $l_c && $F[1]-1000 < $l_p); \
 $F[7]=~m/MAF=([^;]+)/; next if($1 < 0.05); \
 printf "%s\t%s\t%d\n", $F[2],$F[0],$F[1]; \
 $l_c=$F[0]; $l_p=$F[1]; \
 ' > SnpPositions_GRCh37_1000g.tsv
````

This example filters on:

| Field or info tag | Description | Value | Correlates to |
| --- | --- | --- | --- |
| INFO.E_Multiple_observations | SNP has evidence from multiple sources | presence | `zgrep -F 'E_Multiple_observations'` |
| INFO.TSA | Type of sequence alteration | SNV | `grep -F 'TSA=SNV'` | 
| CHROM | Chromosome/contig | completely numeric and X/Y| `next if($F[0] !~ m/^\d+$/ && $F[0] !~ m/^[XY]$/);` |
| POS | Minimum distance between events | 1000 | `next if($F[0] eq $l_c && $F[1]-1000 < $l_p);` |
| INFO.MAF | Minor Allele Fraction, in 1000 genomes this is the fraction of donors exhibiting the allele | 0.05 | `$F[7]=~m/MAF=([^;]+)/; next if($1 < 0.05);` |

The table above is ordered as the command above is doing the filter to aid with understanding.