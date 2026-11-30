# Paycheck Calculator Open Tax Dataset (2026)

Structured 2026 US state income tax and employee payroll deduction parameters for all 50 states plus Washington, DC. Every figure is sourced from state revenue departments, labor agencies, or published withholding tables.

## Files

- `state-tax-parameters.csv`: Flat CSV table with one row per jurisdiction (51 rows).
- `state-tax-parameters.json`: Full structured dataset with bracket schedules, deductions, exemptions, employee payroll programs, supplemental rates, and primary source URLs.

## Field list

| Field | Description |
|---|---|
| `code` | Two-letter USPS jurisdiction code |
| `state` | Full jurisdiction name |
| `dataYear` | Tax year of the verified source (`2026`, or `2025` where a state has not yet published 2026 figures) |
| `taxType` | Income tax structure (`none`, `flat`, `progressive`, or state-specific schedule) |
| `topRatePercent` | Top marginal income tax rate in percent |
| `deductionType` | Standard deduction or personal exemption model |
| `standardDeductionSingle` | Single filer standard deduction in USD |
| `standardDeductionMarriedJoint` | Married filing jointly standard deduction in USD |
| `standardDeductionHeadOfHousehold` | Head of household standard deduction in USD |
| `exemptionPerPerson` | Personal exemption amount or credit per person in USD |
| `exemptionPerDependent` | Dependent exemption amount or credit in USD |
| `exemptionIsCredit` | Whether the exemption reduces tax directly rather than taxable income |
| `bracketsSingle` | JSON array of `{ limit, rate }` tax brackets for single filers |
| `bracketsMarriedJoint` | JSON array of `{ limit, rate }` tax brackets for married filing jointly |
| `payrollPrograms` | JSON array of employee-paid state payroll programs (SDI, TDI, FLI, PFML, FAMLI, UI) with `rate`, `wageBase`, `effectiveFrom`, `source`, and `verifiedOn` |
| `supplementalRate` | State supplemental wage withholding rate (decimal) |
| `source` | Primary agency URL for income tax figures |
| `verifiedOn` | ISO date when the primary source was last checked |

## How we verify

Each state's brackets, deductions, exemptions, supplemental withholding rate, and employee-paid payroll programs are checked directly against the state revenue department or labor agency's published 2026 withholding booklet, rate notice, or statute. Every record includes the primary source URL (`source`) and the date checked (`verifiedOn`). Automated tests verify worked examples with each tax line rounded to cents before summing net pay.

## Update policy

Parameters are rebuilt whenever a state agency publishes updated withholding formulas, indexed brackets, or payroll contribution rates. Corrections reported to `asif@paycheck-calculator.co` are reviewed and updated within five business days.

## License and attribution

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** (see `LICENSE`). You are free to share, adapt, and cite this dataset for journalism, research, education, or software with attribution:

Source: Paycheck Calculator (paycheck-calculator.co)
