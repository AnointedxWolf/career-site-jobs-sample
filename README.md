# One day of new jobs from company career sites (Nov 5, 2026)

31,752 jobs that employers posted on Thursday, November 5, 2026, read directly from 5,033 companies' own career sites (Workday, Greenhouse, SmartRecruiters, Ashby, Lever, Recruitee, Workable, Personio). No job boards, no reposts.

**File:** `jobs-posted-2026-11-05.csv` (7 MB, one row per job, no descriptions)

| Column | What it is |
|---|---|
| title, company, location | as the employer lists them |
| country | ISO code worked out from the location (blank when unclear) |
| remote | remote / hybrid / onsite when stated (blank when not stated) |
| seniority, job_type, department | seniority from the title; job type and department from the job system |
| salary_min, salary_max, salary_currency, salary_period | when the job system has a pay field |
| posted_at | employer's posting time (UTC) |
| source_ats | which job system the company uses |
| url | the job page on the employer's site |

**What's in it:** 14,197 US jobs, then India, UK, Canada, Germany, France, Australia. Biggest employers that day: CVS Health, Accenture, Centria Autism, TJX, Lowe's.

**Know before you use it:**
- Workday companies are 70% of rows; Workday gives posting dates by the day.
- Pay is in a pay field for only ~2% of rows here. Much more is written inside job descriptions (not included in this file).
- Workplace type is blank for ~78% of rows because most employers don't say.
- Some employers post the same title in the same place many times (separate openings); ~2,500 rows share title, company and location with another row.
- Jobs only, no personal data. Each job belongs to its employer; links go to their sites.

**Daily, with descriptions and closed jobs:** this file is one day from [Career Site Jobs](https://apify.com/trap_check/career-site-jobs), which checks nearly 30,000 companies on 10 job systems (this sample covers 8; iCIMS and BambooHR are included too) every day and returns new and closed jobs as a daily feed, $3 per 1,000 jobs. Ready-made searches: [remote software jobs with pay](https://apify.com/trap_check/career-site-jobs/examples/remote-software-engineer-jobs-salary), [nurse jobs this week](https://apify.com/trap_check/career-site-jobs/examples/nurse-jobs-posted-this-week), [daily new-jobs feed](https://apify.com/trap_check/career-site-jobs/examples/daily-new-jobs-feed).

**License:** this compilation is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, credit "Career Site Jobs". Job content belongs to each employer.
