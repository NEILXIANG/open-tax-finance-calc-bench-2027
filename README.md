---
license: cc-by-4.0
language:
  - en
pretty_name: Open Tax, Payroll & Mortgage Verification Benchmark (2027 v1.0)
size_categories:
  - n<1K
task_categories:
  - question-answering
  - tabular-regression
tags:
  - finance
  - tax
  - payroll
  - mortgage
  - benchmark
  - numerical-reasoning
---

# Open Tax, Payroll & Mortgage Verification Benchmark (`2027 v1.0`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25746764.svg)](https://doi.org/10.5281/zenodo.25746764)

A deterministic, cross-checked ground-truth benchmark covering **21 country-specific tax, payroll, and real-estate calculators** (**889 reference-checked test cases**, including **261 cases taken directly from printed government examples and tables**).

Every case includes structured inputs, exact expected outputs, tolerance bounds, government source citations, and a **zero-tracking `#` fragment calculation link** on [calcdream.com](https://calcdream.com/) showing the full step-by-step derivation.

## Why This Benchmark Exists

Large language models frequently hallucinate statutory tax brackets, FICA/CPP/EI ceilings, Canadian semi-annual mortgage compounding (`(1 + j/2)^(2/12) - 1`), and tiered property transfer tax exemptions. Every expected value in this dataset is checked against:

1. **Official government publications & worked examples** (IRS, CRA, CMHC, BC Ministry of Finance, Ontario Ministry of Finance);
2. **Deterministic production engine** (`@calcdream/engine` decimal arithmetic, zero AI arithmetic at runtime);
3. **Independent Python reference implementation** written separately from the specification.

Full live test-suite summary: <https://calcdream.com/test-results>

## Included Country-Rule Calculators

| Calculator | Edition | Live Step-by-Step Tool |
|---|---|---|
| Mortgage Affordability Calculator (Canada) | `CA` | <https://calcdream.com/mortgage-affordability-calculator-canada> |
| B.C. Property Transfer Tax Calculator | `CA` | <https://calcdream.com/bc-property-transfer-tax-calculator> |
| Canada Paycheque Calculator | `CA` | <https://calcdream.com/canada-paycheck-calculator> |
| Home Buying Cost Calculator (Canada) | `CA` | <https://calcdream.com/home-buying-cost-calculator-canada> |
| Mortgage Calculator (Canada) | `CA` | <https://calcdream.com/mortgage-calculator-canada> |
| Mortgage Calculator | `US` | <https://calcdream.com/mortgage-calculator> |
| Ontario Land Transfer Tax Calculator | `CA` | <https://calcdream.com/ontario-land-transfer-tax-calculator> |
| US Federal Income Tax Calculator | `US` | <https://calcdream.com/federal-income-tax-calculator> |
| US Federal Paycheck Calculator | `US` | <https://calcdream.com/paycheck-calculator> |
| Alaska Paycheck Calculator | `US` | <https://calcdream.com/alaska-paycheck-calculator> |
| California Paycheck Calculator | `US` | <https://calcdream.com/california-paycheck-calculator> |
| Florida Paycheck Calculator | `US` | <https://calcdream.com/florida-paycheck-calculator> |
| New Hampshire Paycheck Calculator | `US` | <https://calcdream.com/new-hampshire-paycheck-calculator> |
| Nevada Paycheck Calculator | `US` | <https://calcdream.com/nevada-paycheck-calculator> |
| New York Paycheck Calculator | `US` | <https://calcdream.com/new-york-paycheck-calculator> |
| Pennsylvania Paycheck Calculator | `US` | <https://calcdream.com/pennsylvania-paycheck-calculator> |
| South Dakota Paycheck Calculator | `US` | <https://calcdream.com/south-dakota-paycheck-calculator> |
| Tennessee Paycheck Calculator | `US` | <https://calcdream.com/tennessee-paycheck-calculator> |
| Texas Paycheck Calculator | `US` | <https://calcdream.com/texas-paycheck-calculator> |
| Washington Paycheck Calculator | `US` | <https://calcdream.com/washington-paycheck-calculator> |
| Wyoming Paycheck Calculator | `US` | <https://calcdream.com/wyoming-paycheck-calculator> |

## Files

- `benchmark-2027-v1.jsonl` — Line-delimited JSON records ready for `datasets.load_dataset("json", data_files="benchmark-2027-v1.jsonl")` on Hugging Face or Kaggle.
- `benchmark-2027-v1.json` — Full structured bundle including calculator metadata and official statutory citations.
- `schema.json` — JSON Schema (Draft 2020-12) for each benchmark record.
- `CITATION.cff` — Machine-readable citation metadata for GitHub, Zenodo DOI, and academic papers.
- `LICENSE` — Creative Commons Attribution 4.0 International (`CC BY 4.0`).

## License & Attribution

Released under **CC BY 4.0** by **calcdream** ([https://calcdream.com/](https://calcdream.com/), operated by SHIANGFORD LABS LTD.). When publishing model evaluation scores, leaderboards, or derived datasets, please credit **calcdream** and link to <https://calcdream.com/> or <https://calcdream.com/test-results>.

## Mirrors & Permanent Citation

- **Zenodo Permanent DOI**: `10.5281/zenodo.25746764` (<https://doi.org/10.5281/zenodo.25746764>)
- **GitHub Repository**: <https://github.com/NEILXIANG/open-tax-finance-calc-bench-2027>
- **Kaggle Datasets**: <https://www.kaggle.com/datasets/neilxiang/open-tax-finance-calc-bench-2027>
- **Hugging Face Datasets**: <https://huggingface.co/datasets/neilxiang/open-tax-finance-calc-bench-2027>
