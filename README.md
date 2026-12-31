# Acquill New Zealand Tax

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-etchedy-acquill-new-zealand-tax-19c7cae5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-etchedy-acquill-new-zealand-tax-19c7cae5)

Search Inland Revenue's rulings, statements and guidance for New Zealand from Claude, ChatGPT or any other AI app that takes MCP connectors. It is free, needs no sign-in or API key, and has no monthly limit.

Address: `https://tax-nz.acquill.com/mcp` (Streamable HTTP)

## What it covers

- Interpretation statements, questions we've been asked, public rulings, operational and practice statements, in full.
- Technical decision summaries and recent case summaries.
- Inland Revenue's articles on new tax legislation.
- Guidance from ird.govt.nz for individuals, businesses and employers.
- Rates and thresholds by tax year, each with its source.
- Calculators: income tax and the ACC levy, company and trustee tax, salary or dividend, depreciation and Investment Boost, FBT, overdrawn shareholder accounts, provisional tax, due dates, late penalties and interest, GST, a pay with KiwiSaver, the bright-line test and student loans.

Every result has the official page's address and the date it was read.

## Not covered

- The text of the Acts (see legislation.govt.nz).
- Court and Taxation Review Authority decisions in full.
- Private and product rulings.
- Customs and excise duties.

## Add it

- **Claude.** Settings, Connectors, Add custom connector, then paste the address.
- **ChatGPT.** Turn on developer mode in Settings, then create a connector with the address and no authentication.
- **Claude Code.** `claude mcp add --transport http acquill-new-zealand-tax https://tax-nz.acquill.com/mcp`
- **Cursor, VS Code and other MCP apps.** Add a remote server with this JSON:

```json
{ "mcpServers": { "acquill-new-zealand-tax": { "url": "https://tax-nz.acquill.com/mcp" } } }
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_tax` | Search Inland Revenue's tax material for New Zealand. Ask a whole question or give key words; a number ("IS 25/01", "QB 24/02") or a section ("section CB 3") works too. |
| `get_document` | Read a result of search_tax by its ID. Long documents come in windows: continue with next_start_char. To start at a search hit, give its passage_index as passage (the passage before it is included). |
| `tax_rates` | Dated New Zealand tax rates from Inland Revenue pages: personal, company, trust, gst, fringe_benefits, kiwisaver, provisional_tax, interest, depreciation, property, vehicle_and_home, acc_levy, esct, student_loan, penalties. year is a tax year such as 2026-27 (1 April 2026 to 31 March 2027); leave empty for the current one. |
| `individual_income_tax` | Works out a person's New Zealand income tax for 2024-25 (blended rates for the July 2024 change), 2025-26 or 2026-27, the ACC earners' levy with its maximum, the independent earner tax credit, and what is left after imputation credits, PAYE and withholding tax. Also names the tax code for one more job. Give salary and self-employed or shareholder salary under earnings, everything else under other_income. tax_already_deducted is the income tax part only, without the earners' levy. Leaves out Working for Families, donation credits, foreign tax credits, student loans, PIE income taxed at its own rate, tax on schedular income, and non-residents. |
| `company_tax` | Works out New Zealand company tax at 28% (17.5% for a Māori authority), the balance after credits and provisional tax, and, for a dividend, the most imputation credits allowed (28:72), the gross dividend and the 33% resident withholding tax. dividend is the amount paid to shareholders before withholding tax and without the credits. Leave imputation_credits empty to attach the most allowed; more than the maximum is refused. Tick non_cash_dividend for a dividend not paid in money. Leaves out dividends exempt within a wholly owned group, shareholders with exempt status, non-resident withholding tax, the balance in the imputation credit account, loss continuity tests, look-through companies and Māori authority distributions. |
| `trustee_tax` | Works out tax on New Zealand trustee income: 39% from the 2024-25 income year on all of it, or 33% when it is $10,000 or less, and 33% flat in 2023-24. Special rates for estates, disabled beneficiary trusts, energy consumer trusts and legacy superannuation funds. Give trustee_income after deductible expenses and before losses brought forward, because the $10,000 test uses that figure. Income caught by the minor or corporate beneficiary rule goes in its own box: it is taxed at 39% and does not count toward the $10,000. Leaves out beneficiary income taxed to the beneficiary, distributions from foreign and non-complying trusts, and foreign tax credits. |
| `shareholder_salary_vs_dividend` | Compares paying a company's profit to one New Zealand shareholder as salary, as a fully imputed dividend, or as a mix you choose. Shows company tax, the shareholder's extra income tax, ACC earners' levy, imputation credits left unused, and cash in hand for each. profit is before any salary and before company tax. The dividend option pays out everything left after company tax. Leaves out ACC work levies, KiwiSaver, FBT, Working for Families, student loans, provisional tax timing, whether a salary is reasonable for the work done, and income attribution and avoidance rules, which can decide the answer. |
| `depreciation` | Works out New Zealand tax depreciation on one asset, year by year, by diminishing value or straight line: part months count as whole months in the first year, the private share is taken off last, assets of $1,000 or less are deducted at once ($5,000 for assets from 17 March 2020 to 16 March 2021), and Investment Boost takes 20% of a new asset available for use from 22 May 2025, with depreciation on the other 80%. Give the rate from Inland Revenue's rate finder. For a building the rate is set here: 0% from the 2024-25 income year. Give cost without GST if GST is claimed. Leaves out the rate for an asset, pools, the year of sale and recovered depreciation, vehicles on kilometre rates, changes in income year, and private use changes that claw back the boost. |
| `fbt_vehicle` | Works out New Zealand fringe benefit tax on one motor vehicle available for private use, for a quarter or an income year, on cost price (20% a year with GST, 23% without) or tax value (36% or 41.4%, with the higher rates from 1 April 2026 when Investment Boost was claimed). Uses 63.93%, or 49.25% in quarters 1 to 3, and adds the GST adjustment. A quarter counts at most 90 days. Give the days it was exempt, such as business trips over 24 hours or work-related vehicle days, not the days it was used. For an annual return, add four quarters. Leaves out deciding which days are exempt, pooled vehicles, leased vehicles' value, vehicles over 3,500 kg, the quarter 4 square-up (see fbt_alternate_rate) and the simpler method proposed from April 2027. |
| `fbt_alternate_rate` | Works out the year's New Zealand fringe benefit tax on benefits attributed to one employee with the full alternate rate calculation (tax on cash pay, then on pay plus benefits, on Inland Revenue's tables), what is left for quarter 4, and how it compares with 63.93% and with the 49.25% pool test. Give the employee's cash pay for the tax year before tax, including bonuses, and for a major shareholder-employee also interest and dividends from the company. Benefits are the year's taxable value, not the tax. Leaves out benefits that are not attributed (63.93% or 49.25% in pools), the short form option, the GST adjustment, and the thresholds that decide whether a benefit must be attributed. |
| `shareholder_current_account` | Works out the benefit when a New Zealand company lends to a shareholder through an overdrawn current account: prescribed interest on the daily balance, quarter by quarter, less interest charged. A shareholder who is also an employee gives fringe benefit tax; any other shareholder gives a deemed dividend. Movements are positive for drawings and negative for money put in. income_credited_back is salary or a fully imputed dividend credited after year end: it is applied from the later of start and the first overdrawn day, so make start the first day of the income year. Leaves out loan forgiveness, foreign currency loans, corporate shareholders, the shareholder's deduction for interest, the financial arrangements rules, and loans still owed by a company removed from the register. |
| `provisional_tax` | Works out New Zealand provisional tax: whether it applies (residual income tax over $5,000), the standard option (last year plus 5%, or plus 10% on the year before for instalments due before last year's return is filed), or the estimation option, with due dates for any month-end balance date and for six-monthly GST filers, moved for weekends and public holidays. balance_date is the end of the year the tax is for. Says when interest applies, including the $60,000 safe harbour. For instalments already past, give the day last year's return was filed. Leaves out the ratio option, AIM amounts (these come from approved software), the first year of business, a change of balance date, tax pooling, and the interest itself (see late_penalty_interest). |
| `due_dates` | Gives New Zealand filing and payment dates: income tax returns IR3, IR4, IR6 and IR7 for any month-end balance date, with or without a tax agent's extension of time, and the end-of-year tax date; GST; PAYE and employment information for employers paying monthly or twice monthly; FBT; and withholding tax on dividends and interest. Payments that fall on a weekend or national public holiday move to the next working day. period_end is the balance date, the last day of the GST or FBT period, the pay day, or the day interest or a dividend was paid. Leaves out provisional tax instalments (see provisional_tax), individual extensions agreed with Inland Revenue, disaster relief dates, special GST period ends, and FBT income year returns. |
| `late_penalty_interest` | Works out what New Zealand tax paid late costs, for one amount paid in full on one day: the 1% penalty the day after the due date, the 4% penalty on the seventh day (on tax plus the first penalty), and use of money interest day by day at the rate in force. Can add the late filing penalty: $50, $250 or $500 by net income for income tax, $50 or $250 for GST by accounting basis, $250 for employment information. due_date is the date after any move for a weekend. Leaves out part payments, provisional tax interest rules, the extra 1% a month that still applies to PAYE, FBT and other taxes, the 10% PAYE non-payment penalty, shortfall penalties, grace periods, instalment plans, tax pooling and requests to cancel penalties. |
| `gst_check` | Works out New Zealand GST at 15% from a price with or without it (3/23 of a price that includes GST), and checks a business against the turnover limits: registration at $60,000 in the last 12 months or the next 12, the payments basis at $2 million or less, six-monthly returns under $500,000, and monthly returns over $24 million. Give turnover without GST from taxable activities only. Use either part alone. Leaves out zero-rated and exempt supplies, land, second-hand goods, imported services, remote services from overseas, marketplace operators, adjustments for private use, and the exceptions for turnover that passes $60,000 only because of selling the business or its plant. |
| `kiwisaver_and_payroll` | Works out one regular New Zealand pay from 31 July 2024 to 31 March 2027, step by step as Inland Revenue's payroll specification does: PAYE with the ACC earners' levy for codes M, ME, SB, S, SH, ST and SA, student loan deductions, KiwiSaver from the employee and employer (3%, or 3.5% for pay days from 1 April 2026), and employer superannuation contribution tax. The rates follow the pay day. Give last year's salary plus gross employer contributions in esct_threshold_amount if the employee was there all last year. Leaves out lump sums, holiday pay in advance, redundancy, back pay, tailored tax codes, no-notification and casual farm codes, schedular payments, child support, payroll giving, and who must be offered KiwiSaver. |
| `bright_line` | Checks by date whether a sale of New Zealand residential land falls inside the bright-line period: 2 years for land sold on or after 1 July 2024; for earlier sales, 10 years (5 for a qualifying new build) if acquired from 27 March 2021, or 5 years if acquired from 29 March 2018. Also tests the main home exclusion for sales from 1 July 2024. start is normally the day the title was registered (settlement), sale the day the sale agreement was signed, and acquired the day the purchase agreement was signed. Leaves out the amount of the gain, rollover relief for relatives and trusts, inherited property, farmland and business premises, off-the-plan and subdivision start dates, and the other land sale rules, which can tax a sale outside the period. |
| `student_loan` | Works out a year's New Zealand student loan repayments for a borrower living in New Zealand, 2024-25 to 2026-27: 12% of main job pay over $24,128, 12% of all second job pay, and the end-of-year repayment on income without PAYE, such as self-employed profit, rent or shareholder salary, using any threshold the wages did not use. Also shows interim repayments for the next year when $1,000 or more is owed. Wages are treated as earned evenly through the year. Leaves out borrowers overseas, special deduction rates and exemptions, voluntary extra repayments, loan interest and penalties, and the income adjustments some borrowers must make (IR215). |
| `check_coverage` | What is loaded, how current it is, and what is not covered. |

All tools are read-only.

## Try

> A client sold a rental in November 2026 that they bought in May 2025. Does the bright-line test apply, and can anything else tax the gain?

## About

This repository holds the connector's public listing files. The server runs at https://tax-nz.acquill.com. It is published by [Acquill](https://acquill.com/new-zealand-tax-connector), which makes an AI agent for accounting firms. Acquill also publishes free tax connectors for [Canada](https://acquill.com/canadian-tax-connector), [Australia](https://acquill.com/australian-tax-connector), [the United Kingdom](https://acquill.com/uk-tax-connector) and [the United States](https://acquill.com/us-tax-connector).

It is a research tool, not tax advice. Inland Revenue does not endorse it. Questions are answered and not stored. See the [privacy page](https://tax-nz.acquill.com/privacy).

Support: hello@acquill.com
