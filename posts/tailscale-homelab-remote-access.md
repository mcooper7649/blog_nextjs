---
title: 'Tailscale: Reach Your Homelab From Anywhere Without Opening Ports'
date: '2026-12-25'
image: cover.jpg
excerpt: Put your servers on a private WireGuard-based network with Tailscale. Install, MagicDNS, subnet routers, exit nodes, ACLs, and running it in Docker.
isFeatured: false
belt: green
coverPending: true
coverPrompt: 'a single heavy wooden gate in a stone wall with one glowing vermilion lantern hanging above it, a narrow private path leading through it into a quiet garden'
---

The classic way to reach a homelab from outside is to forward a port on your router, point a dynamic DNS name at it, and hope the service behind it is patched. Every forwarded port is a public door that the whole internet can knock on.

[Tailscale](https://tailscale.com) takes a different approach. It builds a private network (a "tailnet") out of your devices using WireGuard, and each device gets a stable private address. Nothing is exposed publicly: a device can only reach another device if it is on your tailnet and your access rules allow it. It usually works behind NAT without any router configuration, because devices coordinate through Tailscale's servers and then connect directly to each other where possible, falling back to relays when they cannot.

This post covers the practical setup: installing it, naming and reaching machines, exposing a whole LAN through one machine, running it in Docker, and locking things down.

## Install and join the tailnet

On a Linux server, Tailscale provides an install script:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

`tailscale up` prints a login URL. Open it, authenticate, and the machine joins your tailnet. Repeat on your laptop and phone using the apps. Then check what you have:

```bash
tailscale status
tailscale ip -4      # this machine's 100.x.y.z address
```

Tailscale addresses come from the `100.64.0.0/10` range, so they will not collide with typical home networks like `192.168.1.0/24`.

From the laptop you can now SSH to the server using that address from anywhere:

```bash
ssh user@100.101.102.103
```

## MagicDNS: use names, not IPs

With MagicDNS enabled (it is on by default for newer tailnets, and can be toggled in the admin console's DNS page), every device is reachable by its machine name:

```bash
ssh user@homeserver
curl http://homeserver:8080
```

The machine name defaults to the hostname. You can rename devices in the admin console. Fully qualified names look like `homeserver.<tailnet-name>.ts.net`.

## Subnet routers: reach devices that cannot run Tailscale

A printer, a NAS appliance, or an IoT hub often cannot run the Tailscale client. You can instead pick one machine on the LAN to act as a **subnet router** that forwards traffic into the LAN.

First, enable IP forwarding on that machine:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Then advertise your LAN range:

```bash
sudo tailscale up --advertise-routes=192.168.1.0/24
```

Advertising is not enough on its own: you must **approve the route** in the admin console (Machines, then the machine's route settings). Once approved, other devices can reach `192.168.1.x` addresses as if they were home. On Linux clients you may also need to accept routes with `tailscale up --accept-routes`; other platforms accept them by default.

## Exit nodes: route all traffic through home

An exit node sends all of a device's internet traffic through a chosen machine. This is handy on untrusted Wi-Fi, since your traffic leaves from your home connection.

On the machine at home (with IP forwarding enabled as above):

```bash
sudo tailscale up --advertise-exit-node
```

Approve it in the admin console, then on the client:

```bash
tailscale set --exit-node=homeserver
# and to go back to normal:
tailscale set --exit-node=
```

## Tailscale in Docker

Sometimes you want a single container to appear as its own device on the tailnet. The official image is `tailscale/tailscale`. Generate an auth key in the admin console (Settings, Keys) and keep it in an `.env` file that is not committed:

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    hostname: media-box
    environment:
      - TS_AUTHKEY=${TS_AUTHKEY}
      - TS_STATE_DIR=/var/lib/tailscale
      - TS_USERSPACE=false
    volumes:
      - ts-state:/var/lib/tailscale
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
    restart: unless-stopped

  jellyfin:
    image: jellyfin/jellyfin
    network_mode: service:tailscale
    depends_on:
      - tailscale

volumes:
  ts-state:
```

Two details matter. `network_mode: service:tailscale` makes the app share the Tailscale container's network namespace, so it is reachable on the tailnet at `media-box`. And the state volume keeps the node identity across restarts; without it, each restart registers a new device.

## Tailscale Serve: HTTPS inside the tailnet

If you run a web app on a machine, `tailscale serve` can proxy it over HTTPS with a certificate for your `ts.net` name, visible only to tailnet members:

```bash
tailscale serve --bg 3000
tailscale serve status
```

HTTPS certificates must be enabled in the admin console first. This is a convenient alternative to running your own reverse proxy for services that only you need to reach. For public-facing services you would still use something like the setup in [Nginx as a Reverse Proxy with Docker](/posts/nginx-reverse-proxy-docker).

## Lock it down with ACLs

By default, devices owned by the same user can reach each other. As the tailnet grows you will want tighter rules. The access policy is a JSON-like (HuJSON, so comments are allowed) file edited in the admin console. This example lets only the `admin` group SSH into servers tagged `homelab`, and lets everyone reach one web port:

```json
{
  "tagOwners": {
    "tag:homelab": ["autogroup:admin"]
  },
  "acls": [
    {
      "action": "accept",
      "src": ["autogroup:admin"],
      "dst": ["tag:homelab:22"]
    },
    {
      "action": "accept",
      "src": ["autogroup:member"],
      "dst": ["tag:homelab:443"]
    }
  ]
}
```

Tags give servers an identity independent of any one person, and tagged devices do not have their keys expire with a user session. Start from a permissive policy, then tighten it incrementally and test each change.

## Gotchas

- **Key expiry.** Device keys expire by default after a period. Servers that must stay reachable should be tagged or have key expiry disabled in the admin console, otherwise they silently drop off the tailnet.
- **Subnet routes need approval.** Advertising a route does nothing until you approve it.
- **Overlapping LANs.** If you visit a network that also uses `192.168.1.0/24`, a subnet route will conflict. Using a less common home range avoids this.
- **Direct vs relayed.** `tailscale status` shows whether a peer connection is direct or relayed; `tailscale ping <host>` shows which path is used. Relayed connections work but have higher latency.
- **It does not replace host security.** Keep SSH hardened and services patched; Tailscale narrows who can reach them, not whether they are vulnerable.

## Further reading

- [Self-Hosting RustDesk](/posts/self-hosting-rustdesk) works well when its ports are only exposed over the tailnet.
- [Self-Hosting a Homelab with Docker Compose](/posts/self-hosting-homelab-docker-compose) for the Compose patterns used above.
- The official [Tailscale docs](https://tailscale.com/kb) cover subnet routers, exit nodes, and ACL syntax in depth.
