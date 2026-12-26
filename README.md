# RCSO Preplan Manager

A standalone GitHub Pages prototype for the Rockland County Sheriff's Office Corrections weekly preplan workflow.

## Run locally

Because the app loads `officers.json`, run a small local web server from this folder:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to GitHub Pages

1. Create a separate repository named `RCSO-Preplan-Manager`.
2. Upload `index.html`, `officers.json`, and this README to the repository root.
3. In Settings → Pages, select **Deploy from a branch**, choose `main` and `/ (root)`.
4. Save. GitHub Pages will publish the app.

## Prototype behavior

- Officer roster seeded from the uploaded workbook's `Eligible Officers` sheet.
- Staffing minimums and Saturday–Friday week are seeded from the workbook's `Rules` sheet.
- Manual Switch Report with individual X removal.
- A switch dated inside the selected preplan week moves the officer to the absolute bottom of Ordered Overtime.
- Numbered exception categories 1–8 are available on each officer record.
- Volunteer requests support partial hours and start/end times.
- Daily staffing inputs calculate overtime needed.
- CSV import for overtime request rows, plus JSON backup and restore.
- State is stored in the browser's localStorage; export a JSON backup before clearing browser data.

## Important prototype notes

This is a first working prototype, not a production deployment. It does not yet connect to a central database or authenticate supervisors. Browser data is local to the device/browser. The source workbook's officer roster and rules are included as a starting dataset. Confirm the live overtime report's exact CSV headers before relying on report imports.

The numbered exception categories and switch-bottom rule are included from the project requirements confirmed in the conversation. The workbook's `Rules` sheet itself contains staffing minimums, 8-hour rest, credit-first ordering, seniority tie-breaker, and Saturday–Friday week.
