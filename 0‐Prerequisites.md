### Requirements for running various scripts

GNU Parallel
awk (gawk/mawk/posix awk)
bcftools

---
### Stats on original data
#### get the range of positions for the original VCF file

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