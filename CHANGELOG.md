# Changelog

## v2026.5 (2026-12-01)

- **Maryland (MD):** Replaced single hardcoded 3.20% local rate with all 23 Maryland counties, Baltimore City, and the 2.25% nonresident local tax rate (`localTaxes` array in `state-tax-parameters.json`), including graduated local brackets for Anne Arundel County (`2.70% / 2.94% / 3.20%`) and Frederick County (`2.25% / 2.75% / 2.96% / 3.20%`). Source: Comptroller of Maryland CPB Memo "2026 Maryland State and Local Income Tax Withholding Information" (Feb 4, 2026) and 2026 Maryland Employer Withholding Guide.

## v2026.4 (2026-12-01)

- **Indiana (IN):** Added all 92 Indiana county income tax rates (`localTaxes` array in `state-tax-parameters.json`, e.g. Marion `0.0202`, Hamilton `0.011`, Allen `0.0159`, Lake `0.015`, Boone `0.0171`), `basis: "state_taxable_income"` (annual wages minus Indiana WH-4 exemptions). Source: Indiana DOR Departmental Notice #1, Rev. 09/26, effective October 1, 2026 (`https://www.in.gov/dor/files/dn01.pdf`).

## v2026.3 (2026-12-01)

Reconciled 2026 state parameters against each state's official 2026 **employer withholding** tables and formulas:

- **Mississippi (MS):** Flat `4.7%` on all taxable income -> `0%` on first `$10,000` of taxable income, `4.0%` above; added Head of Family standard deduction (`$3,400`), Head of Family personal exemption (`$9,500`), and dependent exemption (`$1,500`). Source: Mississippi DOR Publication 89-700-25-1 (`https://www.dor.ms.gov/`).
- **Utah (UT):** Flat `4.65%` with `$2,111` dependent credit -> `4.45%` with Pub. 14 Schedule 7 withholding allowance (`$485` single / `$970` married, phased out at `1.3%` over `$9,348` / `$18,696`). Source: Utah State Tax Commission Publication 14, Rev. 4/26, effective June 1, 2026 (`https://tax.utah.gov/forms/pubs/pub-14.pdf`).
- **Idaho (ID):** Flat `5.8%` with 2025 standard deduction (`$15,750` / `$31,500`) -> `5.3%` with `$16,100` single/HoH and `$32,200` married standard deduction, `$0` allowances. Source: Idaho State Tax Commission EPB00744 & EPB00745, rev. 07-23-2026 (`https://tax.idaho.gov/`).
- **California (CA):** Method B Table 4 exemption credit `$153` personal / `$475` dependent -> `$168.30` per allowance; removed non-withholding standard-deduction phase-out; kept Table 3 standard deduction `$5,706` / `$11,412` (`dataYear: 2026`). Source: California EDD 2026 Method B (`https://edd.ca.gov/`).
- **Hawaii (HI):** Personal/dependent withholding allowance `null` -> `$1,144` per HW-4 allowance. Source: Hawaii DOTAX 2026 Booklet A (`https://tax.hawaii.gov/`).
- **Ohio (OH):** Return-only tiered exemption (`$2,400`/`$2,150`/`$1,900`, not subtracted) -> `$650` per Form IT-4 exemption, subtracted from taxable wages. Source: Ohio DOT Employer Withholding Tax Tables effective August 1, 2026 (`https://tax.ohio.gov/`).
- **Illinois (IL):** Added dependent basic allowance `perDependent: $2,925`. Source: Illinois DOR 2026 Booklet IL-700-T (`https://tax.illinois.gov/`).
- **Maryland (MD):** Standard deduction `$3,350` / `$6,700` -> `$3,400` / `$6,800` and added `perDependent: $3,200`. Source: Comptroller of Maryland 2026 Employer Withholding Guide (`https://www.marylandcomptroller.gov/`).
- **Virginia (VA):** Added `perDependent: $930`. Source: Virginia Dept. of Taxation Withholding Formula (`https://www.tax.virginia.gov/`).
- **Michigan (MI):** Added `perDependent: $5,900`. Source: Michigan Treasury 2026 Form 446 (`https://www.michigan.gov/taxes/`).
- **Delaware (DE):** Added `perDependent: $110` tax credit. Source: Delaware Division of Revenue Form DE-W4 (`https://revenue.delaware.gov/`).
- **Alabama (AL):** Added Head of Family (`hoh`) sliding standard deduction (`$5,200` to `$2,500`), Head of Family exemption (`$3,000`), and AGI-tiered dependent exemption (`$1,000` <= `$50k`, `$500` <= `$100k`, `$300` > `$100k`). Source: Alabama DOR `whbooklet_0126.pdf` (`https://revenue.alabama.gov/`).
- **New Jersey (NJ) & New Mexico (NM):** Added Head of Household (`hoh`) withholding brackets (NJ-WT Rate Schedule B; NM FYI-104 HH table).

## v2026.2 (2026-11-30)

- Added Washington Paid Leave and WA Cares payroll programs, full CC BY 4.0 license text, and verification dates.

## v2026.1 (2026-11-30)

- Initial 2026 open tax dataset release (51 jurisdictions).
