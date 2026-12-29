---
license: cc-by-4.0
configs:
  - config_name: default
    data_files: benchmark-2027-v1.jsonl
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

A deterministic, cross-checked ground-truth benchmark covering **21 country-specific tax, payroll, and real-estate calculators** (**889 test cases**). The production engine and an independently written reference program agree on every case. **261 cases** also match figures published by a government agency.

Every case includes structured inputs, expected outputs, tolerance bounds, a note on where the expected values come from, and a link that opens the same calculation on [calcdream.com](https://calcdream.com/) with its steps. The inputs sit after the `#` in the link, so your browser does not send them to our server when it loads the page.

## Where the Expected Values Come From

Not every answer has a government source. Check `source_kind` before you treat a case as official:

| `source_kind` | Cases | Meaning |
|---|---|---|
| `official` | 280 | Built from a government publication, with a link in `source_url`. In 261 of them, at least one output is a published figure; `official_printed_fields` lists which ones. |
| `reference_impl` | 588 | Computed by our independent reference program. 4 have a source link. |
| `derived` | 21 | Worked out by hand from the written rules. 4 have a source link. |

- **288 of the 889 cases** have a source link. The other 601 do not.
- **476 of the 8,812 expected values** are figures published by a government agency. The rest are calculated.
- Some source notes (`source_title`) are in Chinese or name internal files.

## Why This Benchmark Exists

Large language models frequently hallucinate statutory tax brackets, FICA/CPP/EI ceilings, Canadian semi-annual mortgage compounding (`(1 + j/2)^(2/12) - 1`), and tiered property transfer tax exemptions. The expected values here come from two separate programs that must agree, plus published figures where we found them:

1. **Production engine** (`@calcdream/engine`): decimal arithmetic, no AI at runtime.
2. **Independent Python reference program**: written from the specification, not from the engine's code.
3. **Published government figures**, for the 261 cases above. Sources include the IRS, the Canada Revenue Agency, CMHC, the Financial Consumer Agency of Canada, the U.S. Consumer Financial Protection Bureau, British Columbia, Ontario, California and New York.

If both programs share a mistake, a case with no published figure would not reveal it. If you find an error, please open an issue on GitHub.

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
- `benchmark-2027-v1.json` — Full structured bundle including calculator metadata and the rule sources for each calculator.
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
