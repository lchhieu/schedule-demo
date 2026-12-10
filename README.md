# schedule-demo

Minimal GitHub Actions schedule test: `.github/workflows/schedule.yml` runs every 10 minutes (UTC) and logs the time, the trigger, and, for scheduled runs, how many minutes after its cron slot GitHub started it.

Scheduled runs: Actions tab → schedule-demo → filter `event:schedule`.

Delete the repo (or the workflow) when done: it runs about 144 times a day.
