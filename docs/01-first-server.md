# 1. Building the first server

**Goal:** a Linux server I can manage remotely from my Windows PC.

## Virtual machine

| Setting | Value |
|---|---|
| Name | `srv1` |
| System | Ubuntu Server 26.04.1 LTS (no desktop) |
| CPU / RAM / disk | 2 vCPU / 2 GB / 25 GB |
| Adapter 1 | NAT, for internet access |
| Adapter 2 | Host-only, for access from my PC |

I turned off VirtualBox's unattended installation to go through the installer
myself. In it I selected **Install OpenSSH server**.

Both adapters received an address from DHCP during installation:

![Network screen in the Ubuntu installer](../images/installer-network.png)

## Connecting over SSH

From PowerShell on Windows:

```
ssh andrii@192.168.56.101
```

On the first connection SSH shows the server's key fingerprint. The server also
prints it on its own console at first boot. If the two match, this is the right
machine and it is safe to type `yes`.

## Checking the network

```bash
ip a                    # network cards and their addresses
ping -c 4 google.com    # internet and DNS
```

![Output of ip a and ping](../images/ssh-ip-a.png)

- `enp0s3` (`10.0.2.15`) goes to the internet through NAT.
- `enp0s8` (`192.168.56.101`) is the host-only network I connect through.
- `valid_lft` on `enp0s8` shows a short DHCP lease, so the address could change.
  A server needs a fixed one, which is why static IPs are on the roadmap.
- `ping` works by name, so DNS works too. No packets were lost.

## Updates

```bash
sudo apt update        # refresh the package list
sudo apt upgrade -y    # install the updates
```

This installed 60 pending updates.
