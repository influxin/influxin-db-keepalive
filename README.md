# influxin-db-keepalive

Keeps the Influxin Supabase project (`influxin-dev`, free plan) from being paused for inactivity.
Supabase pauses a Free project after a week with too few user database queries, and a paused
project takes the admin panel and the app down until someone restores it by hand.

The workflow in `.github/workflows/keepalive.yml` reads one row through the Data API every 4 hours.
That is a real `SELECT` on the database, which is the activity Supabase counts. A failed run is the
alert: GitHub emails the account that owns this repository.

Public repository with nothing but the workflow: no source code, no secrets. The key in the workflow
is the project's publishable key, the same one the app and the admin panel ship with.
