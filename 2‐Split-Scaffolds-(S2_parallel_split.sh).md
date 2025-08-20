## Split a VCF into per-scaffold files (GNU Parallel + AWK)

#### This script splits a single VCF into multiple per-scaffold VCFs in parallel, preserving the header in each output file.

---

### Requirements

GNU Parallel

awk (gawk/mawk/posix awk)

### Inputs

corrected_pos.vcf: source VCF.

scaffold_ID_No.txt: newline-separated list of scaffold numbers (only numeric parts).

---

### Script
** In the last line of the script, replace /path/to/vcfs/*.vcf with the path to your VCF files.

```
parallel -j 16 -a scaffold_ID_No.txt \
  'awk -v c="scaffold_{}" \
    '\''BEGIN{OFS="\t"} /^#/ {print > (c".vcf")} !/^#/ && $1 == c {print > (c".vcf")}'\'' \
    /path/to/VCF/corrected_pos.vcf'
```
### Optional file organization

```
mkdir splitted_scaffolds
mv *.vcf splitted_scaffolds
```
