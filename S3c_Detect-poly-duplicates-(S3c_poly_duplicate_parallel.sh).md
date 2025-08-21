## Allele-Frequency Duplicates (VCF) — Parallel Runner
#### This page documents the GNU Parallel + Python workflow you pasted above. It scans each *.vcf file, finds duplicated sites (same CHROM:POS appearing >1 time), and for those duplicates computes allele counts and % frequencies per scaffold. One output CSV is produced per scaffold and per VCF.

---
### What the code does (in plain English)

Parallelizes over files: Uses GNU parallel to run the same Python logic on every *.vcf in the current directory (up to 16 at once).
Autodiscovers scaffolds: For each VCF, the Python code enumerates the CHROM values present (so you dont have to hard-code them).
Detects duplicates: Within each scaffold, positions (POS) with multiple rows are flagged as duplicates.
Computes allele frequencies: For every duplicated site, counts alleles observed in sample genotypes and reports % per allele.
Writes outputs per scaffold: Results go to polydup_summaries/<vcf-basename>.<scaffold>_allele_frequencies.csv.

Writes logs per VCF: Stderr/stdout of the Python run goes to polydup_summaries/<vcf-basename>.allele_freq.log.

---
### Prerequisites

GNU Parallel (e.g., sudo apt-get install parallel or brew install parallel)
Python 3.8+
Uses only the standard library (csv, collections, sys, os), no extra pip installs required.
VCF files with:
Standard header lines beginning with # and a #CHROM header line.
Genotype fields from column 10 onward (e.g., 0/0, 0/1, 1/2, .|., etc.).
Disk space for outputs in polydup_summaries/.

Tip: If your VCFs are bgzipped + indexed (.vcf.gz + .tbi), you can gunzip first or adapt the bash to target *.vcf.gz and pipe through zcat/bgzip -dc. The Python snippet here expects plain text VCF input paths.

---

### How to run
#### Run from the directory containing your *.vcf files:

###Script
** In the last line of the script, replace /path/to/vcfs/*.vcf with the path to your VCF files.

```
# Processes all *.vcf in parallel, up to 16 jobs
parallel -j 16 'mkdir -p polydup_summaries; \
python3 - "{}" > polydup_summaries/{/.}.allele_freq.log 2>&1 <<'"'"'PY'"'"'
import csv
from collections import defaultdict, Counter
import sys, os

# ===== Keep the core logic intact; only the input path is flexible =====
vcf_file = sys.argv[1]  # provided by GNU parallel placeholder {}
vcf_stem = os.path.basename(vcf_file)
vcf_stem = vcf_stem[:-4] if vcf_stem.lower().endswith(".vcf") else vcf_stem

# Get the header line (as in original)
with open(vcf_file) as f:
    for line in f:
        if line.startswith("#CHROM"):
            header = line.strip().split("\\t")
            break

# Autodiscover scaffolds (CHROMs) present in this VCF
scaffolds, seen = [], set()
with open(vcf_file) as f:
    for line in f:
        if line.startswith("#"):
            continue
        chrom = line.split("\\t", 1)[0]
        if chrom not in seen:
            seen.add(chrom)
            scaffolds.append(chrom)

# Process one scaffold at a time
for scaffold in scaffolds:
    print(f"Processing {scaffold}...")
    pos_lines = defaultdict(list)

    # First pass: collect only duplicated positions for this scaffold
    with open(vcf_file) as f:
        for line in f:
            if line.startswith("#"):
                continue
            fields = line.strip().split("\\t")
            if fields[0] != scaffold:
                continue
            pos = fields[1]
            pos_lines[pos].append(fields)

    # Get positions with >1 entry (duplicates)
    dup_pos = [pos for pos, vals in pos_lines.items() if len(vals) > 1]
    if not dup_pos:
        print(f"No duplicated sites in {scaffold}")
        continue

    out_file = os.path.join("polydup_summaries", f"{vcf_stem}.{scaffold}_allele_frequencies.csv")
    with open(out_file, "w", newline="") as csvfile:
        writer = csv.writer(csvfile)
        writer.writerow(["CHROM", "POS", "REF", "ALT", "Total Alleles", "Allele Frequencies"])

        for pos in dup_pos:
            for row in pos_lines[pos]:
                ref = row[3]
                alts = row[4].split(",")
                allele_map = {str(i): allele for i, allele in enumerate([ref] + alts)}

                genos = row[9:]
                allele_counts = Counter()
                total = 0

                for gt_field in genos:
                    gt = gt_field.split(":")[0]
                    if gt in (".", "./.", ".|."):
                        continue
                    for a in gt.replace("|", "/").split("/"):
                        if a in allele_map:
                            allele_counts[allele_map[a]] += 1
                            total += 1

                if total == 0:
                    freq_str = "NA"
                else:
                    freq_str = ", ".join(f"{allele}: {allele_counts[allele] / total * 100:.1f}%" for allele in allele_counts)

                writer.writerow([scaffold, pos, ref, row[4], total, freq_str])

    print(f" Done: {out_file}")
PY
' ::: /path/to/vcf/*.vcf

```
---
### Outputs
CSVs: polydup_summaries/<vcf-basename>.<scaffold>_allele_frequencies.csv
Log per VCF: polydup_summaries/<vcf-basename>.allele_freq.log

---

## Places you may want to customize

### Parallelism / cores
In the bash snippet: parallel -j 16 ...
Change 16 to match your machine or cluster allocation (e.g., -j 4, -j 32).

### Which files to process
At the very end: ::: *.vcf
Change to a different glob or path, e.g. ::: /data/vcfs/*.vcf or ::: $(find /data -name "*.vcf").

### Output directory
Inside the command: mkdir -p polydup_summaries and all Python writes go to polydup_summaries/.
Rename if you prefer: e.g., vcf_polydup_out/.