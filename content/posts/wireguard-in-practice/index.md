---
title: "WireGuard in practice - and when OpenVPN still wins"
date: 2026-11-30T16:50:00
draft: true
tags:
  - networking
  - security
---

WireGuard is about four thousand lines of kernel code, roams between networks without dropping a connection, and connects in under a second. It replaced OpenVPN on most of my machines years ago. Not all of them, though - there are a few cases where the old, slow, certificate-wielding beast still earns its place. This post is what I learned running both, including the configuration details nobody mentions until 2am.

## Notes

- key management: wg-quick, private keys per device, no certificates to expire
- roaming: how WireGuard finds you behind NAT (and the NAT-PMP connection - see [nat-traversal](../nat-traversal/))
- AllowedEntries is the ACL: routing and firewall in one setting
- persistent keepalive, MTU quirks, IPv6 in the tunnel
- where OpenVPN still wins: TCP fallback on hostile networks, per-user certificates, revocation, client support on locked-down corporate machines
- alternatives worth a mention: Tailscale/headscale for the management layer

Links to: [nat-traversal](../nat-traversal/), [disk-encryption](../disk-encryption/)
