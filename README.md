# India petrol and diesel price split, oil company margins and fuel taxes, 2018 to 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25006977.svg)](https://doi.org/10.5281/zenodo.25006977)

Data behind the FastNus Group Research report **[Petrol and diesel can get cheaper only once Brent holds below about USD 93 a barrel](https://fastnusgroup.com/research/india-fuel-prices-taxes/)**, published 2026-12-08 (data as of 8 December 2026).

A monthly split of the Delhi retail price of petrol and diesel from January 2018 to November 2026 into the oil companies' realisation (price charged to dealers before excise and VAT), central excise, Delhi VAT and dealer commission, built from PPAC's daily prices and the tax rates in force each day and checked against 12 published price build-ups; the cost of a litre's worth of Brent crude at each month's rupee rate and the companies' spread over it; changes in each part across four episodes (the 2020 crash, the 2022 to 2025 freeze, the 2026 shock and November 2026); an estimate of who covered the higher cost of crude in March to November 2026 in ₹ crore; central excise and state VAT on petroleum from 2014-15 to the first half of 2026-27; and the room for a pump price cut at Brent prices from USD 60 to USD 120. Values in rupees per litre or ₹ crore.

Coverage: India (Delhi prices, national volumes), 2018 to 2026.

## Files

### `data/fuel-price-split-delhi-monthly.csv`
Delhi price split, monthly, 2018 to 2026

| Column | Meaning |
|---|---|
| `month` | Month |
| `product` | petrol or diesel |
| `brent_usd_bbl` | Brent, monthly average, USD a barrel |
| `inr_per_usd` | Rupees per US dollar, monthly average |
| `crude_cost_rs_l` | Brent cost of a litre, ₹ |
| `rsp_delhi_rs_l` | Delhi retail price, monthly average, ₹ a litre |
| `oil_company_realisation_rs_l` | Price charged to dealers before excise, VAT and commission, ₹ a litre |
| `spread_over_crude_rs_l` | Realisation minus crude cost, ₹ a litre |
| `central_excise_rs_l` | Central excise, ₹ a litre |
| `delhi_vat_rs_l` | Delhi VAT and air ambience charge, ₹ a litre |
| `dealer_commission_rs_l` | Average dealer commission, ₹ a litre |
| `tax_share_pct` | Excise and VAT as % of the retail price |

### `data/fuel-price-episodes.csv`
Changes in each part of the price across four episodes

| Column | Meaning |
|---|---|
| `episode` | Episode name |
| `from` | Start month (prices on the 15th) |
| `to` | End month |
| `product` | petrol or diesel |
| `crude_change` | Change in crude cost, ₹ a litre |
| `pump_price_change` | Change in Delhi retail price, ₹ a litre |
| `excise_change` | Change in central excise |
| `vat_change` | Change in Delhi VAT |
| `dealer_change` | Change in dealer commission |
| `oil_company_spread_change` | Change in the oil companies' spread over crude |

### `data/fuel-shock-incidence-2026.csv`
Who covered the higher cost of crude, March to November 2026

| Column | Meaning |
|---|---|
| `month` | Month |
| `product` | petrol or diesel |
| `crude` | Higher cost of crude against February 2026, ₹ crore |
| `consumers_gross` | Higher pump price paid by buyers, ₹ crore |
| `consumers_net` | Buyers' share net of VAT and dealer commission, ₹ crore |
| `states` | Extra VAT, ₹ crore |
| `dealers` | Extra dealer commission, ₹ crore |
| `centre` | Excise given up, ₹ crore |
| `oil_companies` | Margin given up, ₹ crore |

### `data/petroleum-tax-centre-states.csv`
Central excise and state VAT on petroleum, 2014-15 to H1 2026-27

| Column | Meaning |
|---|---|
| `year` | Financial year |
| `central_excise_rs_crore` | Central excise, ₹ crore |
| `state_vat_rs_crore` | State sales tax and VAT, ₹ crore |
| `central_excise_annualised` | Excise, half year doubled |
| `state_vat_annualised` | State VAT, half year doubled |
| `state_to_centre_ratio` | State VAT divided by excise |
| `central_total` | Total contribution to the central exchequer, ₹ crore |
| `state_total` | Total contribution to state exchequers, ₹ crore |

### `data/fuel-price-cut-thresholds.csv`
Room for a pump price cut by Brent price

| Column | Meaning |
|---|---|
| `brent_usd_bbl` | Brent, USD a barrel |
| `crude_cost_rs_l` | Crude cost at November 2026's rupee rate, ₹ a litre |
| `petrol_room_ex_tax` | Petrol realisation minus FY26 margin and crude cost, ₹ a litre |
| `petrol_pump_cut_possible` | Possible cut at the Delhi pump including VAT, ₹ a litre |
| `petrol_room_if_excise_restored` | Room if the ₹10 excise is restored, ₹ a litre |
| `diesel_room_ex_tax` | Diesel, as for petrol |
| `diesel_pump_cut_possible` | Diesel, possible cut at the pump |
| `diesel_room_if_excise_restored` | Diesel, room if excise restored |

## Method and sources

The method, every source with its locator, and the code-generated findings are set out in the report: https://fastnusgroup.com/research/india-fuel-prices-taxes/

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose, including commercially, if you credit FastNus Group Research and link to the report.

## How to cite

FastNus Group Research (2026). *India petrol and diesel price split, oil company margins and fuel taxes, 2018 to 2026* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25006977
