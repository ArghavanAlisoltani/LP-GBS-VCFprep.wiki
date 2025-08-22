### What this does (in one sentence)

Filters each input VCF to only those variant lines where any sample is heterozygous, preserving the original headers. One filtered VCF is written per input file.

---
### Prerequisites
Python 3.8+
GNU Parallel (e.g., sudo apt-get install parallel or brew install parallel)
pandas (only because the original code imports it)
Install: pip install pandas
Note: The script does not actually use pandas. You can safely remove import pandas as pd from the code to drop this dependency.

---
### Script
#### ** In the last line of the script, replace /path/to/vcfs/*.vcf with the path to your VCF files.

```

# Run from the directory containing your *.vcf files
parallel -j 16 'mkdir -p het_filtered; \
python3 - "{}" > het_filtered/{/.}.het_filter.log 2>&1 <<'"'"'PY'"'"'
import pandas as pd
import sys, os

# keep the core logic; only make input/output flexible
vcf_file = sys.argv[1]  # path provided by GNU parallel placeholder {}
vcf_stem = os.path.basename(vcf_file)
vcf_stem = vcf_stem[:-4] if vcf_stem.lower().endswith(".vcf") else vcf_stem
output_file = os.path.join("het_filtered", f"{vcf_stem}_het_filtered.vcf")

def is_heterozygous(geno):
    return any(g not in {"0", "1", "2", "."} and g[0] != g[2] for g in geno if "/" in g or "|" in g)

with open(vcf_file, "r") as fin, open(output_file, "w") as fout:
    for line in fin:
        if line.startswith("#"):
            fout.write(line)
        else:
            fields = line.strip().split("\t")
            genotypes = fields[9:]
            # Extract only genotype strings (before any ':' like 0/1:...)
            gt_calls = [g.split(":")[0] for g in genotypes]
            if any("/" in g and g.split("/")[0] != g.split("/")[1] for g in gt_calls if g != "./."):
                fout.write(line)
PY
' ::: /path/to/vcfs/*.vcf

```

---
### Outputs
Filtered VCFs: het_filtered/<vcf-basename>_het_filtered.vcf
Per-file logs: het_filtered/<vcf-basename>.het_filter.log
---

Customization Points (what you might want to change)

Parallelism / throughput

-j 16 → change to match your CPU/core count.

Which files to process
The tail of the command is ::: /path/to/vcfs/*.vcf
Change the glob (e.g., data/*.vcf, **/*.vcf) or feed an explicit list.
Output location & naming
Output directory: het_filtered/ (created if missing).

Output suffix: "_het_filtered.vcf".

Edit these two lines if you prefer a different path or suffix:

```
output_file = os.path.join("het_filtered", f"{vcf_stem}_het_filtered.vcf")
```