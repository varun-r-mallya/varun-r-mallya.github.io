---
title: My homelab setup
date: 2026-12-22
author: Varun R Mallya
description: The laptops and cloud VMs behind my files, media, music, and monitoring.
tags:
  - homelab
  - ansible
  - self-hosting
toc: false
---

![The rack cabinet, with the router and power strip on top](rack.jpg)

Most of what I self-host runs on a Toshiba laptop in this rack. It's called home-node, and it holds my files, Git repos, notes, and media library. The laptop boots from an SSD, with two hard drives in a USB dock for most of the data. A second laptop can spend most of its time asleep. The Oracle VMs run the public services I want available even when the rack at home is down.

I keep the machine setup in one Ansible repo. The playbooks handle packages, accounts, mounts, and services, so I can apply one change or use the same setup to rebuild a machine.

## The machines

| Machine | Hardware | CPU | RAM | Storage | OS |
|---|---|---|---|---|---|
| home-node | Toshiba Satellite Radius P55W-B | Intel i7-4510U, 2 cores / 4 threads | 8 GB | 500 GB SSD, 2 × 4 TB HDD, 500 GB HDD | Ubuntu 26.04 |
| compiler | Lenovo IdeaPad Gaming 3 15IMH05 | Intel 10th gen, 6 cores / 12 threads | 16 GB | 1 TB HDD | Ubuntu 26.04 |
| gateway | Oracle Cloud VM | AMD EPYC 7551, 2 vCPUs | 1 GB | 50 GB | Ubuntu 24.04 |
| himari | Oracle Cloud VM | AMD EPYC 7551, 2 vCPUs | 1 GB | 50 GB | Ubuntu 24.04 |
| veldora | Oracle Cloud VM | Arm Neoverse-N1, 4 cores | 24 GB | 100 GB | Ubuntu 24.04 |

The machines talk to each other over [Tailscale](https://tailscale.com) for administration and metrics. The public web apps use Cloudflare Tunnels. The tunnel connector dials out from each host, so I can publish a web app on home-node without forwarding a port on the router.

![Public HTTPS traffic goes through Cloudflare to web apps on home-node, himari, and gateway](traffic.svg)

## What runs on home-node

![Inside the rack: laptop hardware on the shelf, two drives in a USB dock and a backup drive below](inside.jpg)

### Files, Git, and notes

**Nextcloud** handles file sync. Its live files sit on the BarraCuda in a dedicated Btrfs subvolume. **Gitea** is where I host Git repos, and **Memos** gives me somewhere to drop short notes. Those two run in rootless Docker under a dedicated account. I back up their app data separately, so rebuilding the SSD doesn't depend on keeping the old containers around.

The dock has two 4 TB drives, an IronWolf and a BarraCuda. Both use Btrfs, and mergerfs gives me a single path for folders I want to access as one pool. The pool is for general storage. Nextcloud and the media library each use a specific drive, so I know which disk holds the live files and where to put the backup.

### Media apps

**Seanime** is the anime library and the place I go to find episodes. It hands downloads to **qBittorrent**, which writes them to the IronWolf. **Jellyfin** serves the library to playback devices, and **Sublarr** looks for subtitles and writes them alongside the videos.

All four apps see the same path, `/mnt/lts-data`. When Seanime tells qBittorrent where to put a file, the path means the same thing to both apps. Jellyfin and Sublarr can then work from the same files without a second copy of the library. The media mount has its own Btrfs subvolume, which keeps a busy downloads folder out of the scheduled snapshots.

### Dealing with power cuts.

After a power interruption, Linux rediscovered the IronWolf under a new device name. The media mount still pointed at the old device. The disk looked like it was back, while qBittorrent, Seanime, and Jellyfin stayed down.

The recovery code now in Ansible checks both drives on reconnect and retries every 30 seconds. It verifies that each mount belongs to the expected drive and is writable before starting the apps that use it. If a stale mount is still busy, recovery waits and tries again. The mergerfs pool comes back once both drives are ready.

For a planned move, maintenance mode stops the disk-dependent apps, unmounts the filesystems, and parks both drives before powering off the dock. It pauses automatic recovery until I reconnect the dock and exit maintenance. The laptop's battery can keep home-node running during the move.

I also keep sleep disabled on home-node, blank the backlight, and shut down cleanly if the battery gets critically low. A hardware watchdog resets it after a 30-second freeze. One smaller fix came from a broken movie lookup. Jio was rewriting plain DNS answers for TMDB, so I switched home-node to DNS over TLS.

## My fat laptop sleeps most of the time.

Compiler is the other laptop. From home-node I can run `compiler sleep` over Tailscale or `compiler wake` over the local network using Wake-on-LAN. The SSH key for putting it to sleep is restricted to that command. It also has a scheduled wake-up every two weeks and shuts down if its battery falls to 10%. This is done using the RTC on the laptop. I am a huge fan of hardware watchdogs and hardware wakeups because of this.

## The VMs and what they do

**Gateway** runs the monitoring stack at `monitoring.xeon.me` and a RustDesk relay.

**Himari** hosts my [music stack](https://music.xeon.me) and the [PythonBPF playground](https://pythonbpf.xeon.me). Beets keeps the music library organised, Navidrome serves it to music players, and Maloja records what gets played. The playground runs code in Firecracker microVMs, which is why this VM needs KVM support. My music is pretty good now after a large amount of scrobbles on my phone from panoscrobble.

**Veldora** is the Arm VM. The only service this Ansible repo manages there is the metrics exporter. I use this as a general purpose cloud VM for cloud VM things like running shady cron jobs and as an ARM playground.

## Why I have two Grafanas

Home-node still has its own Prometheus and Grafana for local dashboards. Gateway has a separate copy, so it can notice when home-node goes offline. Prometheus polls the machines over Tailscale, and Grafana turns those metrics into dashboards and alert rules.

![Home-node and gateway scrape metrics over Tailscale. Gateway handles email alerts.](tailnet.svg)

Compiler can be intentionally asleep, so its offline alert checks whether it was supposed to be awake. A USB disconnect is a different case. Home-node records each disconnect as an event, so gateway can pick it up on the next scrape even if the disk is already back by then. Those are the events the disk email alerts are configured to use.

## What I can restore

![Nextcloud backups, app archives, and copies of the two VMs land on the IronWolf](backups.svg)

Nextcloud exports to a [Borg](https://www.borgbackup.org) repository on the IronWolf every other day. I keep separate archives for Gitea and Memos data and for Jellyfin, qBittorrent, and Seanime settings. The backup jobs briefly stop each app so its data stays consistent while it is copied. Home-node also pulls a copy of gateway and himari once a month.

If the SSD dies, my plan is to reinstall Ubuntu, run the playbook, and restore app data from the drives. The Nextcloud restore is still the part I need to test end to end. I also need the tunnel and monitoring credentials to get the rebuilt machine back online.

## Other things
I also have a small Raspberrry Pi Zero 2 W that I keep in my room at IIT Roorkee that is my default unmonitored VPN to the IITR network. All my services can connect to any computer on the IITR network, which is a blessing when IITR restricts important portals to the intranet for no apparent reason or when I need to access GPU servers on campus network through my machines to run jobs on them.
The Heads Up Display you see there keeps showing statistics of things running on the machine as well.
![Screenshot_20261225-190131](Screenshot_20261225-190131.png)

I hope you don't try hacking me after looking at all the stuff here :)
Oh wait you can't, I keep things updated and sandboxed. I know y'all can cook me with some zero day, but if you do that, then you lowk deserve it.
