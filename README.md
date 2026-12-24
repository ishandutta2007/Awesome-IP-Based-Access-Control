<p align="center">
  <img src="./assets/banner.svg" alt="Awesome IP-Based Access Control Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-IP-Based-Access-Control

## 🌐 Top IP-Based Access Control Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on IP Allowlisting/Denylisting, GeoIP Blocking, Threat-Intelligence Blocklists, Kernel eBPF/nftables Firewalls & Zero-Trust Overlay ACLs*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / enterprise network appliances** and **open-source projects** for **IP-Based Access Control**. These systems enforce network- and application-layer IP allowlists, denylists, CIDR range rules, ASN/GeoIP restrictions, automated brute-force IP bans, threat-intelligence blocklist feeds, and cryptographic WireGuard/overlay IP ACLs across edge proxies, Kubernetes clusters, Linux servers, and private corporate networks.



**Examples** include Cloudflare IP Access Rules, AWS WAF, Imperva, Fastly, Akamai, Palo Alto Networks, Fortinet FortiGate, Cisco Secure Firewall, Tailscale, and Twingate (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for collaborative IPS and dynamic IP blocklist engines (`CrowdSec`, `Fail2ban`, `IPsum`, `FireHOL`), kernel-level eBPF/XDP and nftables firewalls (`Cilium`, `iptables`/`nftables`, `UFW`, `Firewalld`), reverse-proxy and WAF IP ACL layers (`BunkerWeb`, `Coraza WAF`, `ModSecurity`, `Traefik`, `Envoy`, `NGINX`), and self-hosted zero-trust overlay ACL networks (`Headscale`, `NetBird`, `Firezone`, `OpenZiti`) — ideal for network security engineers, SecOps teams, SREs, and Linux/Kubernetes administrators.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global IP-based access control ecosystem spans **Web Application Firewalls ($10B–$11B in 2026)**, **Network Access Control ($5.2B–$8.0B)**, and **Zero Trust Network Access ($1.6B–$2.4B)**, growing at a 13%–25% CAGR. The market is **moderately to highly fragmented**: hyperscale cloud and SASE leaders (AWS, Cloudflare, Cisco, Palo Alto Networks) capture broad enterprise workloads, while specialized ZTNA, API-security, and open-source eBPF/WireGuard projects compete heavily at the edge.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS WAF (IP Sets & Managed Rules)](https://amazon.com)** | Managed web application firewall filtering HTTP(S) traffic at CloudFront, ALB, and API Gateway using dynamic IPv4/IPv6 IP sets, Geo-match rules, and Amazon IP reputation lists. | $5.00/mo per Web ACL + $1.00/mo per rule + $0.60 per million requests | No standalone free tier; limited WAF usage included with AWS Shield Advanced or select CloudFront flat-rate bundles (1,500 WCU default) | ~$2.93T market cap (~$797.5B TTM revenue) |
| **[Cisco Secure Firewall & Umbrella](https://cisco.com)** | Enterprise firewall and cloud security platform enforcing Talos threat-intelligence IP blocklists, network segmentation ACLs, and secure remote access policies. | Umbrella DNS Essentials from ~$2.25–$3.71/user/mo; SIG Essentials ~$5.55–$6.51/user/mo | 14-day to 30-day free trial for Umbrella / Cisco Secure Access (no credit card required via sales/partner) | ~$497B market cap (~$63.3B FY26 revenue) |
| **[Palo Alto Networks (PAN-OS / Prisma Access)](https://paloaltonetworks.com)** | Next-generation firewall and SASE platform enforcing dynamic External Dynamic Lists (EDLs), IP/GeoIP security policies, and Zero Trust Network Access (ZTNA). | Prisma Access from ~$110–$175/user/yr (unit-based: 1 user or 1 Mbps = 1 unit) | No self-serve free tier; custom Proof of Concept (PoC) via sales (30-day trials available for Prisma Cloud) | ~$400B market cap (~$11.48B FY26 revenue) |
| **[Cloudflare IP Access Rules & WAF](https://cloudflare.com)** | Edge network security service enforcing global IP, CIDR, ASN, and country-level allow/block/challenge rules with automated threat-intelligence IP reputation lists. | Pro plan at $20/mo (billed annually) or $25/mo; Business at $200/mo | Free forever plan: 5 custom WAF rules/zone, 1 MB body inspection limit, no regex in custom rules | ~$136B market cap (~$2.73B TTM revenue) |
| **[Fortinet FortiGate & FortiWeb](https://fortinet.com)** | Enterprise network firewall and WAF solution supporting automated IP threat feeds, GeoIP blocking, virtual IPs, and granular zone-based CIDR access control lists. | FortiGate-VM PAYG from ~$0.36/hr (1 vCPU); FortiWeb-VM 1 CPU from ~$3,300/yr (Cloud from ~$235/mo) | FortiGate-VM permanent free eval (1 vCPU, 2 GB RAM, 3 interfaces, 3 policies); FortiWeb Cloud 14–30 day free trial | ~$130B market cap (~$8.0B TTM revenue) |
| **[Imperva Cloud WAF & Network Firewall](https://imperva.com)** | Enterprise edge security platform providing granular IP/ASN access policies, automated bot/DDoS IP mitigation, and threat-intelligence feed enforcement. | Enterprise quote-based (typically ~$1,000+/mo depending on bandwidth and apps) | 30-day free trial for Cloud Application Security (bandwidth capped at ~100 Mbps) | ~$59B market cap (~$24.5B annual revenue, Thales) |
| **[Akamai App & API Protector (Kona Site Defender)](https://akamai.com)** | Carrier-grade edge WAF and network access control suite enforcing IP/Geo-blocking, client reputation scoring, and DDoS mitigation at internet scale. | Hybrid/marketplace from ~$0.0003/request; enterprise per-GB or request-based contracts | No self-serve free tier; structured PoCs and up to 12-month complimentary migration incentives | ~$17.1B market cap (~$4.39B TTM revenue) |
| **[Fastly Next-Gen WAF (Signal Sciences)](https://fastly.com)** | Edge cloud security platform enforcing real-time IP allowlists, virtual patching, rate-based IP blocking, and network-level access controls across global POPs. | Estimated ~$3–$8 per million requests (tiered: Security Core, Core Plus, Total) | No permanent free tier; $50 promotional trial credit for edge testing + sales-led PoC | ~$3.4B market cap (~$730M TTM revenue) |
| **[Tailscale](https://tailscale.com)** | Zero-config WireGuard mesh VPN assigning stable cryptographic Tailscale IPs (`100.x.y.z`) governed by declarative JSON/HuJSON Access Control Lists (ACLs) and posture checks. | Standard plan at $8/user/mo; Premium at $18/user/mo | Free forever Personal plan: up to 6 users, unlimited devices, 3 ACL groups, 50 tagged resources | ~$1.5B valuation (Series C) |
| **[Twingate](https://twingate.com)** | Zero Trust Network Access (ZTNA) service replacing legacy IP-based perimeter VPNs with identity-bound, resource-level private IP routing and split-tunnel ACLs. | Teams/Business plan from $5–$10/user/mo | Free forever Starter plan: up to 5 users with core ZTNA features | ~$400M valuation (Series B) |



## 🛠️ Open-Source GitHub Projects

- **[Headscale (`juanfont/headscale`)](https://github.com/juanfont/headscale)** [![GitHub Repo stars](https://img.shields.io/github/stars/juanfont/headscale?style=social&color=white)](https://github.com/juanfont/headscale/stargazers)  
  BSD-3-Clause self-hosted open-source implementation of the Tailscale control server enabling private WireGuard mesh networking with declarative IP/tag-based ACL policies.

- **[NetBird (`netbirdio/netbird`)](https://github.com/netbirdio/netbird)** [![GitHub Repo stars](https://img.shields.io/github/stars/netbirdio/netbird?style=social&color=white)](https://github.com/netbirdio/netbird/stargazers)  
  BSD-3-Clause open-source WireGuard overlay network and Zero Trust access control platform providing peer-to-peer private IPs, granular network ACLs, and SSO/MFA device posture checks.

- **[Cilium (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub Repo stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF graduated eBPF-based Kubernetes networking and security engine enforcing identity- and CIDR/IP-aware `CiliumNetworkPolicy` and `CiliumClusterwideNetworkPolicy` rules in the Linux kernel.

- **[Fail2ban (`fail2ban/fail2ban`)](https://github.com/fail2ban/fail2ban)** [![GitHub Repo stars](https://img.shields.io/github/stars/fail2ban/fail2ban?style=social&color=white)](https://github.com/fail2ban/fail2ban/stargazers)  
  GPL-2.0 battle-tested intrusion prevention daemon scanning authentication/web logs and dynamically updating `iptables`, `nftables`, and `ufw` rules to ban offending IP addresses.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![GitHub Repo stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  MIT-licensed modern collaborative Intrusion Prevention System (IPS) analyzing logs to detect malicious IPs and enforcing real-time bans via bouncers for nftables, Cloudflare, NGINX, Envoy, and Kubernetes.

- **[BunkerWeb (`bunkerity/bunkerweb`)](https://github.com/bunkerity/bunkerweb)** [![GitHub Repo stars](https://img.shields.io/github/stars/bunkerity/bunkerweb?style=social&color=white)](https://github.com/bunkerity/bunkerweb/stargazers)  
  AGPL-3.0 next-generation open-source Web Application Firewall (WAF) and reverse proxy featuring built-in IP/ASN/GeoIP allow/denylists, CrowdSec integration, and automated DNSBL/threat-feed blocking.

- **[ModSecurity (`owasp-modsecurity/ModSecurity`)](https://github.com/owasp-modsecurity/ModSecurity)** [![GitHub Repo stars](https://img.shields.io/github/stars/owasp-modsecurity/ModSecurity?style=social&color=white)](https://github.com/owasp-modsecurity/ModSecurity/stargazers)  
  Apache-2.0 open-source, cross-platform Web Application Firewall (WAF) engine supporting IP/CIDR access rules, GeoIP lookups, and OWASP Core Rule Set (CRS) enforcement.

- **[Firezone (`firezone/firezone`)](https://github.com/firezone/firezone)** [![GitHub Repo stars](https://img.shields.io/github/stars/firezone/firezone?style=social&color=white)](https://github.com/firezone/firezone/stargazers)  
  Apache-2.0 self-hosted Zero Trust Network Access (ZTNA) and WireGuard gateway enforcing identity- and CIDR-based access policies to internal IP subnets and SaaS resources.

- **[OpenZiti (`openziti/ziti`)](https://github.com/openziti/ziti)** [![GitHub Repo stars](https://img.shields.io/github/stars/openziti/ziti?style=social&color=white)](https://github.com/openziti/ziti/stargazers)  
  Apache-2.0 programmable zero-trust overlay network embedding identity-based, dark-IP access control directly into applications without exposing public listening ports.

- **[OWASP Coraza WAF (`corazawaf/coraza`)](https://github.com/corazawaf/coraza)** [![GitHub Repo stars](https://img.shields.io/github/stars/corazawaf/coraza?style=social&color=white)](https://github.com/corazawaf/coraza/stargazers)  
  Apache-2.0 high-performance Go WAF engine compatible with ModSecurity SecLang rules, IP/CIDR blocklists, and native plugins for Envoy, Caddy, Traefik, and HAProxy.

- **[IPsum (`stamparm/ipsum`)](https://github.com/stamparm/ipsum)** [![GitHub Repo stars](https://img.shields.io/github/stars/stamparm/ipsum?style=social&color=white)](https://github.com/stamparm/ipsum/stargazers)  
  MIT-licensed daily-updated threat-intelligence IP blocklist aggregating malicious IPs across 30+ public feeds for automated firewall and WAF denylisting.

- **[FireHOL (`firehol/firehol`)](https://github.com/firehol/firehol)** [![GitHub Repo stars](https://img.shields.io/github/stars/firehol/firehol?style=social&color=white)](https://github.com/firehol/firehol/stargazers)  
  GPL-2.0 stateful Linux firewall and `ipset` manager paired with `update-ipsets` for high-speed kernel-level IP blocklist and GeoIP enforcement.



- **[ModSecurity (`owasp-modsecurity/ModSecurity`)](https://github.com)**  

  Apache-2.0 industry-standard open-source WAF engine supporting `@ipMatch` / `@ipMatchFromFile` CIDR filtering, GeoIP lookups, and OWASP Core Rule Set (CRS) enforcement.



- **[FireHOL & IPSet Blocklists (`firehol/blocklist-ipsets`)](https://github.com)**  

  GPL-2.0 stateful Linux firewall builder and continuously updated aggregator of high-confidence cybercrime, botnet, and malicious IP blocklists optimized for kernel `ipset`/`nftables`.



- **[IPsum (`stamparm/ipsum`)](https://github.com)**  

  MIT-licensed daily threat intelligence feed aggregating 30+ public IP blacklists into scored, deduplicated malicious IP lists ready for firewall and WAF ingestion.



- **[OPNsense (`opnsense/core`) & pfSense CE (`pfsense/pfsense`)](https://github.com)**  

  BSD-licensed open-source enterprise firewall and routing platforms supporting stateful packet inspection, GeoIP aliases, pfBlockerNG/URL-table IP feeds, and WireGuard/IPsec VPNs.



- **[OpenZiti (`openziti/ziti`)](https://github.com)**  

  Apache-2.0 programmable zero-trust overlay network eliminating inbound public IP exposure entirely via dark-network mTLS identity routing and fine-grained service policies.



- **[Envoy Proxy (`envoyproxy/envoy`)](https://github.com)**  

  CNCF graduated Layer 7/4 edge proxy featuring built-in Network & HTTP RBAC filters (`ip_filters`), External Authorization (`ext_authz`), and dynamic xDS IP allowlist updates.



- **[Traefik Proxy (`traefik/traefik`)](https://github.com)**  

  MIT-licensed cloud-native reverse proxy and Kubernetes Ingress controller providing native `IPAllowList` middleware, GeoIP plugins, and CrowdSec bouncer integration.



- **[NGINX (`nginx/nginx`) & OpenResty (`openresty/openresty`)](https://github.com)**  

  BSD-2-Clause high-concurrency reverse proxy supporting `ngx_http_access_module` CIDR allow/deny rules, `ngx_http_geoip2_module` country/ASN blocking, and Lua dynamic IP blacklists.



- **[XDP-Firewall & eBPF-Firewall (`gamemann/XDP-Firewall`)](https://github.com)**  

  GPL-3.0 ultra-fast Linux XDP (eXpress Data Path) packet-dropping firewall filtering malicious source IPs and CIDR ranges at line rate before reaching the kernel network stack.



### Additional Strong Open-Source Options



- **[UFW (`ufw`) & Firewalld (`firewalld/firewalld`)](https://github.com)** for user-friendly Linux host firewall frontends managing `nftables`/`iptables` IP sets, zones, and CIDR rules.

- **[Calico (`projectcalico/calico`)](https://github.com)** for an Apache-2.0 Kubernetes CNI and network security engine enforcing `GlobalNetworkPolicy` IP/CIDR ingress and egress rules.

- **[go-geoip / MaxMind GeoLite2 Tools (`oschwald/geoip2-golang`)](https://github.com)** for fast in-memory country, city, and ASN IP lookups embedded into custom Go, Rust, and Python gateways.

- **[Reaction (`ppom/reaction`)](https://github.com)** for a modern GPL-3.0 Rust daemon matching log streams with regexes to execute instant `nftables`/`iptables` IP bans and unbans.

- **[WireGuard (`WireGuard/wireguard-linux`)](https://github.com)** for the fast, modern Linux kernel cryptographic VPN protocol binding peer public keys strictly to `AllowedIPs` CIDR ranges.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-IP-Based-Access-Control&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-IP-Based-Access-Control&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IP-Based-Access-Control&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IP-Based-Access-Control&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-IP-Based-Access-Control**! 🙏 If you find this curated list helpful, please consider **starring ⭐**, **forking 🍴**, and **sharing 📢** this repository with your network.

☕ You can also support the maintainer by buying a coffee via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).
