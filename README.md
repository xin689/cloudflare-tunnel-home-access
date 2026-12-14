# Cloudflare Tunnel Home Access

Reach home services (NAS, photo library, dashboards) from anywhere
through a Cloudflare Tunnel — **zero inbound ports opened** on your
router, no public IP required, and it works behind CGNAT. This repo is
a documented example configuration plus the operating discipline around
it: Access policies, tunnel-vs-port-forwarding trade-offs, and the
pitfalls that bite in practice.

## 中文简介

Cloudflare Tunnel 零开端口访问家里服务：家里主动向外建一条出站隧道，
外部请求经 Cloudflare 边缘进来，路由器一个入站端口都不用开，也不要
求公网 IP，CGNAT 后面照样通。仓库提供带占位符的配置示例、Access
访问策略建议，以及和端口转发方案的取舍说明。

## How it works

```
phone / laptop ──HTTPS──> Cloudflare edge ──(existing outbound tunnel)──>
cloudflared at home ──HTTP──> 192.168.1.10:5000 (NAS web UI)
```

- `cloudflared` running at home dials **out** to Cloudflare and holds
  the connection open. Your router needs no port forwarding, your home
  IP is never published in DNS, and there is no listening socket for
  scanners to find.
- Each public hostname (`files.example.com`, …) maps to one internal
  service in the ingress rules. Unmatched hostnames hit a mandatory
  catch-all 404 instead of leaking to a default service.
- TLS to the visitor is terminated at the edge with a real certificate;
  the last hop inside your LAN can be plain HTTP.

## Features

- Annotated `config.example.yml`: multiple hostnames, path-based
  routing, per-service timeouts, self-signed-origin handling, and the
  mandatory catch-all rule.
- Placeholder-only examples — no real domains, tunnel IDs or LAN layout.
- Access-policy guidance (below) so the tunnel is not an open door.
- `.gitignore` that keeps tunnel credentials and real configs out of git.

## Install / Usage

```bash
# 1. Install cloudflared (see Cloudflare's package instructions), then:
cloudflared tunnel login
cloudflared tunnel create home
cloudflared tunnel route dns home files.example.com

# 2. Adapt the example config
cp config.example.yml ~/.cloudflared/config.yml   # replace placeholders
cloudflared tunnel ingress validate
cloudflared tunnel ingress rule https://files.example.com

# 3. Run it as a service so it survives reboots
sudo cloudflared service install
sudo systemctl enable --now cloudflared
systemctl status cloudflared
```

Validate the ingress rules before every restart — a rule-ordering
mistake silently sends a hostname to the wrong internal service.

## Lock it down with Cloudflare Access

A tunnel hostname is reachable by anyone who knows or guesses it.
Put Cloudflare Access (Zero Trust) in front of every hostname:

- **Email one-time PIN** for family use: only listed addresses can
  request a login code. No passwords to phish or reuse.
- **Geography / IP rules** as a second layer if your household only
  ever connects from one country or a few networks.
- **Service tokens** for machine clients (scripts, sync tools) instead
  of punching unauthenticated holes for them.
- Keep the origin service's own login enabled too. Access is a gate,
  not a replacement for the application's authentication.

## Tunnel vs port forwarding

| | Cloudflare Tunnel | Port forwarding + DDNS |
|---|---|---|
| Inbound ports | none | one per service |
| Public IP needed | no (CGNAT-safe) | yes |
| Home IP exposed | no | yes, in DNS |
| Protocols | HTTP(S) mainly | anything (SSH, VPN, games) |
| Throughput | via Cloudflare edge | direct, full line rate |
| Extra dependency | Cloudflare account + edge | none |

Rule of thumb: web UIs go through the tunnel; raw protocols (SSH, VPN,
game servers) still want a forwarded port or a mesh VPN. Running both
is normal.

## Common pitfalls

- **Large files and streaming** — traffic hairpins through the edge, so
  bulk transfers and high-bitrate media are slower than direct access
  and subject to Cloudflare's terms for non-HTML content. Use the LAN
  address at home; treat the tunnel as the away-from-home path.
- **Origin certificates** — if the internal service serves HTTPS with a
  self-signed certificate, either give it a real one, drop to HTTP on
  the trusted LAN hop, or set `noTLSVerify` for that rule only and
  understand you have disabled origin verification there.
- **Rule order** — ingress is first-match. A broad hostname rule above
  a path rule shadows it completely; `ingress validate` plus
  `ingress rule <url>` catches this before your users do.
- **Credentials file** — `<TUNNEL_ID>.json` is a bearer secret for the
  tunnel. Mode 600, never in git, rotate by recreating the tunnel if
  it leaks.
- **One tunnel, many hostnames** — you rarely need a tunnel per
  service; one connector with several ingress rules is simpler to
  monitor. Split tunnels only for genuinely separate machines/trust
  zones.

## Repository structure

```
.
├── config.example.yml   # annotated ingress config, placeholders only
├── LICENSE
└── .gitignore           # credentials and real configs stay out of git
```

## Roadmap

- Terraform example for tunnel + DNS + Access policy as code.
- Health-check snippet (edge reachability + origin latency).
- Notes on running the connector in a container with a read-only
  credentials mount.

## Contributing

Issues and pull requests are welcome. Examples must stay placeholder-
only: no real domains, tunnel IDs, credentials, or LAN details.

## License

MIT — see [LICENSE](LICENSE).
