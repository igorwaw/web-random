---
title: "systemd beyond service files - timers, sandboxing and journald"
date: 2026-11-30T16:50:00
draft: true
tags:
  - linux
  - security
---

Most people know systemd as "that thing that starts services". Fair, but it stops the services from eating the rest of the system too. The unit file sandboxing directives (ProtectSystem, PrivateTmp, CapabilityBoundingSet and friends), timer units that quietly replaced cron, and journald's structured logs are all part of the same toolkit. Here is what I actually use on my own machines, and what I keep saying I will configure properly one day.

## Notes

- timers vs cron: OnCalendar, Persistent=true, RandomizedDelaySec
- hardening an existing service step by step, `systemd-analyze security`
- socket activation and its practical uses
- journald: structured fields, journalctl queries, persistence, log rotation
- drop-in overrides (`systemctl edit`) instead of editing vendor units
- user units vs system units, lingering

Links to: [compiling-linux-kernel](../compiling-linux-kernel/), [disk-encryption](../disk-encryption/)
