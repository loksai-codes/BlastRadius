# Change Impact Simulator (demo)

Simulates a schema or logic change in a raw-layer table and traces its blast radius, column by column, through the mart and BI layers. It then scores the damage and lists the owners to notify.

All metadata is fictional supply-chain sample data: raw initiative 6126, mart initiatives 6250/6301/6315/6330/6344 and BI initiatives 7101/7120/7135/7142/7158.

## Deploy to Vercel

The site is a single static file (`index.html`), so there is no build step.

Option A: Vercel CLI
```powershell
npm i -g vercel
cd impact-simulator
vercel          # preview
vercel --prod   # production
```

Option B: GitHub
1. Push this folder to a GitHub repo.
2. Open vercel.com/new, import the repo, choose Framework Preset "Other", and deploy.

## Using real lineage
Open "Use your own lineage" at the bottom of the page and click "Copy current model" to get the JSON shape. To fill it with your own lineage:
- tables and columns from `INFORMATION_SCHEMA.COLUMNS`
- object dependencies from `sys.sql_expression_dependencies`
- column-level mappings by parsing your ETL or stored-procedure SQL with `sqlglot`
- BI report fields from the Power BI Scanner API

Change types: drop column, rename column, change data type, change values/logic, allow NULLs, drop table, add column.
