## Parallel VCF Duplicate-Site Finder (Python + GNU Parallel)

### Overview

#### This snippet scans each VCF for duplicate genomic positions (same CHROM:POS) and reports how many times each duplicated site appears. It keeps the original Python “main” logic intact and simply feeds each *.vcf file to it in parallel using GNU Parallel. One output file is produced per VCF.

---
### What it does
For each non-header line, grabs CHROM and POS, builds a chrom:pos key, and counts occurrences.
Prints only keys with counts > 1 (duplicates) along with their counts.
Runs across all *.vcf in the current directory with -j 16 parallel workers.
Writes outputs to dup_summaries/<vcf-basename>.duplicates.txt.

---

### Prerequisites

GNU Parallel (e.g., sudo apt-get install parallel or via Homebrew)
Python 3.7+
Standard Unix tools (bash)
No third-party Python libraries required (uses only collections.defaultdict from the standard library)

---

### How to run
#### From the directory containing your *.vcf files:

### Script
** In the last line of the script, replace /path/to/vcfs/*.vcf with the path to your VCF files.


```
parallel -j 16 'mkdir -p dup_summaries; \
python3 - "{}" > dup_summaries/{/.}.duplicates.txt <<'"'"'PY'"'"'
from collections import defaultdict
import sys

# main logic unchanged; vcf file path comes from argv
vcf_file = sys.argv[1]

pos_count = defaultdict(int)

with open(vcf_file) as f:
    for line in f:
        if line.startswith("#"):
            continue
        chrom, pos = line.split("\t")[0:2]
        key = f"{chrom}:{pos}"
        pos_count[key] += 1

duplicates = {k: v for k, v in pos_count.items() if v > 1}
for k, v in duplicates.items():
    print(f"Duplicate at {k}, count: {v}")
PY
' ::: /path/to/vcfs/*.vcf
```
---
### Outputs

#### One file per input VCF in dup_summaries/, e.g.:
dup_summaries/sample1.duplicates.txt

#### Lines look like: Duplicate at scaffold_10:12345, count: 3

---
### Places users may want to change

#### Parallelism: -j 16 → set to match your CPU/cluster cores.
#### Input pattern: ::: *.vcf → change if your files use another pattern (e.g., *.vcf.gz after decompressing).
#### Output location/name: dup_summaries/ and the suffix .duplicates.txt → rename as desired.
---
#### Memory considerations: Very large VCFs will store many positions in memory. If needed, consider chunking by chromosome or streaming to an intermediate on-disk key/value store.