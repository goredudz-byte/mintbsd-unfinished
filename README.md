<p align="center">
  <img src="mintybsd(1).png" alt="MintBSD Logo" width="200">
</p>
MintBSD is an experimental FreeBSD-based desktop distribution with Habak
branding, a GTK3 installer, desktop setup tools, and a dedicated installation
session. This source snapshot is intended for GitHub hosting, code review,
and reproducible **source-level** checks.

**This archive is not a bootable ISO, a USB image, or a complete operating
system source tree.** It deliberately omits the FreeBSD base system, compiled
packages, the large installation payload, VM disks, host credentials, and
machine-specific configuration.

| Path | Contents |
| --- | --- |
| `installer/` | Current GTK3 C installer, privileged FreeBSD backend, network manager, standalone session, QEMU helpers and tests. Start here for installer review. |
| `desktop/` | Habak GTK theme, wallpaper picker and desktop configuration tools. |
| `tools/` | Easy Internet, USB/device manager and associated launchers. |
| `branding/` | MintBSD branding and desktop scripts. |
| `packaging/` | Earlier distribution packaging/configuration scripts and artwork. |
| `live-test/` | Experimental installer test helpers. |
| `legacy/ghostbsd-install-station/` | Historical GhostBSD-derived Python installer code, **not the current installer**; original BSD license retained. |

Some legacy and packaging directories contain older, superseded implementations
and duplicated assets for historical review. They are not all used by the
current installer. See each component's README for local details.


The **current installer source** in `installer/` includes experimental support
for discovering compatible FreeBSD physical disks (including USB `da`, SATA
`ada`, NVMe `nda`/`nvd`, and VirtIO `vtbd`) and installing to a **separate,
completely blank, whole disk**. It independently checks for a protected
source, mounted/swap use, partitions, signatures, and minimum size. Physical
targets require `yes sir` and the exact device name as separate typed
confirmations.

**Real-hardware installs have not been verified.** Existing partitions,
dual-boot installs, manually reusing an existing EFI partition, and installing
into unallocated space alongside another OS are deliberately blocked. The
current boot-from-USB clone test is not a RAM-booted live ISO. None of the
safeguards should be treated as proof against all data-loss scenarios. Test
only on disposable QEMU disks or a dedicated empty, backed-up physical target
after reviewing `installer/RELEASE-CHECKLIST.md`.

The installer targets FreeBSD with the GTK3 development packages and
`pkg-config` installed. From a FreeBSD source checkout:

```sh
cd installer
make
make check-scripts
```

The shell checks and policy tests do not themselves exercise partitioning,
network hardware, extraction, or first boot. Read `installer/README.md`
before using any installation/activation script: some are intentionally
destructive when their strict preflight conditions are met.

Contributions are welcome, especially reviews of target detection, race
conditions, EFI boot layout, error handling, package installation, Wi-Fi
security, and portability to physical hardware. Please report your FreeBSD
version, hardware, exact steps and sanitized logs; never post passwords,
host keys, or raw live-user root filesystem archives.


MintBSD-authored code in `installer/` is offered under **GPL-3.0-only** as
specified there, with the full text in `installer/COPYING`. The historic
GhostBSD-derived code under `legacy/ghostbsd-install-station/` retains its
BSD-3-Clause license and upstream notices. FreeBSD, GTK, Xfce, other
dependencies and third-party assets retain their own licenses. This snapshot
does not claim that all contents of a full MintBSD distribution are GPLv3.

See [LICENSES.md](LICENSES.md) before publicly redistributing artwork or
building a complete release alright In particular, **confirm ownership and
permission for the leaf, logos, screenshots and other artwork**; the license being here
here does not independently grant redistribution rights
