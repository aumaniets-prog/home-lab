# Home Lab

A small virtual lab where I learn Linux administration and networking.
It runs on my own PC in VirtualBox, and I document each step, including the
things that broke and how I fixed them.

**Status:** in progress, started December 2026. One server is running, the second is next.

## Network

```mermaid
flowchart TB
    net((Internet))
    subgraph pc["Windows 10 PC with VirtualBox"]
        nat["NAT<br/>10.0.2.0/24"]
        win["PowerShell and browser"]
        hostonly["Host-only network<br/>192.168.56.0/24"]
        srv1["srv1<br/>Ubuntu Server 26.04.1 LTS<br/>OpenSSH, nginx"]
        srv2["srv2 (planned)"]
    end
    srv1 -- "enp0s3: 10.0.2.15" --- nat
    nat --- net
    srv1 -- "enp0s8: 192.168.56.101" --- hostonly
    win -- "SSH :22, HTTP :80" --- hostonly
    srv2 -.- hostonly
```

Each server has two network cards. NAT gives it internet access for updates.
The host-only network lets my PC reach it without exposing it to the rest of my home network.

## What I have done

| Topic | Details |
|---|---|
| Virtualization | Enabled AMD-V in the BIOS, created a VM (2 vCPU, 2 GB RAM, 25 GB disk) |
| Linux | Installed Ubuntu Server manually, installed updates with `apt` |
| Networking | Set up NAT and host-only adapters, checked them with `ip a` and `ping` |
| Remote access | Installed OpenSSH, connect from Windows PowerShell |
| Web server | Installed nginx, replaced the default page, managed it with `systemctl` |

## Notes

1. [Building the first server](docs/01-first-server.md)
2. [Running a web server with nginx](docs/02-nginx.md)
3. [Problems and fixes](docs/troubleshooting.md)

## Roadmap

- [x] First Ubuntu server with SSH access
- [x] nginx web server
- [ ] Second server and traffic between the two
- [ ] Static IP addresses instead of DHCP
- [ ] Firewall with `ufw`
- [ ] SSH keys instead of passwords
- [ ] First Bash script
- [ ] Run my [home network monitor](https://github.com/aumaniets-prog/home-network-monitor) in Docker
