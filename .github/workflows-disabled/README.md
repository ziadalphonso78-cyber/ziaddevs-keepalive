# Disabled workflows

Both workflows that lived in `.github/workflows` are here, not there, so GitHub
no longer schedules or shows them: `keepalive.yml` (pinged the Render service
every five minutes) and `heartbeat.yml` (a daily commit that kept the schedule
alive).

They were moved out on 30 December 2026 because the site moved to Firebase
Hosting and the Render service they kept awake is no longer used. The definitions
are kept here so the decision is reversible: moving a file back into
`.github/workflows` re-registers the workflow.
