## Convert multi allelic to biallelic

---
### What the code does?


---
### Script
** In the last line of the script, replace /path/to/het_ref_filtered with the path to your VCF files generated in S5 step.

```
# Change the path if needed; this targets VCFs produced in the previous step
find /path/to/het_ref_filtered -maxdepth 1 -type f -name '*.vcf' \
| parallel -j 16 'mkdir -p biallelic_filtered; \
python3 - "{}" > biallelic_filtered/{= s:.*/::; s:\.vcf$::; =}.biallelic_filter.log 2>&1 <<'"'"'PY'"'"'
from collections import defaultdict, Counter
import sys, os

# -------- flexible input/output, core logic preserved --------
vcf_in = sys.argv[1]
stem = os.path.basename(vcf_in)
if stem.lower().endswith(".vcf"):
    stem = stem[:-4]

# If the input name ends with _het_ref_filtered, drop that before adding _biallelic_filtered
base_stem = stem[:-len("_het_ref_filtered")] if stem.endswith("_het_ref_filtered") else stem
out_dir = "biallelic_filtered"
os.makedirs(out_dir, exist_ok=True)
vcf_out = os.path.join(out_dir, f"{base_stem}_biallelic_filtered.vcf")

def parse_genotypes(allele_strs):
    """Convert genotype string to list of alleles, e.g. '0/1' => ['0', '1']."""
    return allele_strs.replace("|", "/").split("/") if "." not in allele_strs else []

def extract_alleles(ref, alt):
    """Return list of alleles where 0=ref, 1=first alt, etc."""
    return [ref] + alt.split(",")

def get_allele_counts(geno_list):
    """Count all allele occurrences from list of genotype strings."""
    counts = Counter()
    for g in geno_list:
        if g.startswith("./.") or "." in g:
            continue
        alleles = parse_genotypes(g.split(":")[0])
        for a in alleles:
            counts[a] += 1
    return counts

def filter_to_top_two(line):
    cols = line.strip().split("\t")
    if len(cols) < 10:
        return line  # malformed or no samples; leave unchanged

    ref = cols[3]
    alt = cols[4]
    all_alleles = extract_alleles(ref, alt)
    sample_data = cols[9:]
    counts = get_allele_counts(sample_data)

    # Already biallelic or monomorphic -> keep as-is
    if len(all_alleles) <= 2:
        return line

    # Ensure we only keep ONE non-ref allele:
    # pick the single most frequent non-ref allele; tie-break by lowest index.
    # If no counts at all, keep the line unchanged (no basis to choose).
    nonref_items = [(a, counts.get(a, 0)) for a in set(str(i) for i in range(1, len(all_alleles)))]
    if not any(c > 0 for _, c in nonref_items):
        return line

    best_nonref = sorted(nonref_items, key=lambda x: (-x[1], int(x[0])))[0][0]  # e.g., "1"
    keep_set = {"0", best_nonref}

    # Rewrite genotypes: any allele not in keep_set => "./."
    format_fields = cols[8].split(":")
    if "GT" not in format_fields:
        return line  # cannot safely rewrite; keep original
    gt_idx = format_fields.index("GT")

    new_samples = []
    for s in sample_data:
        parts = s.split(":")
        if len(parts) <= gt_idx:
            new_samples.append(s)
            continue
        alleles = parse_genotypes(parts[gt_idx])
        if not alleles or any(a not in keep_set for a in alleles):
            parts[gt_idx] = "./."
        new_samples.append(":".join(parts))

    # Rewrite ALT to contain only the chosen non-ref allele
    alt_list = alt.split(",")
    idx = int(best_nonref) - 1  # convert "1" -> 0-based
    new_alt = alt_list[idx] if 0 <= idx < len(alt_list) else "."
    cols[4] = new_alt
    cols[9:] = new_samples
    return "\t".join(cols) + "\n"

# --- Main execution (only vcf_in/out made flexible) ---
with open(vcf_in) as fin, open(vcf_out, "w") as fout:
    for line in fin:
        if line.startswith("#"):
            fout.write(line)
        else:
            fout.write(filter_to_top_two(line))
PY'
```
