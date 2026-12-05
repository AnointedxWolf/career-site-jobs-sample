# One day of new jobs from company career sites (Nov 5, 2026)

26,325 jobs that employers posted on Thursday, November 5, 2026, read directly from 4,120 companies' own career sites (Workday, Greenhouse, Ashby, Lever, Recruitee, Workable, Personio). No job boards, no reposts.

**File:** `jobs-posted-2026-11-05.csv` (6 MB, one row per job, no descriptions)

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

**What's in it:** 11,924 US jobs, then India, Canada, UK, Germany, Australia, Mexico. Biggest employers that day: CVS Health, Accenture, Centria Autism, TJX, J&J.

**Know before you use it:**
- Workday companies are 78% of rows; Workday gives posting dates by the day.
- Pay is in a pay field for only ~3% of rows here. Much more is written inside job descriptions (not included in this file).
- Workplace type is blank for ~89% of rows because most employers don't say.
- Some employers post the same title in the same place many times (separate openings); ~1,900 rows repeat the title, company and location of another row.
- Jobs only, no personal data. Each job belongs to its employer; links go to their sites.

**Daily, with descriptions and closed jobs:** this file is one day from [Career Site Jobs](https://apify.com/trap_check/career-site-jobs), which checks 40,000+ companies on 11 job systems every day (this sample covers 7 of them) and returns new and closed jobs as a daily feed, $3 per 1,000 jobs. Ready-made searches: [remote software jobs with pay](https://apify.com/trap_check/career-site-jobs/examples/remote-software-engineer-jobs-salary), [nurse jobs this week](https://apify.com/trap_check/career-site-jobs/examples/nurse-jobs-posted-this-week), [daily new-jobs feed](https://apify.com/trap_check/career-site-jobs/examples/daily-new-jobs-feed).

**Updated Dec 5, 2026:** removed the SmartRecruiters rows (3,959) and the rows from career sites whose robots.txt asks crawlers to stay away (1,468, from 51 Workday sites). We respect robots.txt: we only read career sites whose robots.txt allows it, and re-check each site every week. If a company asks crawlers to stay away, its jobs aren't in the index.

**License:** this compilation is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, credit "Career Site Jobs". Job content belongs to each employer.
