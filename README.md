# Awesome-IP-Based-Access-Control

# Awesome-IP-Based-Access-Control

# Top IP-Based Access Control Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on IP Allowlisting/Denylisting, GeoIP Blocking, Threat-Intelligence Blocklists, Kernel eBPF/nftables Firewalls & Zero-Trust Overlay ACLs*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / enterprise network appliances** and **open-source projects** for **IP-Based Access Control**. These systems enforce network- and application-layer IP allowlists, denylists, CIDR range rules, ASN/GeoIP restrictions, automated brute-force IP bans, threat-intelligence blocklist feeds, and cryptographic WireGuard/overlay IP ACLs across edge proxies, Kubernetes clusters, Linux servers, and private corporate networks.

**Examples** include Cloudflare IP Access Rules, AWS WAF, Imperva, Fastly, Akamai, Palo Alto Networks, Fortinet FortiGate, Cisco Secure Firewall, Tailscale, and Twingate (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for collaborative IPS and dynamic IP blocklist engines (`CrowdSec`, `Fail2ban`, `IPsum`, `FireHOL`), kernel-level eBPF/XDP and nftables firewalls (`Cilium`, `iptables`/`nftables`, `UFW`, `Firewalld`), reverse-proxy and WAF IP ACL layers (`BunkerWeb`, `Coraza WAF`, `ModSecurity`, `Traefik`, `Envoy`, `NGINX`), and self-hosted zero-trust overlay ACL networks (`Headscale`, `NetBird`, `Firezone`, `OpenZiti`) — ideal for network security engineers, SecOps teams, SREs, and Linux/Kubernetes administrators.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare IP Access Rules & WAF](https://cloudflare.com)**  
  Edge network security service enforcing global IP, CIDR, ASN, and country-level allow/block/challenge rules with automated threat-intelligence IP reputation lists.

- **[AWS WAF (IP Sets & Managed Rules)](https://amazon.com)**  
  Managed web application firewall filtering HTTP(S) traffic at CloudFront, ALB, and API Gateway using dynamic IPv4/IPv6 IP sets, Geo-match rules, and Amazon IP reputation lists.

- **[Imperva Cloud WAF & Network Firewall](https://imperva.com)**  
  Enterprise edge security platform providing granular IP/ASN access policies, automated bot/DDoS IP mitigation, and threat-intelligence feed enforcement.

- **[Fastly Next-Gen WAF (Signal Sciences)](https://fastly.com)**  
  Edge cloud security platform enforcing real-time IP allowlists, virtual patching, rate-based IP blocking, and network-level access controls across global POPs.

- **[Akamai App & API Protector (Kona Site Defender)](https://akamai.com)**  
  Carrier-grade edge WAF and network access control suite enforcing IP/Geo-blocking, client reputation scoring, and DDoS mitigation at internet scale.

- **[Palo Alto Networks (PAN-OS / Prisma Access)](https://paloaltonetworks.com)**  
  Next-generation firewall and SASE platform enforcing dynamic External Dynamic Lists (EDLs), IP/GeoIP security policies, and Zero Trust Network Access (ZTNA).

- **[Fortinet FortiGate & FortiWeb](https://fortinet.com)**  
  Enterprise network firewall and WAF solution supporting automated IP threat feeds, GeoIP blocking, virtual IPs, and granular zone-based CIDR access control lists.

- **[Cisco Secure Firewall & Umbrella](https://cisco.com)**  
  Enterprise firewall and cloud security platform enforcing Talos threat-intelligence IP blocklists, network segmentation ACLs, and secure remote access policies.

- **[Tailscale](https://tailscale.com)**  
  Zero-config WireGuard mesh VPN assigning stable cryptographic Tailscale IPs (`100.x.y.z`) governed by declarative JSON/HuJSON Access Control Lists (ACLs) and posture checks.

- **[Twingate](https://twingate.com)**  
  Zero Trust Network Access (ZTNA) service replacing legacy IP-based perimeter VPNs with identity-bound, resource-level private IP routing and split-tunnel ACLs.

## Open-Source GitHub Projects

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com)**  
  MIT-licensed modern collaborative Intrusion Prevention System (IPS) analyzing logs to detect malicious IPs and enforcing real-time bans via bouncers for nftables, Cloudflare, NGINX, Envoy, and Kubernetes.

- **[Fail2ban (`fail2ban/fail2ban`)](https://github.com)**  
  GPL-2.0 battle-tested intrusion prevention daemon scanning authentication/web logs and dynamically updating `iptables`, `nftables`, and `ufw` rules to ban offending IP addresses.

- **[Cilium (`cilium/cilium`)](https://github.com)**  
  CNCF graduated eBPF-based Kubernetes networking and security engine enforcing identity- and CIDR/IP-aware `CiliumNetworkPolicy` and `CiliumClusterwideNetworkPolicy` rules in the Linux kernel.

- **[Headscale (`juanfont/headscale`)](https://github.com)**  
  BSD-3-Clause self-hosted open-source implementation of the Tailscale control server enabling private WireGuard mesh networking with declarative IP/tag-based ACL policies.

- **[NetBird (`netbirdio/netbird`)](https://github.com)**  
  BSD-3-Clause open-source WireGuard overlay network and Zero Trust access control platform providing peer-to-peer private IPs, granular network ACLs, and SSO/MFA device posture checks.

- **[Firezone (`firezone/firezone`)](https://github.com)**  
  Apache-2.0 self-hosted Zero Trust Network Access (ZTNA) and WireGuard gateway enforcing identity- and CIDR-based access policies to internal IP subnets and SaaS resources.

- **[BunkerWeb (`bunkerity/bunkerweb`)](https://github.com)**  
  AGPL-3.0 next-generation open-source Web Application Firewall (WAF) and reverse proxy featuring built-in IP/ASN/GeoIP allow/denylists, CrowdSec integration, and automated DNSBL/threat-feed blocking.

- **[OWASP Coraza WAF (`corazawaf/coraza`)](https://github.com)**  
  Apache-2.0 high-performance Go WAF engine compatible with ModSecurity SecLang rules, IP/CIDR blocklists, and native plugins for Envoy, Caddy, Traefik, and HAProxy.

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
