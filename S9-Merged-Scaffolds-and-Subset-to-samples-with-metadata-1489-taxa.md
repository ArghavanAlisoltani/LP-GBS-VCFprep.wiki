### The below steps are being used for sorting, merging, filtering for samples of interests and sample renaming  based on the results generated in S7.

---
### S9a Sorting
### vcftools and gnu-parallel are required modules
---
### Script 
```
# 1) choose an output folder you can write to
out=/path/sorted
mkdir -p "$out"

# 2) run in parallel, with per-file stderr logs and a progress bar
parallel --bar -j16 \
  'vcf-sort {} > '"$out"'/{/.}.sorted.vcf 2> '"$out"'/{/.}.log' \
  ::: /path_to/S7_two_rules_filter/tworules_filtered/*.vcf
```
---
### S9b Merging
### vcftools and gnu-parallel are required modules
---
### Script 
#### ordered_scaff.txt file is to guide for merging order

```
cd sorted 
vcf-concat $(cat ordered_scaff.txt) > ../All_merged_sorted_tworules.vcf

```
---
### S9c keeping samples of interest

### script 
```
/^#CHROM/ {
    for (i=1; i<=NF; i++) {
        if (i <= 9 || $i in samples_to_keep) {
            keep_idx[i] = 1
            col_order[++n] = i
        }
    }
    # print header
    for (i=1; i<=n; i++) {
        printf "%s%s", $(col_order[i]), (i<n ? "\t" : "\n")
    }
    next
}
{
    for (i=1; i<=n; i++) {
        printf "%s%s", $(col_order[i]), (i<n ? "\t" : "\n")
    }
}
' /path/to/All_merged_sorted_tworules.vcf > All_taxa_merged_sorted_tworules.vcf

```
---
### S9D renaming samples
### script
```
awk 'BEGIN{OFS="\t"}
  /^##/ { print; next }                                   # pass meta
  /^#CHROM/ {                                             # rename samples
    for (i=10; i<=NF; i++) {
      n=split($i,a,"_"); $i=a[n]
    }
    print; next
  }
  { print }                                               # body
' All_taxa_merged_sorted_tworules.vcf > renamed_samples_1489_merged_sorted_tworules.vcf
```