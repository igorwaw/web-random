---
title: "Immutable distros - can a homelab live on them?"
date: 2026-11-30T16:50:00
draft: true
tags:
  - linux
  - testing
---

Fedora Silverblue, openSUSE MicroOS, NixOS - the immutable/declarative distros keep promising the same thing: a system you cannot accidentally break and can always roll back. For a desktop that sounds appealing. But my machines are a homelab first: they compile kernels, run odd daemons, and get poked at. This post is about whether the reproducibility trade-off is worth it on machines that exist to be taken apart.

## What "immutable" actually means

The label covers two different ideas that often get mixed up:

- **Immutability** - the root filesystem is read-only, or at least treated as an artefact rather than something you edit. Changes happen by installing a new version of the whole image, not by modifying files in place.
- **Declarativity** - the entire system state is described by a file, and applying it is an operation the package manager performs, not something you do by hand.

Fedora Silverblue and openSUSE MicroOS are primarily the first kind. Silverblue is an OSTree-based image of Fedora Workstation: the root is a read-only deployment, you boot into a new one atomically, and older ones stay bootable in the GRUB menu. MicroOS applies the same idea with btrfs snapshots and `transactional-update` - changes are made to a snapshot which only becomes the running system after a reboot. Vanilla OS, SteamOS and a few others are variations on these themes. Both are pleasant if your workflow fits, and both push everything that doesn't fit into containers or flatpaks.

NixOS is primarily the second kind, and it doesn't really have an immutable root at all. It's immutable in effect: `/nix/store` is read-only and every file there is content-addressed and never modified, but the rest of the filesystem is normal. The system is immutable because nothing else *has* anything to change. Since the declaration is what I find interesting - and what a homelab either loves or hates - this post is mostly about NixOS.

## NixOS in a nutshell

In NixOS, every package lives in `/nix/store`, under a path that contains a cryptographic hash of all its inputs:

```
/nix/store/x2j3...-bash-5.2.37/
```

Two packages with different versions, build flags or dependencies get different hashes, so they coexist without conflict. Nothing is ever upgraded in place - a new version is a new path, and the old one stays until garbage collection. What the system *is* at any moment is just a set of symlinks: `/run/current-system` points to the system configuration, the bootloader menu has one entry per generation, and switching versions means flipping the symlinks and re-running the activation scripts.

The whole system - packages, services, users, firewall rules, bootloader, the works - is described by a configuration file:

```nix
{ config, pkgs, ... }:
{
  boot.loader.systemd-boot.enable = true;
  networking.hostName = "lab1";

  services.nginx = {
    enable = true;
    virtualHosts."lab1.local".root = "/var/www";
  };

  environment.systemPackages = with pkgs; [ git vim ];
}
```

Apply it with `nixos-rebuild switch`, and the machine converges to exactly that state. `nixos-rebuild test` applies it without adding a boot entry, and `nixos-rebuild build-vm` will even spin the configuration up as a QEMU VM for testing before it touches the real machine. That last one is genuinely useful for a homelab: you can test a daemonic new service definition without risking the host.

## Configuration as code - and fighting the language

The promise is seductive: the entire machine in one file, versionable in git, copyable to the next machine. When it works, it's the closest thing to infrastructure-as-code that a personal computer can have. I can delete a VM I've grown tired of, and six months later rebuild it byte-identically from the same config.

Then you fight the language. The Nix language is functional and lazy, and it has two properties that make it hostile to newcomers:

- **There are no variables, only bindings.** You can't mutate anything; you compose sets (called "attrsets") with functions. Coming from shell scripts or YAML, the learning curve is a cliff.
- **Error messages historically showed you a dozen stack frames deep in the middle of nixpkgs** and told you that a set was "called with unexpected argument" without saying whose fault it was. Newer versions are much better - the recent Nix releases finally point at the actual line of *your* file that caused the problem - but for years the standard debugging method was asking a search engine, which usually meant finding the answer on a forum for a Nix version from 2019 that no longer applies.

And the documentation is scattered between the manual, the wiki, the option search, and `configuration.nix` examples in other people's dotfiles repos. The **option search** (at search.nixos.org) is genuinely good - it's how I actually learn every option. The rest you piece together.

The other long-running fight is within the ecosystem itself: **channels vs flakes**. Channels are the old way - a versioned snapshot of nixpkgs that everyone's system pulls from. Flakes are the new way - your configuration declares its dependencies, including exact nixpkgs revisions, in a lock file, like any modern package manager. Flakes are still officially "experimental", have been for years, and half the tutorials assume them while the other half assumes they don't exist. If you're starting today: use flakes, accept that the word "experimental" will still be there when you finish reading this.

## Rollback in practice

This is where immutability earns its keep, and where the fine print matters.

What rollback covers: **package and configuration changes, cleanly.** Every `nixos-rebuild` creates a generation. If the new state is broken, boot the previous entry from the bootloader menu, or `nixos-rebuild switch --rollback` without rebooting. Because nothing was modified in place, the old generation is complete and intact - not a diff, not a backup, the actual previous system. In twenty years of Linux administration I have never had a package manager rollback that I trusted as much as this one.

What rollback does not cover, and this is the fine print:

- **State.** Databases, home directories, `/var/lib` contents, TLS keys, DHCP leases. Roll back the system generation and your PostgreSQL data stays exactly as the new version left it. If the "new" service migrated its data format, rolling back the binary doesn't roll back the data. This is the same in every distro, of course - it's just that the rollback button makes you forget it.
- **Firmware.** An SSD or UEFI update through fwupd is not part of any generation (see my [firmware updates post](../firmware-updates-linux/)).
- **The disk layout, the bootloader itself,** and anything else that happens outside the store.
- **Secrets** if you manage them outside the config - which you should, since a `configuration.nix` with a password in it is a `configuration.nix` you can't put in git, which defeats the whole point.

So: rollback recovers from *my* mistakes, which is what I mostly need it for. It does not recover from a compromised system, and pretending otherwise is the usual marketing overreach.

## Where my workflow fits

My machines compile kernels, run out-of-tree modules, and collect software I've built by hand. How does that survive?

**Custom kernels.** Better than expected, which surprised me. NixOS ships several kernel flavours, and switching is one line plus a rebuild:

```nix
boot.kernelPackages = pkgs.linuxPackages_latest;
```

Building a truly custom kernel is also declarative - you can override the config:

```nix
boot.kernelPackages = pkgs.linuxPackagesFor (pkgs.linux_latest.override {
  ignoreConfigErrors = true;
  structuredExtraConfig = with lib.kernel; {
    LOCALVERSION = freeform "-lab";
    DEBUG_INFO = yes;
  };
});
```

This is the education-friendly kernel experiment from my [kernel post](../compiling-linux-kernel/) reduced to a rebuild command, and the resulting kernel is reproducible in the same sense (and with the same caveats) as everything else in Nix - see the [reproducible builds post](../reproducible-builds/). The catch: it's all-or-nothing. On a traditional distro you can copy a hand-built kernel into `/boot` and point the bootloader at it as a temporary experiment, completely outside the package system. On NixOS, going outside the store is possible but everything resists it, and a kernel that isn't in a generation won't survive a rebuild.

**Kernel modules.** Out-of-tree modules have to be built against the exact kernel Nix is using, which means wrapping them in a Nix derivation - even for something simple like a vendor's driver tarball. `boot.extraModulePackages` is the mechanism, and once the module is packaged, it's declarative and survives rebuilds. But the first time you package one, you're writing Nix for an hour to load a driver you could have `make && make install`-ed in five minutes. DKMS-style automatic rebuilding does not exist in the same convenient form.

**`/usr/local` habits.** There is no `/usr/local` worth using - it's not in any generation, not versioned, and lost on rebuilds. Everything goes through the store: something packaged in nixpkgs, something you package yourself in a derivation, or something you run ad-hoc in `nix-shell`. For prebuilt binaries from vendors (the ones that expect a normal FHS layout and hardcode `/lib/ld-linux.so`), `buildFHSEnv` builds you a fake FHS environment around them, which is the sanctioned escape hatch. It works, but it's the point where I notice how much of my "temporary" software has quietly become permanent.

**Poking at things.** This is NixOS's genuine weakness. On a traditional distro, poking means editing a file, restarting a service, observing, reverting. On NixOS, every poke is a rebuild, and the temptation is to poke imperatively - `nix profile install`, editing a generated file in `/etc` - and now your system diverges from its config and the declarative promise quietly dies. The tooling warns you about this divergence. The tooling is right. But if your machine exists to be taken apart, some friction with that mission is real.

## Verdict so far

Not a verdict, since I'm still living with it, but the current split:

| Machine | Would I switch it? | Why |
| --- | --- | --- |
| Servers (daemons, no surprises) | Already done | Declarative config, testable with `build-vm`, rollback. The homelab's best fit. |
| Test VMs | Yes, worth it | Throwaway, reproducible, rebuildable from one file. |
| Daily driver laptop | Half | Fine for daily work, annoying for the kernel and module experiments. |
| The machine that compiles kernels | No | The friction is exactly where I spend my time. |

The honest summary: NixOS is excellent at everything you planned and awkward at everything you didn't. For the machines whose job is to run services, planned is most of what they do, and I'd never go back. For the machines whose job is to be taken apart, the immutability keeps getting in the way of the taking apart. Which is, I suppose, the point - I just haven't decided yet whether that's the good kind of point.
