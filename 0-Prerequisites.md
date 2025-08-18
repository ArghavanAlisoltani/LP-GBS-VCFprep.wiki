Prerequisites

VCF must be bgzip-compressed and indexed (CSI index recommended for large scaffolds):

```
bcftools sort -T tmp -Oz -o input.sorted.vcf.gz input.vcf
bcftools index -f -c input.sorted.vcf.gz
```

Python packages: for calc_miss50.py you need cyvcf2 (pip install cyvcf2).

Keep enough disk space for intermediate files.