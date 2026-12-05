---
title: "A firmware patch is only the start: the PXE deployment gap"
description: "An EDK II network-boot vulnerability shows why an upstream fix and a protected server are different milestones."
pubDate: 2026-12-06
tags: [security, firmware, linux, infrastructure]
---

A server can be exposed to a network packet before Linux has started. That makes the response to a firmware vulnerability quite different from updating a package and restarting a service.

Anthropic's [account of CVE-2026-97631](https://www.anthropic.com/research/server-firmware-vulnerability) describes a memory corruption flaw in the EDK II PXE network-boot driver. The team says it used an unreleased research model to find the bug, reproduced code execution in a controlled test harness, and worked with maintainers on a fix. Google independently discovered the same issue, according to Anthropic. The affected code dates to 2008; a refined fix was merged into the upstream reference code on October 15, 2026.

For an operator, the useful question is which machines actually run that code while booting, and whether the firmware image on each one contains the fix.

## Where the packet lands

PXE lets firmware fetch a boot program over the network, commonly for provisioning and recovery. In this case the vulnerable path handles ICMP errors during a network boot, before the operating system loads. Anthropic says exposure begins after the firmware obtains an address and lasts until the boot program stops using PXE, usually seconds to minutes. A machine that boots exclusively from local disk is outside the described attack path.

The driver copies incoming ICMP error data into a 504-byte field. Anthropic describes two errors in the fragment-copy loop: when the accumulated length crosses the field's limit, the loop calculates the copy length incorrectly; after each fragment, it advances the destination by the running total instead of the length just copied. Either error can write beyond the field. The patch limits the copy to the remaining space and advances by the amount copied.

An attacker needs network reachability to the booting machine at the right time. Anthropic identifies a compromised machine on the same provisioning segment as a realistic position; ICMP errors can also be routed if that network is reachable from elsewhere. The company says a denial of boot needs reach and timing, while code execution also needs an attack tailored to the firmware build. OVMF virtual machines using network boot can be exposed through their virtual network too.

## The upstream fix is not your BIOS update

EDK II is reference code. A server vendor's release can pass through silicon packages, BIOS vendors and device-specific integration before it becomes an image for a particular model. Each downstream party has to identify affected versions and test its own build. Anthropic expects rollout to take months; that is its estimate, not a confirmed release date for every device.

An upstream commit is therefore a starting point for inventory, not evidence that a particular machine is patched. Keep the server model, installed firmware version, vendor advisory and fixed version together in the same tracking record. A vulnerability scanner that sees only the host OS may have no answer for this firmware path.

While waiting for a vendor update, check whether network boot is needed in normal operation. Where it isn't, disable it in firmware, after checking the recovery procedure. Where provisioning depends on PXE, isolate the provisioning network and restrict who can reach machines during boot. Include virtual provisioning networks and OVMF images in the review; a VM is not automatically outside the affected path.

The temporary controls have tradeoffs. Disabling PXE can break unattended rebuilds, and network isolation needs to preserve access to the provisioning services the fleet actually uses. Test the revised boot and recovery path before relying on it, then track the vendor-specific update through installation and reboot.
