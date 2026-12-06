# Fresher Analyst Job Market (Power BI)

Day 5 of my **5 Days, 5 Dashboards** series, and the only one built on data I collected myself. What do fresher Data Analyst job postings actually ask for?

![Fresher Analyst Job Market dashboard](dashboard.png)

## Business questions
- Which skills do fresher analyst postings name most often?
- How many postings name no skills at all?
- Do internships and full-time roles differ?
- Where are the jobs, and how many show a salary?

## Dataset (collected by me)
**50 fresher Data Analyst postings from 43 companies, collected on 4 December 2026**, mostly from job aggregators (LinkedIn and Naukri listings via aggregators, Indeed, Shine and company career pages).

How I recorded each posting:
- One row per posting; duplicates (same company, title and city) skipped.
- A skill is marked **Yes only if the posting names it**. I did not guess skills a role "probably" needs.
- Salary left as "Not disclosed" when not shown.

Columns: Job ID, Date Collected, Job Title, Company, City, Work Mode, Experience Required, Degree Required, Salary, Source, and Yes/No columns for SQL, Excel, Power BI, Tableau, Python, Statistics, Communication, Advanced Excel, Looker/Other BI and Cloud/Other.

## Data preparation (Power Query)
- New columns: **Role Type** (Internship or Full-time), **City Clean** ("India" only becomes "Not specified"), **Experience Band**, **Skills Count**, **Skills Listed?**, **Salary Shown?**.
- Built a second table, **Skills**, with one row per skill per posting, related to the main table on Job ID.
- Removed the link column and unused skill columns. Checked column quality across the entire dataset (no errors or blanks).

## Headline numbers
| Postings | Companies | No skills listed | Internships | Remote roles | Salary shown |
|---|---|---|---|---|---|
| 50 | 43 | 56% (28) | 19 | 11 | 10% (5) |

## Key insights
- **28 of 50 postings (56%) name no skills at all.**
- Of the **22 postings that do**: SQL 16 (72.7%), Excel 13 (59.1%), Power BI 12 (54.5%), Python 12 (54.5%), Tableau 7 (31.8%).
- Internships list skills more often: **11 of 19**, against **11 of 31** full-time roles.
- Only **5 of 50** postings show a salary.
- Bengaluru has the most postings (12). 14 roles are on-site, 11 remote, 2 hybrid, and 23 do not say.

**Takeaway:** learn SQL first, then Excel, Power BI and Python, and read the whole description, because many postings do not spell out what they need.

## Key measures
```DAX
Total Postings   = DISTINCTCOUNT(Jobs[Job ID])
No Skills Listed % = DIVIDE(CALCULATE([Total Postings], Jobs[Skills Listed?] = "No skills listed"), [Total Postings])
Skill Postings   = DISTINCTCOUNT(Skills[Job ID])
Skill Demand %   = DIVIDE([Skill Postings], CALCULATE([Total Postings], Jobs[Skills Listed?] = "Skills listed", ALL(Skills)))
Internships      = CALCULATE([Total Postings], Jobs[Role Type] = "Internship")
Remote Roles     = CALCULATE([Total Postings], Jobs[Work Mode] = "Remote")
Salary Shown %   = DIVIDE(CALCULATE([Total Postings], Jobs[Salary Shown?] = "Shown"), [Total Postings])
```

## Limitations (please read)
- **Small sample:** 50 postings. Skill percentages rest on only the 22 postings that list skills, so one posting moves a percentage by about 4.5 points. Read the counts, not only the percentages.
- **Aggregator bias:** postings come mostly from job aggregators and lean towards Bengaluru. This is a snapshot, not the whole Indian job market.
- Postings change or close quickly, so the data reflects 4 December 2026 only.
- **Next step:** add 50 more postings and compare.

## Tools
Power BI Desktop, DAX, Power Query, Excel

## Files
- `Fresher Analyst Job Market.pbix`
- `Fresher_Analyst_Jobs_Clean.xlsx` (Jobs and Skills sheets)
- `dashboard.png`

## Author
Muskan Gupta · [LinkedIn](https://www.linkedin.com/in/muskan-gupta-591671224) · [GitHub](https://github.com/MuskanGupta333)
