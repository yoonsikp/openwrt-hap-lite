# How it Works
Here's everything this build removes or makes smaller compared with a standard OpenWrt 25.12.6 for ath79/mikrotik, with the figures I measured where I have them. The source is the minimal repo: patch `0002` (the kernel) plus `config.seed` and `files/`.

## Kernel, patch 0002 (the subtarget's kernel config)

**Drivers for other MikroTik boards**, which the hAP lite doesn't have:
| Removed | What it is |
|---|---|
| `MTD_RAW_NAND`, `MTD_NAND_CORE`, `MTD_NAND_ECC`, `MTD_NAND_ECC_SW_HAMMING` | NAND flash support (the hAP lite has NOR) |
| `MTD_NAND_AR934X`, `MTD_NAND_RB4XX`, `MTD_NAND_RB91X` | NAND controllers on other RouterBOARDs |
| `MTD_SPI_NAND` | SPI NAND flash |
| `MTD_UBI`, `MTD_UBI_BLOCK` (and its `BEB_LIMIT`, `WL_THRESHOLD`) | UBI, the volume layer for NAND |
| `UBIFS_FS` | the UBIFS file system (NAND) |
| `GPIO_RB4XX`, `MFD_RB4XX_CPLD`, `SPI_RB4XX` | the CPLD/GPIO/SPI chip on RB4xx boards |
| `GPIO_RB91X_KEY`, `GPIO_LATCH_MIKROTIK` | buttons/latches on RB91x boards |
| `NET_DSA`, `PHYLINK`, `NET_DEVLINK` | DSA switch framework (this board uses swconfig) |

**Generally unneeded:**
| Removed / reduced | What it is | Measured |
|---|---|---|
| `PCI` | PCI bus (the hAP lite has none; its Wi-Fi is on the internal bus) | 139 KB |
| `BPF_SYSCALL`, `BPF_JIT` | eBPF programs (e.g. for SQM/qosify, not used here) | 482 KB |
| `ZSTD_COMMON`, `ZSTD_COMPRESS`, `ZSTD_DECOMPRESS`, `CRYPTO_ZSTD`, `XXHASH` | zstd compression (only UBIFS needed it) | 330 KB |
| `CRYPTO_DEFLATE` | deflate in the crypto API (UBIFS) | small |
| `LOG_BUF_SHIFT` 17 → 15 | kernel log buffer from 128 KB to 32 KB, plus its metadata (575 KB before) | ≈ 430 KB; with printk off (below), the buffer is gone entirely |

## Kernel, config.seed (OpenWrt's kernel options)
| Change | What it is | Measured |
|---|---|---|
| `CC_OPTIMIZE_FOR_PERFORMANCE` → `CC_OPTIMIZE_FOR_SIZE` | compiled for size (`-Os`) instead of speed (`-O2`) | together with the next lines and the driver cuts: round 1 = 3 MB |
| `KERNEL_PRINTK` off | no kernel messages at all (`dmesg` empty, no OOM reports) | 354 KB |
| `KERNEL_KALLSYMS` off | the kernel's symbol table (function names in crash reports) | |
| `KERNEL_DEBUG_INFO` off | debug info (build only, no RAM) | |
| `KERNEL_DEBUG_FS` off, `PACKAGE_MAC80211_DEBUGFS` off | debugfs, and Wi-Fi's debugfs (which would turn it back on) | |
| `KERNEL_MAGIC_SYSRQ` off | SysRq key combinations | |
| `KERNEL_ELF_CORE`, `KERNEL_COREDUMP` off | core dumps of crashed programs | |
| `KERNEL_AIO` off | the POSIX asynchronous I/O interface | |
| `KERNEL_MEMCG` off | memory cgroups (also saves per-page bookkeeping) | |
| `KERNEL_BLK_CGROUP`, `KERNEL_CGROUP_BPF`, `KERNEL_CGROUP_RDMA`, `KERNEL_CGROUP_SCHED` off | the remaining cgroup controllers (cgroups themselves stay) | |
| `KERNEL_NAMESPACES` off | namespaces, which only ujail (service sandboxing) uses | |

**Overall:** the kernel's permanent RAM went from ≈ 10000 KB to **5087 KB**.

## File system cache
| Change | Effect |
|---|---|
| `TARGET_SQUASHFS_BLOCK_SIZE` 256 → **64** KB | smaller squashfs blocks, so smaller decompression buffers; the image gets slightly bigger |
| `KERNEL_SQUASHFS_FRAGMENT_CACHE_SIZE` 3 → **2** | fragment cache 2 × 64 KB instead of 3 × 256 KB (≈ 640 KB) |

## Packages (config.seed)
| Removed | What it is |
|---|---|
| `procd-ujail` | sandboxing of services (needs namespaces) |
| `ppp`, `ppp-mod-pppoe`, and with them `kmod-ppp`, `kmod-pppoe`, `kmod-pppox`, `kmod-slhc`, `kmod-lib-crc-ccitt` | PPPoE for WAN (its modules loaded at every boot) |
| `uboot-envtools` | U-Boot tools (RouterBOOT has no U-Boot) |
| busybox **`ntpd`**, and with it `/etc/init.d/sysntpd` | time sync (`BUSYBOX_CUSTOM`, everything else in busybox stays at its defaults) |

**Added:** `luci-light` (web UI) and `zram-swap` (compressed swap, which gives RAM back).

## files/
| Removed | What it is |
|---|---|
| `::askconsole:/usr/libexec/login.sh` in `/etc/inittab` | the login on the serial console (one `askfirst` process fewer) |

## Deliberately kept
IPv6 (built into the kernel, plus odhcpd and odhcp6c), dnsmasq, firewall4 with nftables (and `kmod-nft-offload`, which firewall4 requires), 802.11s mesh, the serial driver (without it sysupgrade breaks), `NET_SCHED` with fq_codel, seccomp, multicast routing, and bridge VLAN filtering and IGMP snooping (without those br-lan doesn't come up).
