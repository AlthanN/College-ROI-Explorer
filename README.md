# College ROI Explorer

An interactive dashboard for exploring how college costs relate to student earnings, borrowing, and graduation outcomes.

College ROI Explorer helps prospective students, families, and advisors compare colleges and investigate outcomes across bachelor's majors using data from the U.S. Department of Education’s College Scorecard.

**[Explore the live dashboard](https://college-roi-explorer.vercel.app/)**

## Purpose

Choosing a college involves balancing affordability, academic interests, and potential career outcomes. These factors can be difficult to compare when information is spread across separate tables and reports.

This project brings college-level and major-level data into a connected visual interface. Users can explore patterns, narrow their options, and identify questions to investigate before making an enrollment decision.

The dashboard presents historical financial and educational outcomes. It does not predict an individual student's earnings or calculate a complete lifetime return on investment.

## Use Cases

### Build a college shortlist

Students can filter colleges by state, institution type, and average annual net price to find options that fit their location and budget preferences.

**Example:** Find public colleges in a particular state and compare their reported costs and graduation rates.

### Explore cost and outcome relationships

Users can compare net price against acceptance rate, graduation rate, or earnings to investigate how these measures relate.

**Example:** Look for colleges with relatively low reported costs and strong earnings, then examine their graduation outcomes and available majors.

### Compare majors within a college

Selecting a college displays its bachelor's majors with reported earnings and debt information.

**Example:** Explore how earnings four years after graduation differ across majors at the same institution, alongside the federal borrowing reported for graduates.

### Support conversations about affordability

Families and college advisors can use the dashboard as a starting point for discussing college expenses, financial aid, borrowing, and educational goals.

**Example:** Compare several colleges before reviewing their individual net price calculators and financial aid offers.

### Practice data exploration

Students and researchers can use the visualizations to generate questions about college affordability and outcomes.

**Example:** Investigate whether higher-priced colleges consistently report higher earnings, or how patterns differ between public and private institutions.

These comparisons reveal associations in the published data; they do not establish that attending a particular college or choosing a particular major causes an outcome.

## Features

- Filter colleges by state, college type, annual net price, and name.
- Explore a scatterplot comparing net price with acceptance rate, graduation rate, or earnings.
- Drag a selection on the scatterplot to zoom into an area of interest.
- Browse colleges sorted by net price.
- Select a college to view its costs, admissions information, graduation rate, earnings, and debt.
- Explore major-level earnings and debt for the selected college.
- Switch between light and dark modes.

## Data Source and Coverage

The project uses the U.S. Department of Education’s [College Scorecard](https://collegescorecard.ed.gov/data/), combining:

- **Institution-level data:** College characteristics, costs, admissions, graduation rates, earnings, and debt.
- **Field-of-study data:** Outcomes organized by institution, field of study, and credential level.

College Scorecard combines institution-reported information from IPEDS, federal student aid records, and earnings information derived from administrative tax records.

The current dashboard identifies its source as the **October 2026 release** and includes **1,651 colleges that primarily award bachelor's degrees and report cost, graduation, and earnings information**. This is a selected subset of College Scorecard, not its entire dataset.

For definitions and methodology, see the [official data documentation](https://collegescorecard.ed.gov/data/data-documentation/).

## Understanding the Numbers

### Net price

Net price is the average annual cost of attendance after grants and scholarships for the population covered by the measure. Attendance costs include more than tuition, such as housing, books, and other expenses.

It is a historical group average, not a personalized price quote. Public-college net price measures generally cover students paying in-state tuition.

### Earnings

The dashboard shows two different earnings timelines:

- **College-level earnings:** Measured 10 years after students started college.
- **Major-level earnings:** Measured four years after students graduated.

These measures describe different groups and should not be treated as equivalent. In particular, an entry-based earnings measure does not necessarily describe only graduates.

### Debt by major

Debt by major groups graduates according to their field of study and summarizes their federal student borrowing.

It does not mean the major creates a separate loan. Borrowing can differ because of financial aid, family resources, program expenses, time enrolled, and other circumstances.

### Four-year cost estimate

Multiplying annual net price by four provides a simple illustration. It assumes the same annual price and four years of attendance; actual costs depend on changing aid, expenses, and time to graduation.

## Important Limitations

- **Different student groups:** Cost, debt, earnings, and graduation measures may cover different populations and historical periods.
- **Federal aid coverage:** Many outcomes describe federally aided students rather than the entire student body. Debt measures describe federal borrowers and do not capture all private borrowing.
- **Earnings exclusions:** Earnings measures generally cover working, non-enrolled former students. They do not describe everyone's employment outcome.
- **Completion matters:** Major-level graduate earnings exclude students who did not complete that credential.
- **Medians hide variation:** A reported median does not show the full range of individual experiences.
- **Missing information:** Privacy-suppressed or unavailable values are shown as no data. Missing values should not be interpreted as zero.
- **Campus aggregation:** Some outcomes combine multiple campuses within an institution's federal reporting group.
- **Admissions labels:** Labels based on overall acceptance rates do not estimate an individual applicant's admission chances.
- **Historical results:** Published outcomes cannot guarantee future costs, earnings, or employment.
- **ROI requires more assumptions:** A complete financial return calculation would also consider alternative earnings, forgone income while enrolled, completion risk, financing, and the timing of costs and benefits.

Use the dashboard alongside college program information, individual financial aid offers, and personal academic and career goals.

## Tech Stack

- [Svelte](https://svelte.dev/) — frontend framework
- [SvelteKit](https://svelte.dev/docs/kit) — application framework
- [Tailwind CSS](https://tailwindcss.com/) — styling
- [shadcn-svelte](https://www.shadcn-svelte.com/) — UI components built on Bits UI
- [D3](https://d3js.org/) — scales, formatting, and nearest-point lookup for charts rendered as SVG in Svelte

## Getting Started

Install dependencies and start the development server:

```bash
npm i
npm run dev
```

## Rebuilding the Data

The app reads two JSON files in `src/lib/server/data`:

- `colleges.json`
- `programs.json`

These files are generated from College Scorecard's “Most Recent Cohorts” institution-level and field-of-study CSVs.

The raw CSVs are approximately 300 MB and are kept out of Git. To rebuild the processed files, place the source CSVs in a folder and run:

```bash
npm run data -- path/to/csv/folder
```

The source folder defaults to `../data`.
