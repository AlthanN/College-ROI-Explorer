# College ROI Explorer

College ROI Explorer helps students compare college costs, earnings, and student debt using data from the U.S. Department of Education’s College Scorecard.

**[Try the dashboard](https://college-roi-explorer.vercel.app/)** · **[View our presentation](https://docs.google.com/presentation/d/11yW91K7drI3tcnwiv83Zyd7gi17NmSJ4299OanlBSGw/edit?usp=sharing)**

## What Is It For?

Picking a college can be overwhelming. This project puts cost and outcome information in one place so students can explore their options.

This application can be used to:

- Find colleges by state, school type, and budget.
- Compare costs with acceptance rates, graduation rates, and earnings.
- Explore earnings and debt across majors at a college.
- Start conversations with family or advisors about college choices.

## Features

- Interactive charts with zoom controls.
- Filters for location, school type, cost, and college name.
- A college list sorted by net price.
- College details and major-level earnings and debt.
- Light and dark modes.

## About the Data

The dashboard uses the **October 2026 College Scorecard release** and includes **1,651 colleges that mainly award bachelor's degrees** and report the required outcomes.

- **Net price:** Average yearly attendance cost after grants and scholarships. Your actual cost may differ.
- **College earnings:** Median earnings five years after graduation, for the college's undergraduates.
- **Major earnings:** Median earnings five years after graduation, for that major's graduates.
- **Debt:** Median federal student borrowing for the graduates covered by the measure.

Debt by major shows how much graduates in that major borrowed for college. It does not mean the major has a separate loan.

[Read the official data documentation](https://collegescorecard.ed.gov/data/data-documentation/).

## Things to Keep in Mind

- The numbers can describe different student groups and years.
- Many outcomes only cover students who received federal aid.
- Earnings generally cover people who are working and no longer enrolled.
- Major-level graduate earnings leave out students who did not finish.
- Missing data does not mean zero.
- Acceptance rates do not predict your personal admission chances.
- The four-year cost estimate assumes the yearly net price stays the same.

These are past results, not promises about your future. The dashboard helps you compare options, but it does not calculate your personal return on investment.

## Tech Stack

Svelte, SvelteKit, Tailwind CSS, shadcn-svelte, and D3.

## Run Locally

Requires Node.js 22.17 or newer. The app runs at http://localhost:5173.

```bash
npm i
npm run dev
```

## Rebuild the Data

The app uses `colleges.json` and `programs.json` in `src/lib/server/data`. These are built from College Scorecard CSV files. The raw CSVs are kept out of Git because of their size.

To rebuild them:

```bash
npm run data -- path/to/csv/folder
```

The default source folder is `../data`.
