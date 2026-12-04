---
title: "Firmware updates on Linux - fwupd and why it's still a mess"
date: 2026-11-30T16:50:00
draft: true
tags:
  - linux
  - security
  - windows
---

Your CPU has a microcode update pending. Your SSD has a firmware fix for a data-corruption bug. Your laptop's UEFI patches a vulnerability you read about in the news. Getting these installed on Linux has improved enormously since the days of bootable DOS utilities on CD images, and yet it is still the least trustworthy part of system maintenance. A tour of fwupd, LVFS, microcode and the mess in between.

## The problem in one sentence

Everything in your computer runs firmware, and on Linux there has never been one place where you can see what's installed, what's outdated and what a failed update will do to you. Package managers solved this for software decades ago. For firmware, we've only had a partial answer since 2015, and it covers maybe half the devices you own.

## fwupd and LVFS

**fwupd** is a daemon, originally written by Richard Hughes at Red Hat, that talks to your devices, checks for firmware updates and installs them. **LVFS** (Linux Vendor Firmware Service) is the other half: a web service where vendors upload their firmware releases, together with metadata and signatures. fwupd asks LVFS what's new for the hardware it sees, downloads the update, verifies the signature and deploys it.

The interesting part is that LVFS is voluntary. Nobody forces a vendor to participate. They upload a release, sign it with a key they've registered, and from that moment every Linux user with that device can update it with a single command. It's a rare example of vendors actually cooperating on a Linux-facing service.

Who participates, roughly:

- **Dell** - the earliest big supporter, laptops and desktops.
- **Lenovo** - most ThinkPads and quite a lot else.
- **HP** - joined later than the other two, but their business laptops are covered now.
- **Framework, System76, Star Labs, Tuxedo** - the Linux-first vendors, obviously.
- **Valve** - the Steam Deck updates itself this way.
- **Logitech** - mice, keyboards, docks. A surprise, but a welcome one.
- **Intel** - some SSDs and network cards.

Who doesn't:

- **Most motherboard makers.** ASUS, MSI and Gigabyte publish BIOS updates on their websites and expect you to flash them from their own tools. A few boards got capsule files, but it's the exception.
- **GPU vendors.** vBIOS updates for graphics cards are not a thing here at all.
- **Most storage vendors.** Samsung, Seagate and WD ship their own tools. More on that below.
- **A lot of cheap hardware** - routers, webcams, whatever else - which never had a firmware update story on any platform.

So the first check is always: is my hardware even covered? Sometimes it is, sometimes there's a vendor utility that only exists for Windows, and sometimes there's nothing at all and the device just stays on the firmware it shipped with.

## fwupdmgr in practice

The basics:

```bash
fwupdmgr refresh        # download updated metadata from LVFS
fwupdmgr get-devices    # list everything fwupd can see
fwupdmgr get-updates    # what's pending
fwupdmgr update         # install
```

`get-devices` is worth running on any machine you're curious about. It shows internal devices you didn't know had firmware: the TPM, the SSD, the embedded controller, the Thunderbolt controller, the UEFI itself, each with its current version.

A few things fwupd checks before it will flash anything, which is the part I genuinely appreciate:

- **Checksums and signatures.** The release has to match what LVFS signed. No signature, no update.
- **Power.** Updates that reboot into firmware mode need the machine on AC power, and laptop batteries above a threshold (usually 25-30%). Flashing firmware at 3% battery is a classic way to get a brick.
- **Downgrade protection.** Most firmware refuses to go backwards, and fwupd respects that by default. You can often force it, but the firmware itself gets the final say.

For devices that can't be updated while running - UEFI, some embedded controllers - fwupd queues the update and asks for a reboot. The capsule is staged, the machine reboots into a special firmware update mode, applies it, and boots back. If everything goes well you notice nothing except a longer boot and a new version in `fwupdmgr get-history`.

## UEFI capsule updates and ESRT

The mechanism underneath is part of the UEFI specification: the OS builds a *capsule* (a signed firmware image in a defined format), hands it to the firmware with the `UpdateCapsule` runtime service, and sets a flag so the firmware knows to process it after the next reboot. On a normal machine this happens through the same path Windows uses, which is worth repeating: it's a standard, not a Linux special case.

The firmware publishes what it supports through **ESRT** (EFI System Resource Table), visible on Linux at `/sys/firmware/efi/esrt/entries/entry*/`. Each entry has the firmware type, the vendor's GUID, the current version and the status of the last update attempt. When fwupd says "this device is updatable", that's ultimately where the information comes from.

### What happens on a failed flash

This is the part nobody likes talking about. A failed UEFI capsule update usually just leaves the old firmware running, and ESRT's `last_attempt_status` says so. But flash failures deeper in the process - power loss during the actual write, a corrupted image that passes signature checks - can leave the machine unbootable.

Your escape hatches, in order of comfort:

- **BIOS recovery mode.** Many laptops and some boards can reflash from a USB stick with a special key combination. Check whether yours has one *before* you need it.
- **Dual BIOS.** A few boards keep a backup chip. Common on server and enthusiast hardware, rare elsewhere.
- **An SPI programmer.** A CH341A dongle and a SOIC-8 clip can reflash the chip in place. It has saved me once, on a board whose vendor never provided a recovery image. It's fiddly, it requires opening the machine, and it's the reason I keep one in a drawer.

If a vendor doesn't offer any of the above and you can't accept the risk, that's a valid reason not to update. Which is, of course, exactly how you end up with firmware that has known vulnerabilities. There's no good answer.

## CPU microcode

Your CPU runs most of its instructions from silicon, but some are patchable through *microcode*: small sequences that replace buggy or insecure behaviour of certain instructions. Microcode updates have been in the news every few years since Spectre and Meltdown, because most of the mitigations shipped that way.

Two things people get wrong about microcode:

**It's volatile.** The CPU forgets it on every reboot. The update is applied again at each boot, from a copy shipped in software. An update via the BIOS makes it permanent, but CPU vendors release microcode far more often than board vendors update the BIOS files.

**The delivery path matters.** Linux can load it two ways:

- *Early loading* - the microcode blob is included in the initramfs and applied before anything else starts. This is what distributions do: Debian has `intel-microcode` and `amd64-microcode` packages, and the boot process sorts the rest out.
- *Late loading* - applied on a running system by writing to the `microcode` module's control file. It exists mostly because it's useful for debugging, and it has caused real problems: mitigations applied late left windows where the vulnerable behaviour was active, and the whole thing is deprecated and gated off in recent kernels. If you find an old guide telling you to `echo 1 > /sys/devices/system/cpu/microcode/reload`, don't.

Practically: install the distro package, keep it updated, and check what's running with:

```bash
grep microcode /proc/cpuinfo
```

and compare it with the version in the package changelog. If your board vendor eventually ships the same microcode in a BIOS update, nothing changes for you - the early loader just has nothing to do that boot.

## SSD and HDD vendor firmware

Storage is where the LVFS coverage thins out. Enterprise drives often have vendor tools for Linux, but consumer SSDs mostly don't. fwupd supports a handful of devices, and the rest is the old world:

- **Samsung** - Magician, Windows only. Firmware updates come as a bootable ISO image, a solution that predates fwupd by two decades.
- **Seagate** - SeaTools, also Windows, also bootable images.
- **WD** - Dashboard, Windows. Some firmware is only distributed as a fix for a specific vulnerability, with a press release as documentation.

There is `hdparm --fwdownload`, which can send a firmware image straight to a SATA drive from Linux. It works, occasionally, and I would only use it as a last resort with the correct vendor image, a verified checksum and a fresh backup. The failure mode is a drive that no longer identifies itself, and a drive you can't identify is a drive you can't read.

The uncomfortable summary: for most consumer storage, the safe path to a firmware update runs through a Windows machine (or a bootable image, which amounts to the same thing), even in 2026.

## Where Secure Boot fits in

Two connections to my [Secure Boot post](../secure-boot-broken/):

First, the trust chain. The UEFI capsule fwupd deploys on a Secure Boot system has to be verifiable by the firmware. fwupd's own EFI binary is signed through the shim, so it can stage updates without you disabling anything - one of the quieter successes of the whole shim story.

Second, the **DBX updates** - the revocation list of bootloaders that are no longer trusted, the one Microsoft keeps forgetting to extend - are distributed as firmware updates through fwupd as well. `fwupdmgr get-updates` on a machine with an old DBX will show it. And because the update changes what the firmware measures, it lands in PCR 7, which is exactly why a firmware update can trigger the BitLocker or LUKS recovery prompt I described in the [TPM post](../tpm-in-practice/). Not a bug, working as designed, but very confusing if you don't know the chain.

This is also the single strongest argument for fwupd existing: if firmware updates are awkward, people don't install them, and an unrevoked shim from 2016 keeps booting malware on a machine whose owner thinks they're safe because they run Linux.

## And Windows?

The honest comparison. Windows gets firmware through Windows Update for a large share of the market - Microsoft and the big vendors ship capsules through the same UEFI mechanism, wrapped in driver updates. On top of that sit the vendor utilities: Lenovo Vantage, Dell Command Update, HP Support Assistant. And for storage, the Samsungs and Seagates of this world still only support Windows.

So on breadth, Windows is ahead. It covers more devices, and for consumer SSDs it's sometimes the only supported path.

But I still prefer the Linux way, for three reasons:

- **Transparency.** fwupd tells me what it will flash, what it verifies and what failed. The vendor utilities are black boxes with a UI.
- **Scripting.** `fwupdmgr update` can run unattended in a maintenance window. Trying to automate Vantage across a fleet is a special kind of punishment (I've done it).
- **One place.** Updates for the SSD, the dock, the mouse and the UEFI arrive through one command. On Windows that's four different applications, each with its own update schedule and notification behaviour.

The mess, then, is not really fwupd's fault. The tooling is good and the standard underneath is sane. The mess is that firmware distribution in 2026 still depends on individual vendors deciding it's worth their time, and the devices that most need updates - storage, motherboards, GPUs - are the ones least likely to get them. Until that changes, my firmware update routine stays what it is: fwupd first, vendor tool second, and a mental note of which devices are simply on their own.
