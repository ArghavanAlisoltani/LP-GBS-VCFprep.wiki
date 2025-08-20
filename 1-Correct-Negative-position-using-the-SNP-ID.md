# VCF POS Correction from ID — Guide

### This page documents a tiny Bash wrapper around an `awk` one-liner that updates the **POS** field (column 2) in a VCF by extracting the *true position* from the **ID** field (column 3). It keeps header lines unchanged.

---

### Note
#### POS Overflow in bcftools / vcftools

POS is stored as a 32-bit signed integer. Max representable value: 2,147,483,647 (2³¹−1). Positions greater than 2,147,483,647 wrap into the negative range due to two’s-complement overflow.

#### Rule

Let x be the true position and y the stored value:

If x ≤ 2,147,483,647 → y = x

If x > 2,147,483,647 → y = x − 4,294,967,296 (= x − 2³², negative)

#### Recovering the original position

Given a negative stored value y:
x = y + 4,294,967,296

---

---

## Overview

- **Input:** Any VCF (plain or streamed via `stdin`).
- **Output:** A VCF where each data line’s POS is replaced with the 3rd underscore-delimited token from the ID (i.e., `split($3, id_parts, "_")` and uses `id_parts[3]`).
- **Headers (**``**)** are passed through untouched.

> The estimated run time is approximately 14 minutes

> **Assumption:** Your ID field is underscore (`_`) separated and the 3rd token equals the true genomic position. Example ID: `scaf_001_123456_snpA` → `POS=123456`.

---

## Requirements

- **OS:** Linux or macOS. (Windows via **WSL** or **Git Bash** works.)
- **Tools:** `bash`, `awk`, standard coreutils.
- **No Python/R needed.**

---

## Installation

1. Add the script below to your repository as `S1_vcf_set_pos_from_id.sh`.
2. Make it executable:
   ```bash
   chmod +x S1_vcf_set_pos_from_id.sh
   ```
3. (Optional) Place it in your `PATH`, e.g. `~/bin`.

---

## Script

```bash
#!/usr/bin/env bash
# S1_vcf_set_pos_from_id.sh
# Update VCF POS column from the 3rd underscore-delimited token in the ID column.
# Usage:
#   S1_vcf_set_pos_from_id.sh <input.vcf|-> <output.vcf|->
# Examples:
#   S1_vcf_set_pos_from_id.sh input.vcf corrected.vcf
#   zcat input.vcf.gz | S1_vcf_set_pos_from_id.sh - corrected.vcf
#   S1_vcf_set_pos_from_id.sh input.vcf -   # writes to stdout

set -euo pipefail

in="${1:-}"
out="${2:-}"

if [[ -z "${in}" || -z "${out}" ]]; then
  echo "Usage: $0 <input.vcf|-> <output.vcf|->" >&2
  exit 1
fi

# Allow stdin/stdout via "-"
[[ "$in"  == "-" ]] && in="/dev/stdin"
[[ "$out" == "-" ]] && out="/dev/stdout"

awk -F'\t' '
BEGIN { OFS="\t" }
# Keep header lines unchanged
/^#/ { print; next }

# For data lines
{
  # Extract true position from SNP ID (3rd field), assuming ID like: something_something_truePOS_...
  split($3, id_parts, "_")
  true_pos = id_parts[3]
  $2 = true_pos   # Replace POS column with the extracted value
  print
}
' "$in" > "$out"
```

---

## Usage

**Syntax**

```bash
S1_vcf_set_pos_from_id.sh <input.vcf|-> <output.vcf|->
```

**Meaning of **``

| Argument | Value | Behavior            |
| -------- | ----- | ------------------- |
| input    | `-`   | Read from **stdin** |
| output   | `-`   | Write to **stdout** |

**Examples**

```bash
# File → File
S1_vcf_set_pos_from_id.sh GBStags_to_Lpine.merged.scaffold.final.vcf corrected_pos.vcf

# Gzipped → File
zcat input.vcf.gz | S1_vcf_set_pos_from_id.sh - corrected_pos.vcf

# File → Stdout (useful for piping to bgzip)
S1_vcf_set_pos_from_id.sh input.vcf - | bgzip > corrected.vcf.gz

# Stream → Stream
zcat input.vcf.gz | S1_vcf_set_pos_from_id.sh - - | bgzip > corrected.vcf.gz
```

> **Tip:** To index the result: `tabix -p vcf corrected.vcf.gz`

---

## ID Format Assumption & Customization

This script expects:

- **Delimiter:** underscore (`_`).
- **Token position:** the **3rd** token in the ID is the true position.

**Your IDs differ?** Adapt the AWK `split` or the index:

```awk
split($3, id_parts, "-")  # different delimiter
true_pos = id_parts[2]     # pick another token
```

> The above are examples only—**not** part of the default script.

---

## Validation

Use these quick checks on a small sample before running on the full dataset.

**1) Confirm headers are preserved**

```bash
grep -n '^#' -n corrected_pos.vcf | head
```

**2) Spot-check POS replacement**

```bash
# Print first 5 non-header lines with CHROM, POS, ID
awk -F'\t' 'BEGIN{OFS="\t"} !/^#/ {print $1,$2,$3; if(++n==5) exit}' corrected_pos.vcf
```

**3) Verify POS equals 3rd ID token**

```bash
awk -F'\t' 'BEGIN{ok=1} !/^#/ {split($3,a,"_"); if($2!=a[3]) {ok=0; exit}} END{exit(ok?0:1)}' corrected_pos.vcf && echo OK || echo MISMATCH
```



