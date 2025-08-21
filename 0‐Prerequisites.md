### Requirements for running various scripts

#### GNU Parallel
#### awk (gawk/mawk/posix awk)
#### bcftools
#### python

---
## Stats on original data
### 1- get the range of positions for the original VCF file

```
echo -e "scaffold\tmin_pos\tmax_pos\tn_sites" > ranges_GBStags_to_Lpine.merged.scaffold.final.tsv
bcftools query -f '%CHROM\t%POS\n' GBStags_to_Lpine.merged.scaffold.final.vcf \
| awk '{
  c=$1; p=$2
  if (!(c in min) || p < min[c]) min[c] = p
  if (!(c in max) || p > max[c]) max[c] = p
  n[c]++
}
END {
  for (c in min) printf "%s\t%s\t%s\t%s\n", c, min[c], max[c], n[c]
}' | sort -k1,1V >> ranges_GBStags_to_Lpine.merged.scaffold.final.tsv
```

---
### 2- get the number of samples in the vcf file
#### you may want to repeat the following after filtering taxa step

```
awk -F'\t' '/^#CHROM/ {print NF-9}' GBStags_to_Lpine.merged.scaffold.final.vcf
```
