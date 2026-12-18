# Kopeck Holdings

We build web and mobile apps and maintain the tools that keep them running. Use this directory to find a project or get started with a server.

## Projects

| Project | What it does |
| --- | --- |
| [DailyNoots](https://github.com/kopeckholdings/dailynoots) | Explains research on nootropics, including side effects and gaps in the evidence. This will be an eventual ecommerce store. |
| [FrameLog](https://github.com/kopeckholdings/framelog-android) | Android app. Tracks movies, TV episodes and upcoming releases. |
| [HelpICrashed.lol](https://github.com/kopeckholdings/maydaylog) | Organizes aviation incident reports and videos by date. |
| [PropanePulse](https://github.com/kopeckholdings/propanepulse) | Android app. Estimates how much propane is left in a tank by analyzing the sound of a tap. |
| [SimFinch](https://github.com/kopeckholdings/roam-ready-world-connect) | Helps travelers find eSIM data plans for their destinations. |
| [Veilark](https://github.com/kopeckholdings/veilark) | Encrypted cell phone service. Phone calls and messaging between approved contacts. |
| [WTFlicks](https://github.com/kopeckholdings/wtflicks) | Reviews unconventional films and cult classics. |

## Company sites and tools

| Project | What it does |
| --- | --- |
| [Kopeck Holdings](https://github.com/kopeckholdings/mainsite) | Hosts the source code for our company website. |
| [Featurette Production Console](https://github.com/kopeckholdings/featurette-production-console) | Provides a local workspace for video production using the Featurette service. |
| [Callisto Member Dashboard](https://github.com/kopeckholdings/subscriber-signal-keeper) | Tracks subscriber payment status and expiration dates for callisto. |
| [VPS Provisioner](https://github.com/kopeckholdings/vps-provisioner) | Automates Ubuntu server setup, security configuration and website management. |

## Server setup

**Use the [`vps-provisioner` script](https://github.com/kopeckholdings/vps-provisioner) for every new or rebuilt Kopeck Holdings server**, including development, staging and production.

Start with the [operator guide](https://github.com/kopeckholdings/vps-provisioner/blob/main/docs/README.md). Record the release and options you used in the project’s deployment notes so another team member can reproduce the setup.

## DevOps practices

- Keep changes small, review them in pull requests and run automated tests before deploying.
- Keep credentials and private keys out of Git. Give each service only the access it needs.
- Document how to roll back a release. Check service health and logs after each deployment.
- Automate backups and regularly test that you can restore them.

## Status pages

Here is the [Beszel monitor page](http://dash.kopeckholdings.com:8090/)
Here is the [UptimeRobot monitor page](https://stats.uptimerobot.com/yYWNjDBWT5)
