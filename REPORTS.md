# Local OTDR reports

Keep each job's PDF, workbook and exported trace summaries under `reports/<job-id>/`.
Git ignores this directory. Store the original trace archive in private storage.

From the repository root, create a private directory for a job such as MM 160.

```sh
mkdir -p -m 700 reports/MM-160
git check-ignore -v reports/MM-160/report.pdf
```

The last command should show the `/reports/` rule. Use a new job directory for a new run to avoid overwriting existing reports.
