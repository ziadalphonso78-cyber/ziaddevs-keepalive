# ziaddevs-keepalive

Keeps the free Render web service behind **https://phoedit.onrender.com** awake.

Render spins a Free web service down after 15 minutes without inbound traffic, and the next
visitor waits about a minute for it to spin back up. This repository holds a scheduled GitHub
Actions workflow that requests a real page every 5 minutes so the service stays warm.

- Window: 05:00-20:59 UTC (about 07:00-23:00 in Cairo; one hour later while Egypt is on DST).
  The window matters: a Render workspace gets 750 Free instance hours a month, shared by every
  free web service in it. Running 24/7 would spend 720-744 of them on this one service and leave
  nothing for the others.
- Target: `https://phoedit.onrender.com/`
- Cost: none. GitHub Actions minutes are free for public repositories.
- `heartbeat.txt` is rewritten once a day by `heartbeat.yml` so GitHub does not disable the
  scheduled workflows after 60 days without repository activity.

**Status of this route (30 December 2026):** GitHub's scheduler never fired a single `schedule`
run here (only manual dispatches). The keep-alive that actually runs lives in a Google Apps
Script project called "phoedit keep-alive" (10-minute time-driven trigger, same Cairo window).
These workflows are kept as a fallback.

History: the repository first kept `https://ziaddevs.onrender.com` awake (until that site moved to
Firebase Hosting), then briefly `https://kernixjs-shop.onrender.com` (until the shop moved to
Vercel).
