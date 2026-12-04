---
title: "Namespaces and cgroups - what containers actually are"
date: 2026-11-30T16:50:00
draft: true
tags:
  - linux
  - containers
---

Podman and Docker make containers feel like a special kind of virtual machine, but there is no VM under there. A container is just an ordinary Linux process with two tricks applied: namespaces, which hide the rest of the system from it, and cgroups, which limit what it can consume. Both are kernel features you can use directly, no container engine required. Let's take a hello-world container apart and see which kernel primitives are doing the work.

## Notes

- `unshare`, `nsenter`, `clone()` flags - build up a container by hand
- PID, mount, network, UTS, IPC, user namespaces - what each one hides
- cgroup v2: controllers, `systemd-cgls`, resource limits
- how Podman/Docker map onto this (runc, crun)
- user namespaces and rootless containers - why Podman makes this easier
- what namespaces do NOT isolate (kernel, sysctls, `/proc/sys`, security modules)

Links to: [from-docker-to-podman](../from-docker-to-podman/), [ebpf](../ebpf/)
