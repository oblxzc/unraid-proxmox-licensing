# Unraid vs Proxmox: which should run your home server, what the license costs after year one, and when the $49 Starter tier is enough (all three plans compared)

Unraid is the right buy when the machine is mostly storage and Docker apps, and you want it serving files tonight on the drives you already own. Proxmox VE is the right buy when the machine is mostly virtual machines, when a second node is plausible within a year, or when the software budget is exactly zero and you're comfortable in a Linux shell. The rest of this page is about where that line actually sits, and what each side costs once year one is behind you.

> **Most single-box home servers should buy Unraid Starter: $49 once, up to 6 attached storage devices including parity, one year of OS updates included.** Step up to Unleashed at $109 only when you're past six drives, and to Lifetime at $249 only if you expect to want updates past year five. 👉 [See the three Unraid tiers and current prices](https://unraid.net/pricing?via=a68991)

## Unraid's three licenses, and which one most people should pick

Unraid sells one product in three tiers. All three are perpetual, all three run the full feature set (parity array, ZFS/Btrfs/XFS pools, Docker with the Community Apps catalog, KVM virtual machines, SMB/NFS shares), and the only differences are how many drives the license allows and how long new versions keep arriving.

| Plan | Storage devices | Updates included | Price (one-time, USD) | Buy |
| --- | --- | --- | --- | --- |
| Starter | Up to 6 attached storage devices, parity included | 1 year, then optional $36/year | $49 | [Get Starter](https://unraid.net/pricing?via=a68991) |
| Unleashed | Unlimited attached devices; parity array caps at 30 drives (28 data + 2 parity) | 1 year, then optional $36/year | $109 | [Get Unleashed](https://unraid.net/pricing?via=a68991) |
| Lifetime | Unlimited attached devices; same 30-drive array cap | Forever | $249 | [Get Lifetime](https://unraid.net/pricing?via=a68991) |

Prices are the USD figures on Unraid's pricing page as of December 2026. There is no free tier; the way in is a 30-day trial that can be extended twice by 15 days, so up to 60 days of full functionality before you pay anything.

Two details in that table matter more than the headline numbers.

**The Starter cap counts parity.** Six devices means five data drives plus one parity drive, or four data plus two parity. If you're planning a build with six data disks, you're already past Starter and into Unleashed.

**"Unlimited devices" has a ceiling where it counts.** Unleashed and Lifetime remove the license limit on attached storage, but the classic parity array itself tops out at 30 drives (28 data plus 2 parity). Extra disks beyond that go into named pools or the unassigned-devices plugin rather than the array. For a home box this is academic; for a 40-bay chassis it isn't.

## Unraid or Proxmox: what each one actually is

Proxmox VE 9.2 is a hypervisor on a Debian 13 base: KVM virtual machines, LXC containers, a web UI, a REST API, ZFS and Ceph for storage, and clustering with high availability and live migration. Unraid 7.4.1 is a NAS operating system that boots into RAM, assembles your disks into a parity-protected array, and layers Docker and KVM virtual machines on top.

The design centers explain the rest of this comparison. Proxmox expects you to decide what storage sits underneath it. Unraid expects your storage to be the interesting part and everything else to be an app you install from a search box.

Both ship more than the summaries suggest. Proxmox's clustering is free and included, with quorum-based HA and, since 9.2, dynamic load balancing that live-migrates guests to even out a cluster. Unraid has had native ZFS pools since 7.0 (January 2025), along with VM snapshots and clones, and it dropped the USB-stick requirement in 7.3 (May 2026) with internal boot and TPM-based licensing.

## Storage is where the decision gets made

If your drives are a collection of different sizes bought over several years, Unraid is the only one of the two that uses all of it. A 12TB, an 8TB and two old 4TBs go into one array as long as the parity drive is the largest disk, and every terabyte counts.

Proxmox pushes you toward ZFS, and ZFS is the better-engineered storage layer: block-level checksums, instant snapshots, send/receive replication, and striped reads that Unraid's array can't match. The cost is planning. A RAIDZ vdev treats mismatched members as the smallest disk and wastes the difference. OpenZFS 2.3 lets you widen an existing RAIDZ vdev one disk at a time, so the old "buy the whole pool up front" rule is gone, but you still want same-size disks for efficiency.

The write performance gap is real and worth pricing in. Unraid's array writes are gated by the parity disk at roughly single-drive speed, which Unraid's own documentation puts in the 20–120 MB/s range depending on write mode. A fast NVMe or SSD pool in front of the array absorbs that for appdata and VMs; a media library that reads far more than it writes never notices.

You can also run ZFS inside Unraid, and plenty of people do: a mismatched parity array for bulk media plus a mirrored NVMe ZFS pool for containers and VMs. If that layout describes your ideal box, Unraid gets you there without giving up the mixed-drive flexibility.

## Docker apps and virtual machines

For Docker, Unraid is the easier platform by a wide margin. Docker runs natively on the host with the Community Apps catalog on top, which turns installing Jellyfin, Immich or Paperless-ngx into a search and a form. There's no equivalent app store on Proxmox, and no built-in Docker interface at all.

On Proxmox the standard pattern is Docker inside a VM or an LXC container. That isn't a hack; it makes your Docker host one unit the hypervisor can snapshot, back up and migrate. But you write the Compose files and you maintain the guest. If Docker is 90% of what the box does, that extra layer is Unraid's strongest argument.

Virtual machines run the other way. Proxmox is built for guests: templates, clones, scheduled backups, live migration between nodes, HA. Unraid's VM manager is competent and gained snapshots in 7.0, which is enough for the one Windows or Home Assistant VM sitting next to your media. It isn't a cluster.

That also settles backups. Proxmox has scheduled VM and container backups built in, plus Proxmox Backup Server with deduplication when you outgrow them. Unraid backs up its boot configuration and appdata fine and expects your data protection to be the array plus whatever you arrange yourself. Neither platform's parity or RAID is a backup.

## What Unraid costs over three years, and what Proxmox costs: nothing

Proxmox VE is free under AGPLv3 with no feature gates. Clustering, HA, Ceph, ZFS and live migration all work without paying anyone, updates arrive through the no-subscription repository, and the only cost of that route is clicking past a login nag. Optional subscriptions run €120 (Community), €370 (Basic), €550 (Standard) and €1,100 (Premium) per CPU socket per year, and they buy the extra-tested enterprise repository plus support tickets, not features.

Unraid's first-year price is the sticker price. After that, updates are optional and priced at $36 a year for Starter and Unleashed:

| Unraid path | Year 1 | Year 2 | Year 3 | Five years of updates |
| --- | --- | --- | --- | --- |
| Starter ($49 + $36/yr) | $49 | $85 | $121 | $193 |
| Unleashed ($109 + $36/yr) | $109 | $145 | $181 | $253 |
| Lifetime | $249 | $249 | $249 | $249 |

Read the last column carefully. Unleashed plus four annual extensions is $253, four dollars more than Lifetime, and Lifetime includes updates forever. If you're buying Unleashed and you expect to keep wanting new versions into year five, the $249 tier is the cheaper purchase, not the expensive one. Starter stays cheaper on paper, but it's capped at six devices, so the comparison only holds for small builds.

If you skip the extension entirely, nothing stops working. Your installed version keeps running, and you stay eligible for patch releases within your minor version. What you eventually lose is security patches: Lime Technology supports the two most recent public minor versions, and once yours reaches end of life you can keep running it indefinitely with no further fixes until you extend and update. That is the part most comparisons leave out, and it's the part that should decide whether $36 a year is worth it to you.

Unraid's purchase policy states that all sales are final, so the trial isn't a formality. 👉 [Start with the current Unraid pricing page](https://unraid.net/pricing?via=a68991) and run the 30-day trial on your actual hardware before spending anything.

## When Proxmox is the better buy

Proxmox wins outright in four situations, and none of them are edge cases.

**You want more than one node.** Unraid has no clustering at all, by design. Proxmox forms a cluster from a couple of commands and live-migrates guests between hosts for free. Two used mini PCs running Proxmox cost nothing in licenses and give you a lab that maps directly to what enterprises run.

**The box is a VM host first.** Windows VMs, firewall VMs, test machines you snapshot and roll back, a VLAN lab: Proxmox does all of it natively, and the free backup pipeline covers the whole thing.

**The drives are already matched, or storage lives elsewhere.** Buy four identical disks and ZFS is the better filesystem. Already own a NAS? Run Proxmox on the compute box and mount storage over the network.

**The budget is zero, or open source is a requirement.** Unraid is closed source and starts at $49. Proxmox is AGPLv3 and every feature ships free.

Proxmox has gaps you should know about before choosing it. There's no share manager: to serve SMB or NFS to the rest of the house you run Samba in a container or a NAS OS as a guest. And the learning curve is real, with storage pools, bridges and container templates arriving early.

## Who should not buy Unraid

Skip Unraid if you're building a cluster, if most of your workload is virtual machines rather than containers, if you want maximum array throughput from identical disks, or if you refuse to run closed-source software. Every one of those is a Proxmox case, and paying $49 to fight the platform's design is worse than paying nothing.

Skip it too if six drives will never be enough and $109 is already a stretch. In that situation the honest answer is that the hardware you're planning costs more than the license, and the decision should be made on the storage model rather than the sticker.

## Can you run Unraid inside Proxmox?

Yes, and people do it: a q35 VM with OVMF, the USB boot device passed through by vendor and product ID, and the whole disk controller handed over with `qm set` so Unraid sees the drives directly. It works, and it's a reasonable way to consolidate once you already run Proxmox.

It's a poor first setup. The host loses access to any controller you pass through, every problem now has two layers, and parity rebuilds inside a VM are slower and more fragile than on bare metal. If you want both platforms, run them on two machines: storage on Unraid, compute on Proxmox.

## Four things that trip up new Unraid buyers

**A parity slot is a device slot.** Starter's six-device cap includes parity. Plan drive counts before you pick a tier, not after.

**Update past 7.4.0 if you're on it.** Unraid 7.4.1 (November 20, 2026) fixes a File Manager bug that could delete an entire share folder when a single file was selected. Anyone running 7.4.0 should take that update.

**The license lives on the boot device's GUID.** The first transfer to a new USB drive is allowed at any time; after that it's once every 12 months through the automated system, with support handling anything more urgent. If you go the internal-boot route, that's the TPM-based licensing introduced in 7.3.

**The array is not a backup.** Parity survives a drive failure. It does not survive a deleted file, a ransomware event or a bad rsync. Budget for an external copy of anything you'd hate to lose.

## FAQ

**Is Unraid a subscription?**
No. Starter, Unleashed and Lifetime are one-time purchases and your installed version keeps working indefinitely. The subscription-like part is updates: Starter and Unleashed include one year, extensions cost $36 a year, and only Lifetime includes updates permanently.

**Does Unraid still need a USB stick?**
Not since 7.3. Internal boot with TPM-based licensing is supported on hardware that has a TPM, and USB boot still works for everything else.

**Can I mix drive sizes in Unraid?**
Yes, in the main array, as long as no data drive is larger than the parity drive. Pool disks formatted as ZFS or Btrfs still follow their own rules, and a RAIDZ pool wants matched sizes.

**Can I run Docker directly on Proxmox?**
Not natively, and there's no Docker UI. The supported patterns are Docker inside a VM or inside an LXC container. Both work well; both are more work than Unraid's app catalog.

**Which is easier for a first server?**
Unraid, if your first jobs are sharing files and installing a handful of apps. Proxmox, if you're deliberately learning virtualization and don't mind reading documentation. Neither is hard; they're hard in different places.

## How to decide today

One box, mostly media and files, drives of mixed sizes, apps installed from a web catalog: buy Unraid Starter at $49. You'll be serving files within the hour and the license never expires.

One box with more than six drives, or a build you'll grow disk by disk: Unleashed at $109.

You expect to keep this server for five years or more and want updates the whole way: Lifetime at $249, which is cheaper than Unleashed plus four years of extensions.

VMs, a second node, clustering, or a hard zero on software spend: Proxmox, no question.

Before you check out, confirm two things. Count every drive you plan to attach, parity included, against the tier you're buying. And verify the version you're installing is 7.4.1 or newer, because hardware support and bug fixes live in the release notes, not in the marketing pages.

👉 [Compare the Unraid tiers and buy the one that fits your drive count](https://unraid.net/pricing?via=a68991)
