
# 2.1 Input

GWASSTUDIO requires as input a query file containing information about the studies to retrieve.

# 2.1.1 Query file

The query can be done on any of the information used during the ingestion of the data. Below there is an example of query file

<details>
  <summary> data/search_ukb_d.txt </summary>

  ```

project: UKB
study: d
category: GWAS

trait:
  - desc: skin and subcutaneous tissue
  - desc: Z42
  - desc: pregnancy

output:
  - build
  - population
  - notes.sex
  - notes.source_id
  - total.samples
  - total.cases
  - total.controls
  - trait.desc

```
</details>

<br>

# 2.2 Command

The export is done using the command ```gwasstudio export```. The following type of options are available

| Options | Description |
| --- | --- |
| `--uri` | Given a BED file tab separated with CHR,START,END it will retrieve all these regions from all the traits [required] |
| `--maf` | Minor allele frequency to filter the summary statistics |
| `--attr` | A string defining the columns to get as results from the query (Example MLOG10P, EAF, EA, NEA) |
| `--search-file` | A file containing the attributes filter to search a study [required] |
| `--snp-list-file` | A list of SNPs stored in a file with column CHR POS tab separated. |
| `--export-all` | Export the entire summary statistics data |
| `--locusbreaker` | It run the locusbreaker program to divide a summary statistics in independent genomic regions according to their p-value  |
| `--pvalue-sig` | Maximum log10 p-value threshold within the window |
| `--pvalue-limit` | Log10 p-value threshold for loci borders  |
| `--hole-size` | Minimum pair-base distance between SNPs in different loci (default: 250000) |

<br>

Example of command

<br>

``` bash

gwasstudio export --search-file search_ukb_d.txt --attr NEA,EA,EAF --maf 0.01 --uri destination --snp-list-file hapmap3/hapmap3_snps.csv

```

# 2.1 Output

