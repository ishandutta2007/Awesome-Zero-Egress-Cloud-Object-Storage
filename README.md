# Awesome-Zero-Egress-Cloud-Object-Storage

## Top Zero Trust Device Client Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Endpoint Agents, Device Posture & Secure Network Access*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Zero Trust Device Clients**. These endpoint agents run on user devices—laptops, phones, servers—to enforce identity verification, device posture checks, and encrypted tunneling to private resources. They replace traditional VPN clients with continuous, context-aware access control based on the principle of "never trust, always verify."

**Examples** include Cloudflare WARP (now Cloudflare One Client), Tailscale Client, Zscaler Client Connector, Palo Alto GlobalProtect, Netskope Client, Twingate Client, OpenVPN Connect, Cisco Secure Client (AnyConnect), Perimeter 81 (Check Point SASE Agent), WireGuard, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted device clients, transparent tunneling agents, and privacy-respecting endpoint connectivity—ideal for homelab operators, developers, and security teams building vendor-neutral Zero Trust access without per-seat SaaS pricing.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare One Client (formerly WARP)](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/)**  
  Lightweight endpoint agent that routes device traffic through Cloudflare's network for identity-aware filtering, device posture checks, and private network access; supports Traffic and DNS mode (full security) or DNS-only mode [citation:1].

- **[Tailscale Client](https://tailscale.com/)**  
  WireGuard-based mesh client that authenticates users via identity providers and enforces default-deny ACLs (now evolving to grants with application-layer permissions); available on all major platforms with a self-hosted control plane option via Headscale [citation:2][citation:12].

- **[Zscaler Client Connector](https://www.zscaler.com/)**  
  Endpoint agent that authenticates users and devices, performs posture checks, and forwards traffic via Z-Tunnel 2.0 (DTLS/TLS) to Zscaler's Zero Trust Exchange for policy enforcement [citation:3][citation:13].

- **[Palo Alto GlobalProtect](https://www.paloaltonetworks.com/)**  
  Endpoint agent for Prisma Access and NGFW that establishes IPSec or SSL tunnels, sends Host Information Profile (HIP) reports for device posture, and supports on-demand, user-logon, or pre-logon connection modes [citation:4].

- **[Netskope One Client](https://www.netskope.com/)**  
  Lightweight agent that steers traffic to Netskope's NewEdge network for SWG, CASB, ZTNA, and DLP; supports concurrent Layer 7 (ZTNA) and Layer 3 (Endpoint SD-WAN) tunnels with device posture checks [citation:5].

- **[Twingate Client](https://www.twingate.com/)**  
  Endpoint application that intercepts traffic and provides access to private Resources with device posture evaluation; includes a CLI for macOS, Windows, and Linux for terminal-based management [citation:6].

- **[OpenVPN Connect](https://openvpn.net/)**  
  Official OpenVPN client supporting Access Server (self-hosted) and CloudConnexa (cloud-delivered) with device posture checks, SAML SSO, split-tunneling, and kill switch functionality [citation:7].

- **[Cisco Secure Client (AnyConnect + ZTA)](https://www.cisco.com/)**  
  Unified endpoint agent combining traditional VPN (AnyConnect) with a Zero Trust Access (ZTA) module; requires TPM 2.0 or Apple Secure Enclave for enrollment and supports SSO/SAML authentication [citation:8].

- **[Perimeter 81 (Check Point SASE Agent)](https://www.perimeter81.com/)**  
  SASE agent for secure internet and private access, supporting Windows, macOS, and Linux with MDM silent installation and agentless options for BYOD/contractor users [citation:9].

- **[WireGuard](https://www.wireguard.com/)**  
  Ultra-fast, modern VPN tunnel protocol that serves as the transport layer for many Zero Trust clients (Tailscale, NetBird, Headscale); available as official clients for all major platforms.

## Open-Source GitHub Projects

- **[NetBird Client](https://github.com/netbirdio/netbird)**  
  WireGuard-based overlay client with SSO, MFA, and granular access policies; peers initiate outbound-only connections to management, signal, and relay services, with posture checks for OS version, client version, and running processes [citation:17].

- **[Headscale (with Tailscale Client)](https://github.com/juanfont/headscale)**  
  Self-hosted implementation of Tailscale's control server; works with the official open-source Tailscale client (v1.94.1), providing WireGuard mesh networking with full control over ACLs and coordination without SaaS dependency [citation:19].

- **[Aether](https://github.com/CluvexStudio/Aether)**  
  User-space proxy client that tunnels traffic out of filtered networks and exposes a local SOCKS5 proxy; supports Cloudflare Zero Trust enrollment via `--team` with multiple sign-in methods (email OTP, service token, JWT) and works on Linux, macOS, Android/Termux, and OpenWrt [citation:10].

- **[OpenZiti Client (ziti-sdk-golang)](https://github.com/openziti/ziti-sdk-golang)**  
  SDK for building custom OpenZiti endpoint clients; enables applications to dial (access) or bind (host) services with x509, username/password, or JWT authentication, and supports posture state submission [citation:18][citation:27].

- **[cl-ztna](https://github.com/cl-03/cl-ztna)**  
  Zero Trust Network Access client implemented in Common Lisp, compatible with the Chint Trusted Access protocol; features TLS/DTLS tunneling, TAP adapter integration, split DNS, and a cross-platform GUI (Windows 10/11) [citation:11].

- **[OpenNHP](https://github.com/OpenNHP/opennhp)**  
  Lightweight, cryptography-powered toolkit implementing Network-Infrastructure Hiding Protocol (NHP) that enforces authentication-before-connect, rendering IPs, ports, and domains invisible to unauthorized users; Go-based with IETF draft specification [citation:15][citation:24].

### Additional Strong Open-Source Options

- **Tailscale Client (open source)** — The official client is open source and works with both Tailscale SaaS and self-hosted Headscale; available on GitHub under the `tailscale/tailscale` repository.
- **Pomerium** — While primarily an identity-aware proxy (not a device client), Pomerium's clientless approach and SSH certificate issuance eliminate the need for endpoint agents in many scenarios [citation:25].
- **Authelia** — Authentication companion often paired with reverse proxies; not a device client itself but part of a clientless Zero Trust stack.
- **WireGuard Tools** — Official userspace tools and kernel module for building custom WireGuard-based clients.

**Frameworks for building custom systems**: Combine **NetBird** or **Headscale + Tailscale Client** for WireGuard mesh connectivity with identity-aware policies, **OpenZiti SDK** if you need application-embedded Zero Trust (non-HTTP protocols, dark services), **Aether** for Cloudflare Zero Trust enrollment on Linux/OpenWrt, and **OpenNHP** for infrastructure-hiding authentication-before-connect.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Zero Trust device clients require significant system privileges (network extension, packet filter, or TUN/TAP access) to intercept and tunnel traffic; review permissions before installation.
- Some clients enforce strict posture checks (TPM, disk encryption, OS version) that may not be compatible with older or unmanaged devices.
- Self-hosted solutions require you to manage the control plane, key rotation, and policy updates yourself; misconfiguration can expose services or lock out legitimate users.

---

**Made for security engineers, IT administrators, homelab operators, and developers building endpoint-level Zero Trust access without per-seat SaaS lock-in.**  
Let's make device clients more open, auditable, and self-hostable.
