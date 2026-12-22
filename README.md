# Homelab

[![Validate Compose files](https://github.com/SaiAnumula/homelab/actions/workflows/validate.yml/badge.svg)](https://github.com/SaiAnumula/homelab/actions/workflows/validate.yml)

This repository documents the machines and services I run at home and why they are set up the way they are. It contains sanitized Docker Compose files, [physical and logical network topology diagrams](docs/network-topology.md), and notes on hardware, storage, monitoring, and remote access.

It does not contain credentials, private IP addresses, media, personal data, or application databases.

## Environment

| System | Hardware | Role |
|---|---|---|
| Ubuntu home server | NVIDIA GTX 1050 Ti, SSD plus a 2 TB HDD | Always-on Docker host for Jellyfin, Immich, Homepage, Wallos, and monitoring |
| Main desktop | Intel Core i5-13600KF, 24 GB DDR4, AMD Radeon RX 9070 (16 GB VRAM), CachyOS | Daily workstation, local AI inference |
| Laptop node | Reused laptop running Ubuntu | Secondary Docker host (monitoring agents) |
| Raspberry Pi 5 | 4 GB model | NAS proof of concept |
| Admin devices | Laptops and phones on the tailnet | Remote administration |

## Hardware status

As of November 2026, one of the desktop's memory modules has failed. The desktop dropped from 32 GB to 24 GB of DDR4 and runs on the remaining modules. The RX 9070 still has its full 16 GB of VRAM.

The always-on services are unaffected because Jellyfin, Immich, and the dashboard run on the home server. On the desktop, jobs that fit in 32 GB now push the system into swap. I size desktop workloads for 24 GB of RAM and 16 GB of VRAM until the module is replaced.

## Services

| Service | Purpose | Host | Availability |
|---|---|---|---|
| Jellyfin | Media streaming for the household | Home server | Always on |
| Immich | Photo backup, search, and face recognition | Home server | Always on |
| Homepage | Tailscale-only landing dashboard for homelab services (not templated here) | Home server | Always on |
| Wallos | Self-hosted subscription tracker behind Tailscale Serve (not templated here) | Home server | Always on |
| [Mission Control](https://github.com/SaiAnumula/homelab-mission-control) | Monitoring dashboard for every node | Home server | Always on |
| Prometheus, Grafana, Loki, Alloy, and Alertmanager | Metrics, dashboards, log aggregation, and alerting to Discord for every host and its containers | Home server | Always on |
| restic | Encrypted, deduplicated backups of photos, configs, and the desktop | Home server and desktop | Scheduled |
| Cockpit | Host administration web UI over Tailscale | All Linux hosts | Always on |

I retired Plex in December 2026, and Jellyfin now serves the media library on its own. See [Moving from Plex to Jellyfin](#moving-from-plex-to-jellyfin) for why.

I also retired the Playit tunnel I used to let friends join game servers, along with the game servers themselves. Nothing in the homelab is reachable from the public internet now.

## Networking and access

Every homelab service and admin interface is reachable only over Tailscale. The home router forwards no ports.

The Compose files in this repository are sanitized templates of the live deployment, and the two do not match everywhere. In the templates, Immich and Jellyfin publish their web ports on the server's Tailscale address. On the live server, Immich publishes to loopback and Tailscale Serve forwards the tailnet to it. Jellyfin runs with host networking, and the host firewall keeps it off the LAN.

The firewall on the home server and the laptop node denies all inbound traffic by default and accepts it only on the `tailscale0` interface. On the home server, a few extra rules let containers on internal Docker bridges reach host ports for health checks and metrics. SSH, Cockpit, and every web UI go through the tailnet. A Tailscale ACL limits the servers and the desktop to my own devices, and the policy file has tests that deny access from shared users.

See [docs/network-topology.md](docs/network-topology.md) for the diagram and trust boundaries.

## Monitoring

[Mission Control](https://github.com/SaiAnumula/homelab-mission-control) is a dashboard I wrote to see every machine on one page. Each Linux host runs a small Python telemetry agent that uses only the standard library. The dashboard on the home server polls each agent and shows:

- CPU, GPU, VRAM, memory, disk, and temperature
- Docker container state and health
- The systemd units I list
- SMART health for each drive, when `smartctl` is available

Agents listen only on the LAN and the tailnet.

Alongside Mission Control, the home server runs a standard observability layer. Prometheus scrapes node-exporter, cAdvisor, and blackbox probes on every host. Grafana serves the dashboards. Loki stores container and host logs that Alloy ships from each host. These containers belong to the live deployment but are not part of the Compose projects in this repository.

### Alerting

Every alert ends up in a private Discord channel:

- Prometheus alert rules cover hosts that are down or unreachable, CPU, memory, disk, and temperature limits, disks predicted to fill, failed HTTP probes, killed containers, expiring TLS certificates, and failed systemd units. Alertmanager sends them to Discord. It reads the webhook URL from a secret file, not from its config.
- smartd on the home server and the laptop node runs a short SMART self-test every day and a long one every week. It reports failing health checks and temperature limits to Discord through a small hook script.
- Each scheduled job is a systemd unit with an `OnFailure=` hook that posts the failed unit's name to Discord, at most once every 6 hours per unit.
- A separate check runs every 10 minutes and alerts if the newest photo backup is older than expected.

Prometheus and Alertmanager run on the server they watch, so an outage of that server would also silence its alerts. A dead-man switch on healthchecks.io covers that case from outside the homelab:

- A `Watchdog` rule in Prometheus always fires. Alertmanager routes it to a separate receiver that pings healthchecks.io every 5 minutes. If the pings stop because the server, Prometheus, Alertmanager, or the network is down, healthchecks.io alerts on Discord.
- The Mission Control alerter and the nightly photo backup ping their own healthchecks.io checks when they finish, and report a failure when the run fails. A missed or failed ping also alerts on Discord.
- The ping URLs are secrets. They live in files on the server and stay out of Git.

## Design decisions

### Containers for each service

Each service has its own Docker Compose file, so I can read, rebuild, or move it on its own. Application data and secrets stay on the server and out of Git.

### Moving from Plex to Jellyfin

I ran Plex and Jellyfin side by side on the same media library for a while to see whether Jellyfin could replace Plex completely. In December 2026 I made the switch and retired Plex. Its config is archived on the server in case I need it back.

One media server is simpler to run than two. There is one container to update, one set of transcoding settings, and one config to back up. Plex has also moved features behind payments. Watching my own videos away from home now needs a paid pass on the server owner's account or the viewer's, and by default people sign in to my server through a Plex account.

Jellyfin is free and open source, with no subscription or locked features. Its user accounts live on my server instead of with a central service. It streams the same way over Tailscale whether I'm home or not, and I decide how transcoding, metadata, and plugins work. The trade-off is polish. Jellyfin's apps are rougher than Plex's, setup takes more manual work, and it is harder to use day to day.

### GPU transcoding on the home server

The GTX 1050 Ti handles Jellyfin transcoding through NVENC and NVDEC. Immich uses the same card through CUDA for face recognition and smart search. Both containers request the GPU through the NVIDIA container runtime.

The runtime has two parts. The container toolkit mounts the driver devices into the container, but the NVENC encode and NVDEC decode userspace libraries live on the host and must match the installed kernel driver. A host missing those libraries passes the device request and still fails every hardware encode, so I verify the pipeline with a one-frame synthetic `h264_nvenc` test before relying on it, and only then enable NVIDIA NVENC in the app settings.

### Bounded container logs

Every service in these templates caps its `json-file` logs at three rotated files of 10 MiB and sets `no-new-privileges`. Docker's default log driver keeps appending without a limit, and media servers can log heavily during scans and transcodes, which grows the root SSD silently. The cap bounds the worst case per container to 30 MiB. Each pinned image here starts cleanly under `no-new-privileges`. Apply the changes by recreating one service at a time and confirming it starts and reports healthy before moving to the next.

### Root-capacity monitoring

The server keeps databases, thumbnails, transcoded video, and metadata on its root SSD, so I watch that filesystem's growth rather than pruning reactively: the root usage percentage is checked against an 80% ceiling, and daily samples of the root, the data drive, and the fastest-growing application directories are recorded so a trend can be projected before the threshold is reached. The Compose templates publish bind paths as placeholders; the monitoring runs on the server itself, next to the real paths.

### Storage split between SSD and HDD

Photo originals and the media library live on the 2 TB HDD. Databases, thumbnails, transcoded video, and Jellyfin's config and cache live on the SSD, because those are read most often. The paths in the Compose files match my server, so review them before reuse.

### Pinned image versions

Every image in the templates is pinned to a release, and CI validates the rendered Compose output, so a floating tag like `latest` is rejected even when it only appears after an env file is applied. The live server may run different tags than the templates record; the templates hold the intended pins, and upgrades happen when I change a version on purpose, not whenever a container restarts.

### Backups that get tested

Backups use restic, which encrypts and deduplicates every snapshot. Photos go off-site to Google Drive every night. A weekly job re-downloads a sample of the off-site data and compares it with the live files. I repeat the restore drills every quarter, and a timer posts the reminder to Discord. [docs/backup-and-restore.md](docs/backup-and-restore.md) lists each backup job, its schedule and retention, and the results of the restore drills.

### Reused hardware

The always-on services run on hardware I already had.

## Repository layout

```text
homelab/
├── LICENSE
├── README.md
├── .gitignore
├── .github/workflows/
│   └── validate.yml
├── docs/
│   ├── backup-and-restore.md
│   ├── network-topology.md
│   └── diagrams/
│       ├── logical-topology.svg
│       └── physical-topology.svg
├── immich/
│   ├── docker-compose.yml
│   └── .env.example
└── jellyfin/
    ├── docker-compose.yml
    └── .env.example
```

## Prerequisites

- Docker Engine with Docker Compose v2 (`docker compose`).
- NVIDIA Container Toolkit if you keep the GPU transcoding and Immich ML blocks, plus the host's NVIDIA encode/decode userspace libraries matching the installed kernel driver (on Ubuntu, `libnvidia-encode-*` and `libnvidia-decode-*`). Remove `deploy.resources.reservations.devices` on CPU-only hosts.
- Tailscale is optional. The templates render with any IPv4 address in `TAILSCALE_IP`.

## Using the examples

1. Change the volume paths and GPU settings to match your system.
2. Copy the `.env.example` in the service folder to `.env`.
3. Replace every placeholder with a strong, unique value, and set `TAILSCALE_IP` to the host's address from `tailscale ip -4`.
4. Run `docker compose config` to check the file. Required variables, such as the Immich database settings, fail with an explicit message when they are unset or empty.
5. Confirm storage paths, permissions, and backups, then start the stack.

The Compose files document my setup. They are not production defaults for every environment.

## Roadmap

- [x] Add service health and resource monitoring ([Mission Control](https://github.com/SaiAnumula/homelab-mission-control))
- [ ] Replace the failed desktop memory module
- [x] Add Compose validation to GitHub Actions
- [x] Document the backup and restore process
- [x] Run and log the first restore test
- [x] Send alerts to Discord and run SMART self-tests on the servers
- [x] Add a healthchecks.io dead-man switch for the monitoring stack
- [x] Cap container logs and set no-new-privileges in every Compose template
- [ ] Add an Ansible playbook for host setup

## Related project

[Raspberry Pi NAS build walkthrough](https://youtu.be/0SLmClxMjXE)

## License

This repository is available under the [MIT License](LICENSE).
