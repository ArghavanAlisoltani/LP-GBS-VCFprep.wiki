#### Generate a compact per-variant heterozygosity summary from a VCF so you can roll it up by scaffold and decide which duplicated scaffolds to keep vs discard based on heterozygosity signal. 

### What het_summary_parallel.sh does?

Reads a VCF (headers skipped).
For each site, counts how many samples are heterozygous (0/1 or 1/0) among columns 10+.
Emits a TSV with: CHROM, POS, ID, NUM_HET, PCT_HET.

---

### Script
** make sure to change the following part in the last line of the script to include your path: /path/to/vcfs/*.vcf

```
parallel -j 16 "mkdir -p het_summaries; \
awk -F'\t' 'BEGIN { OFS=\"\t\"; print \"CHROM\", \"POS\", \"ID\", \"NUM_HET\", \"PCT_HET\" } \
/^#/ { next } \
{ chrom=\$1; pos=\$2; id=\$3; n_het=0; n_samples=0; \
  for (i=10; i<=NF; i++) { if (\$i ~ /^0\/1/ || \$i ~ /^1\/0/) n_het++; n_samples++; } \
  pct_het=(n_het/n_samples)*100; \
  printf \"%s\t%s\t%s\t%d\t%.2f%%\\n\", chrom, pos, id, n_het, pct_het; }' {} \
> het_summaries/{/.}.het_summary.tsv" ::: /path/*.vcf

```

