# 04. Networking

Linux networking is built from interfaces, addresses, routes, sockets, firewall rules, and name resolution. Troubleshooting starts by checking each layer in order.

```mermaid
flowchart TD
  App[Application] --> Socket[Socket]
  Socket --> TCPUDP[TCP or UDP]
  TCPUDP --> IP[IP routing]
  IP --> Link[Network interface]
  Link --> Wire[LAN, Wi-Fi, VPN, cloud network]
```

## Core commands

```bash
ip addr
ip route
ss -tulpn
resolvectl status
ping -c 3 1.1.1.1
curl -I https://example.com
```

## Reading routes

The default route is used when no more specific route matches.

```bash
ip route get 8.8.8.8
```

## Firewall concepts

Modern systems commonly use `nftables`, often through a higher-level tool such as `firewalld` or `ufw`.

```bash
sudo nft list ruleset
sudo ufw status verbose
```

!!! tip "Best practice"
    Open only the ports that a host actually serves. Document why each allowed inbound port exists and which team owns it.

!!! warning "Security note"
    Binding a service to `0.0.0.0` exposes it on all IPv4 interfaces unless a firewall blocks it. Prefer `127.0.0.1` for local development services.

## Exercise

Use `ss -tulpn` to find listening TCP sockets. For each public listener, identify the process and whether it should be reachable from other hosts.

## Lab: Debug DNS versus routing

```bash
ping -c 2 1.1.1.1
getent hosts example.com
curl -v https://example.com/
ip route get 1.1.1.1
```

If the IP ping works but name lookup fails, investigate resolver configuration. If both fail, inspect routes and interface state first.
