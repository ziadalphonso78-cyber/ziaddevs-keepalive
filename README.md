# ziaddevs-keepalive

Keeps the free Render web service behind **https://kernixjs-shop.onrender.com** awake.

Render spins a Free web service down after 15 minutes without inbound traffic, and the next
visitor waits about a minute for it to spin back up. This repository runs a scheduled GitHub
Actions workflow that requests a real page every 5 minutes so the service stays warm.

- Window: 05:00-20:59 UTC (about 07:00-23:00 in Cairo; one hour later while Egypt is on DST).
  The window matters: a Render workspace gets 750 Free instance hours a month, shared by every
  free web service in it. Running 24/7 would spend 720-744 of them on this one service and leave
  nothing for the others (PhoEdit, the Dartia relay).
- Target: `https://kernixjs-shop.onrender.com/`
- Cost: none. GitHub Actions minutes are free for public repositories.
- `heartbeat.txt` is rewritten once a day by `heartbeat.yml` so GitHub does not disable the
  scheduled workflows after 60 days without repository activity.

Until 30 December 2026 this repository kept `https://ziaddevs.onrender.com` awake. That site
moved to Firebase Hosting, so the Render service it pinged is retired.
