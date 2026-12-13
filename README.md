# DataDashPro Backend API

Flask REST API behind the DataDashPro job-market dashboard. It loads a cleaned dataset of **843 internship listings** (593 companies, 21 roles) with pandas and serves ready-to-chart insights: top roles, salaries by role, hiring cities and companies, filters and role-vs-role comparisons.

## Run locally

```bash
pip install -r requirements.txt
python app.py            # http://localhost:8000
```

Set `PORT` to use a different port. In production it runs under gunicorn: `gunicorn wsgi:application`.

## Example

```text
$ curl http://localhost:8000/api/key-insights
{
  "avg_internship_salary": 11024.857651245551,
  "top_hiring_company": "Apex Style",
  "top_hiring_domain": "Data Scientist",
  "top_location": "Work from home",
  "top_paying_domain": "UI/UX Designer",
  "total_companies": 593,
  "total_domains": 21,
  "total_listings": 843
}
```

```text
$ curl http://localhost:8000/api/top-domains
[
  {"count": 238, "domain": "Data Scientist"},
  {"count": 104, "domain": "Machine Learning Engineer"},
  {"count": 102, "domain": "Web Development"},
  ...
]
```

Stipend values are in ₹, as listed in the source postings.

## Endpoints

All are `GET` and return JSON.

| Endpoint | Returns |
|---|---|
| `/api/key-insights` | headline numbers: top paying / hiring role, top company and city, average stipend, totals |
| `/api/top-domains` | 10 roles with the most listings |
| `/api/salary-insights` | 10 roles with the highest average stipend |
| `/api/salary-ranges` | average min / max / avg stipend for every role |
| `/api/jobs-by-city` | 10 locations with the most listings |
| `/api/company-hiring` | 10 companies with the most listings |
| `/api/domains` | every role in the dataset |
| `/api/locations` | every location in the dataset |
| `/api/filter-data?domain=&location=&min_salary=` | listings matching the filters (`All` or omitted = no filter) |
| `/api/compare-domains?domain1=&domain2=` | count, stipends, top 5 companies and locations for two roles side by side |

Errors return `{"error": "..."}` with status 500, 400 when `compare-domains` is missing a role, or 404 when a role is not in the dataset.

## CORS

Only the dashboard's frontend origins and `http://localhost:3000` may call `/api/*`. Add your frontend's URL to the `origins` list in `app.py` if you host it elsewhere.

## Deploy

`render.yaml` describes a Render web service (`pip install -r requirements.txt`, then `gunicorn wsgi:application`). A `Procfile` is included for Heroku-style hosts.

## Project layout

```
app.py              Flask app and all endpoints
wsgi.py             gunicorn entry point
data_processor.py   cleaning helpers (fill missing stipends, normalise locations)
data/CleanedData.csv  the dataset: Company, Location, Job Title, min/max/avg salary
render.yaml, Procfile deployment config
```

## Tech

Python, Flask, flask-cors, pandas, gunicorn
