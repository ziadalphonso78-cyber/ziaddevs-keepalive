# ziaddevs-keepalive

Keeps the free Render web service behind **https://ziaddevs.onrender.com** awake.

Render spins a Free web service down after 15 minutes without inbound traffic, and the next
visitor waits about a minute for it to spin back up. This repository runs a scheduled GitHub
Actions workflow that requests a real page every 5 minutes so the service stays warm.

- Window: 05:00-20:59 UTC (about 07:00-23:00 in Cairo; one hour later while Egypt is on DST).
- Target: `https://ziaddevs.onrender.com/ar` (a real page; `/robots.txt` does not wake a sleeping service).
- Cost: none. GitHub Actions minutes are free for public repositories, and the ping keeps the
  service inside the workspace's 750 monthly free instance hours.
- `heartbeat.txt` is rewritten once a day so GitHub does not disable the scheduled workflows
  after 60 days without repository activity.

The site itself lives in a separate private repository.
