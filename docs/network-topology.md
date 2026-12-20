# Network topology

The homelab spans two separate physical networks connected by a Tailscale WireGuard overlay:

- The Ubuntu home server is the only homelab host on my residential home LAN. The home router forwards no inbound ports.
- My main desktop, laptop node, Raspberry Pi 5, and admin devices sit on separate externally managed wired and Wi-Fi networks that I do not control.
- All machines connect peer-to-peer over Tailscale. The home server is a normal Tailscale peer and does not act as a subnet router or VPN exit gateway.

## Physical topology

![Homelab physical network topology](diagrams/physical-topology.svg)

| Host | Location and network | Uplink | Hardware | Role |
|---|---|---|---|---|
| Ubuntu home server | Home LAN | Wired 1 GbE | Intel Core i5-3570K, NVIDIA GTX 1050 Ti, SSD + 2 TB HDD | Primary always-on Docker host, media, photos, monitoring, Mission Control dashboard |
| Main desktop | Remote network (externally managed) | Wired Ethernet | Intel Core i5-13600KF, 24 GB DDR4, AMD Radeon RX 9070 (16 GB VRAM), CachyOS | Daily workstation, local AI workloads (paused) |
| Laptop node | Remote network (externally managed) | Wi-Fi | Intel Core i3-1215U, 16 GB RAM, Ubuntu 24.04 LTS | Secondary Docker host (monitoring agents) |
| Raspberry Pi 5 | Remote network (externally managed) | External network | 4 GB model | NAS proof of concept |
| Admin devices | Remote / mobile | Wi-Fi / cellular | Laptop, tablet, phone | Administration and service access over Tailscale |

## Logical and Docker topology

![Homelab logical and Docker network topology](diagrams/logical-topology.svg)

```mermaid
flowchart TD
    Internet((Internet))

    subgraph Home["Home LAN"]
        Router["Home router (NAT, no port forwards)"]
        Server["Ubuntu home server<br/>Immich, Jellyfin,<br/>Homepage, Wallos, Cockpit,<br/>Mission Control,<br/>Prometheus, Grafana, Loki, Alloy, Alertmanager (stopped)"]
    end

    subgraph Remote["Remote network (externally managed)"]
        Desktop["Main desktop (CachyOS)<br/>Cockpit, Mission Control agent"]
        Laptop["Laptop node (Ubuntu)<br/>node-exporter, cAdvisor, Alloy,<br/>Cockpit, Mission Control agent"]
        Pi["Raspberry Pi 5 NAS PoC"]
        Admin["Admin devices"]
    end

    Internet --> Router
    Router --> Server
    Server -. "Tailscale telemetry polling" .-> Desktop
    Server -. "Tailscale telemetry polling" .-> Laptop
    Laptop -. "Tailscale metrics and logs (inactive)" .-> Server
    Admin -. "Tailscale Serve HTTPS & SSH" .-> Server
    Admin -. "Tailscale administration" .-> Desktop
    Admin -. "Tailscale administration" .-> Laptop
    Admin -. "Tailscale administration" .-> Pi
```

The Prometheus, Grafana, Loki, Alloy, and Alertmanager containers are stopped as of December 2026, as are the exporters on the home server and the desktop. Mission Control is the monitoring that runs now. The diagrams and tables on this page still show where the stopped containers sit and how they bind.

## Docker networking and Tailscale connectivity

On the home server, Compose stacks use isolated bridge networks where possible and host networking only where local discovery or host metrics require it:

| Stack / Service | Docker network | Live binding | Access path |
|---|---|---|---|
| Immich (`immich_server`, ML, Postgres, Redis) | `immich_default` (bridge) | `127.0.0.1:2283` | Tailscale Serve HTTPS (`:443`) and TCP (`:2283`) |
| Homepage (nginx proxy + dashboard) | `homepage_default` (bridge) | `127.0.0.1:3010` | Tailscale Serve HTTPS (`:8443`) |
| Wallos | `wallos_wallos_internal` (bridge) | `127.0.0.1:8282` | Tailscale Serve HTTPS (`:10443`) |
| Grafana, Prometheus, Loki, Alertmanager | `monitoring_mon` (bridge) | `tailscale0` IP only (`:3000`, `:9090`, `:3100`, `:9093`) | Direct over tailnet (stopped) |
| Jellyfin | `host` | `:8096` | Host firewall accepts it only on `tailscale0` |
| `node-exporter`, `cAdvisor`, `Alloy`, `blackbox` | `host` | Host stack | Metrics scraped by Prometheus, logs pushed to Loki (stopped) |
| Cockpit (all Linux hosts) | Native systemd | `127.0.0.1:9091` on home server | Tailscale Serve HTTPS (`:9443`) and tailnet access |
| Mission Control | Native systemd | Dashboard `:8080`, agents `:4242` | Tailscale peer polling across sites |

## Trust boundaries

- The home LAN and the remote network are separate physical networks with no shared Layer 2 broadcast domain. The remote devices sit on separate externally managed wired and Wi-Fi subnets and do not rely on direct local-LAN connectivity between each other. Tailscale is the common logical network connecting all devices across both locations.
- The home server does not advertise subnet routes or act as a Tailscale exit node.
- In this repository's templates, Immich and Jellyfin bind only to the server's Tailscale address. On the live server, Immich, Homepage, Wallos, and Cockpit publish to loopback and Tailscale Serve terminates HTTPS for the tailnet. Jellyfin runs with host networking, and the host firewall accepts its port only on `tailscale0`.
- When running, Grafana, Prometheus, Loki, and Alertmanager bind directly to the home server's `tailscale0` address rather than `0.0.0.0`.
- UFW on the home server and the laptop node denies inbound traffic by default and accepts it only on `tailscale0`. The home server also allows a few container-to-host ports on internal Docker bridges for health checks and metrics. On those two hosts, SSH and admin interfaces are not reachable from the local network.
- A Tailscale ACL limits the servers and the desktop to my own devices, and its tests check that shared users are denied.
- Homepage and Wallos run on the live hosts outside the Compose templates in this repository. The stopped Prometheus, Grafana, Loki, Alloy, and Alertmanager containers are also still installed outside those templates.
- This public copy leaves out secrets, private IP addresses, `.ts.net` hostnames, MAC addresses, and Tailscale ACL policy.
