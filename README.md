# Entry-Level Opportunities in Computer Science: Gen Z vs. Millennials

Independent honors research (UNC Charlotte, HONR 3790 University Honors Program Senior Seminar) examining whether Gen Z computer science graduates face a more competitive job market than Millennials did at the start of their careers — and building an interactive dashboard to visualize the gap.

**Advisors:** Dr. Mindy Adnot (Honors College), Dr. Kalpathi Subramanian (CCI), Dr. Aileen Benedict (CCI)

## Overview

This project combines a literature-grounded research paper with an original data dashboard built in Tableau Public. It compares labor market conditions for CS graduates across two generational entry windows — Millennials (~2002–2016) and Gen Z (~2018–present) — using over two decades of employment, education, and job-openings data.

**Live dashboard:** https://public.tableau.com/app/profile/landon.hunsucker/viz/CapstoneProject_17712747194820/Dashboard1

## Topics Covered

- Labor market trends for computer science graduates
- AI and automation's effect on entry-level hiring
- COVID-19 labor market disruption
- Historical parallels (Autor, Katz, Goldin — technology vs. education "race")
- Millennial vs. Gen Z entry conditions

## Key Findings

- CS graduate output has roughly doubled for Gen Z (from ~64,000/yr in 2015-16 to 110,000+ by 2021-22) while total CS employment grew only ~35% over a similar span — a widening supply/demand gap the dashboard makes visually obvious.
- Job openings rates in Information and Professional/Business Services sectors spiked during 2020–2022 (up to 69% and 87%) but fell back to ~47–58% by end of 2022, while graduate numbers kept climbing.
- Entry-level job postings have fallen sharply since early 2024, and 22-25 year-olds in AI-exposed technical roles have seen measurably larger relative employment declines than their less-exposed peers.
- Historically, Millennials entered a market still creating entry-level IT roles (web dev, systems admin, help desk) even through the Great Recession. Gen Z is entering a market where AI is automating the routine tasks (basic coding, debugging) that used to build early-career experience — described in the paper as "hollowing out" the bottom rungs of the career ladder.

## Methods

Employment data (BLS OEWS, 1999–2023), job openings data (BLS JOLTS), and degree completion data (NCES Digest of Education Statistics, 1964–2022) were combined with early-career outcome data from the NY Fed's College Labor Market dataset. Everything was cleaned and loaded into Tableau Public across three sheets plus a combined interactive dashboard with filters and hover detail.

## Repository Structure

```
genz-vs-millennials-job-market-analysis/
├── README.md
├── paper/
│   └── ResearchPaper.pdf      # Full research paper with citations
├── data/                      # Raw/cleaned datasets (BLS, NCES, JOLTS, Indeed)
├── notebooks/
│   └── analysis.ipynb         # Supplementary Python analysis/visuals
├── figures/                   # Exported charts
└── requirements.txt
```

## Reading the Paper

The full paper — including methodology, historical context, and full reference list — is in [`paper/ResearchPaper.pdf`](paper/ResearchPaper.pdf).

## Tools & Data Sources

- Tableau Public (primary visualization)
- Python, Pandas, Matplotlib (supplementary analysis)
- U.S. Bureau of Labor Statistics (OEWS, JOLTS)
- National Center for Education Statistics (Digest of Education Statistics)
- Federal Reserve Bank of New York (College Labor Market dataset)

## Running the Supplementary Notebook

```bash
git clone https://github.com/<your-username>/genz-vs-millennials-job-market-analysis.git
cd genz-vs-millennials-job-market-analysis
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```

## License

MIT
