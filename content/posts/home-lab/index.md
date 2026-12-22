---
title: My homelab setup
date: 2026-12-22
author: Varun R Mallya
description: An AI-written overview of what runs where.
tags:
  - homelab
  - ansible
  - self-hosting
toc: false
---

**Note:** This post was written by AI. I will write one on my own as I get time.

![The rack cabinet, with the router and power strip on top](rack.jpg)

The setup is described in one ansible repository.
Its tasks are idempotent, so replaying a playbook on an already correct machine changes nothing.

## Machines

- **home-node**: a Toshiba laptop running Ubuntu 26.04, which does most of the work at home.
- **compiler**: another laptop at home, which can be put to sleep and woken remotely.
- **gateway**, **himari** and **veldora**: VMs on Oracle Cloud.

| Machine | Hardware | CPU | RAM | Storage | OS |
|---|---|---|---|---|---|
| home-node | Toshiba Satellite Radius P55W-B | Intel i7-4510U, 2 cores / 4 threads | 8 GB | 500 GB SSD, 2 × 4 TB HDD, 500 GB HDD | Ubuntu 26.04 |
| compiler | Lenovo IdeaPad Gaming 3 15IMH05 | Intel 10th gen, 6 cores / 12 threads | 16 GB | 1 TB HDD | Ubuntu 26.04 |
| gateway | Oracle Cloud VM | AMD EPYC 7551, 2 vCPUs | 1 GB | 50 GB | Ubuntu 24.04 |
| himari | Oracle Cloud VM | AMD EPYC 7551, 2 vCPUs | 1 GB | 50 GB | Ubuntu 24.04 |
| veldora | Oracle Cloud VM | Arm Neoverse-N1, 4 cores | 24 GB | 100 GB | Ubuntu 24.04 |

The machines talk to each other over [Tailscale](https://tailscale.com). The public web apps go through Cloudflare tunnels, which dial out and need no open port.

![Requests go from the internet to Cloudflare, then through a tunnel to home-node or himari](traffic.svg)

Metrics and sleep commands travel over Tailscale, and Wake-on-LAN over the local network.

![home-node collects metrics from compiler, gateway, himari and veldora, and can put compiler to sleep or wake it](tailnet.svg)

## home-node

![Inside the rack: laptop hardware on the shelf, two drives in a USB dock and a backup drive below](inside.jpg)

Two 4TB drives, an IronWolf and a BarraCuda, sit in a USB dock. Both use btrfs, with mergerfs pooling them.

Services:

- Nextcloud for files
- Gitea and Memos, in rootless Docker under a locked user
- Jellyfin, Seanime, qBittorrent and Sublarr for media
- Prometheus and Grafana for monitoring all the machines

Sleep is masked, the lid is ignored and the backlight is forced to 0.
The battery acts as a UPS, with a clean shutdown when it gets critically low.
A hardware watchdog resets the machine after a 30 second freeze.

The ISP (Jio) rewrites plain DNS answers, which broke TMDB lookups, so home-node does all its DNS over TLS.

## compiler

From home-node:

```sh
compiler sleep
compiler wake   # Wake-on-LAN
```

The SSH key used for this can only run the sleep command.
An RTC alarm also wakes compiler on a 14 day schedule, and it shuts down at 10% battery.

## VMs

- **himari** is production. It serves [music.xeon.me](https://music.xeon.me) (Navidrome, beets and Maloja) and the [PythonBPF playground](https://pythonbpf.xeon.me), which needs KVM for Firecracker.
- **veldora** only exports metrics. Nothing else on it is managed by ansible.

## Backups

![Nextcloud files, app data and the VM copies all end up on the IronWolf drive](backups.svg)

- Nextcloud is exported into a [borg](https://www.borgbackup.org) repository every second day, on a different drive from the live data.
- App data is snapshotted periodically, with each service stopped briefly for a consistent copy.
- home-node pulls a copy of gateway and himari once a month.

If home-node's SSD dies, the plan is to reinstall Ubuntu, run the playbook and restore from the data drives.
The Nextcloud restore has not been tested end to end.

## Secrets

The repository holds no plain text passwords or tokens. The tunnel token, scrape passwords and app data stay on the hosts.
