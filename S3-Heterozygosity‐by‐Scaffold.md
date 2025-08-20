Generate a compact per-variant heterozygosity summary from a VCF so you can roll it up by scaffold and decide which duplicated scaffolds to keep vs discard based on heterozygosity signal. 

What 
Reads a VCF (headers skipped).

For each site, counts how many samples are heterozygous (0/1 or 1/0) among columns 10+.

Emits a TSV with: CHROM, POS, ID, NUM_HET, PCT_HET.