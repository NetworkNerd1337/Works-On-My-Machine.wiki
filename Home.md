# Works On My Machine

A learning lab for self-hosting with Docker, taking an app that
"works on my machine" and turning it into a homelab that survives
reboots, updates, a full disk, and a move to a new machine.

[![Labs](https://img.shields.io/badge/labs-8-brightgreen)](https://github.com/NetworkNerd1337/Works-On-My-Machine)
[![Cost](https://img.shields.io/badge/cost-%240-blue)](https://github.com/NetworkNerd1337/Works-On-My-Machine)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/NetworkNerd1337/Works-On-My-Machine/blob/main/LICENSE)
[![CI](https://github.com/NetworkNerd1337/Works-On-My-Machine/actions/workflows/ci.yml/badge.svg)](https://github.com/NetworkNerd1337/Works-On-My-Machine/actions/workflows/ci.yml)

## Pick a path

| If you… | Start here |
| --- | --- |
| Have never run Docker | [Lab 00: Setup](Lab-00-Setup), then go in order |
| Have run a container and been scared by the result | [Lab 01: Your First Container](Lab-01-Your-First-Container) |
| Want to see the stack at once | [The Reference Environment](The-Reference-Environment) |
| Are stuck on something | [Troubleshooting](Troubleshooting) |
| Want the terms defined | [Glossary](Glossary) |

## The labs

| Lab | Title | What you will do |
| --- | --- | --- |
| 00 | [Setup](Lab-00-Setup) | Install Docker, run the 10-point check, start the stack |
| 01 | [Your First Container](Lab-01-Your-First-Container) | Run, exec, logs, stop/remove, and why the image fails without its environment |
| 02 | [Compose](Lab-02-Compose) | The multi-service stack: networks, healthchecks, the up/down lifecycle |
| 03 | [Volumes & Data](Lab-03-Volumes-and-Data) | Named volumes vs bind mounts, and what `down -v` really costs |
| 04 | [Networking & Reverse Proxy](Lab-04-Networking-and-Reverse-Proxy) | Caddy, one hostname per service, local HTTPS, the proxy as the only door |
| 05 | [Updates & Maintenance](Lab-05-Updates-and-Maintenance) | Config changes, image updates, restart policies, log rotation, safe cleanup |
| 06 | [Backups & Disaster Recovery](Lab-06-Backups-and-Disaster-Recovery) | The backup script, the restore, and what a backup does not cover |
| Capstone | [The Server Moved](Capstone) | Migrate the whole stack to a "new machine" from one backup file |

## The reference environment

One Docker Compose stack, `homelab`, that grows lab by lab: Caddy
as the reverse proxy with local HTTPS, a tiny Flask notes app on
Postgres, and Uptime Kuma watching it all. Backups are a script
you can read in ten lines, not another service.

## Current state

| Item | State |
| --- | --- |
| Labs | 8 (00 to 06 + capstone) |
| Reference environment | One Compose stack: Caddy + notes app + Postgres + Uptime Kuma |
| Cost | $0, everything runs on your laptop |
| License | Apache 2.0 |

## Where this wiki comes from

These pages live in the repository under `docs/wiki/` and are published here automatically on every push to `main`. To change a page, edit the file in the repo and open a pull request, never edit pages directly in the wiki editor, because the next publish overwrites them.

See [Maintaining This Wiki](Maintaining-This-Wiki).

## Why this is free and not for sale

The whole series is $0 and runs on a laptop. Docker, Caddy, Postgres, and Uptime Kuma are free, and there is nothing to buy. The labs are here to teach, not to sell.

## Answers

**Spoiler warning.** `labs/capstone/fix-it.sh` restores the homelab from the newest backup in `backups/`. Running it is the capstone's last step, so it is part of the exercise, but reading it before you plan your own restore gives that step away.

Labs 01 to 06 have no answer scripts. Each lab's README walks through its own steps, so reading ahead in a lab can give those away too.

Try each lab on your own first. Using these when you are truly stuck is fine.

## The series

This is one of six labs in the Infrastructure Fundamentals Series. Same formula every time: one thing, built up lab by lab, on your laptop, for $0. Pick any of them, start at Lab 00, and go in order inside that repo. You don't need to have done the others first.

- [Permission Denied](https://github.com/NetworkNerd1337/Permission-Denied): Linux fundamentals on a real Ubuntu VM
- [It's Always DNS](https://github.com/NetworkNerd1337/Its-Always-DNS): DNS and networking with BIND and Unbound
- [Blind Spot](https://github.com/NetworkNerd1337/Blind-Spot): observability with Prometheus, Grafana, Loki and Tempo
- [SELECT \* FROM Chaos](https://github.com/NetworkNerd1337/Select-Star-From-Chaos): databases and SQL, with PostgreSQL in Docker
- [Merge Conflict](https://github.com/NetworkNerd1337/Merge-Conflict): Git and GitHub, untangling a real repo
- **Works On My Machine** (this repo): self hosting with Docker Compose

More series live on the [Learning Labs](https://ryanthomashuff.com/learning-labs/) page.

Next: [The Reference Environment](The-Reference-Environment)
