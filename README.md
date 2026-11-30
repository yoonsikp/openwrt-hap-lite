# OpenWrt 25.12 for the MikroTik hAP lite (RB941-2nD)
The hAP lite (QCA9533, 32 MiB RAM, 16 MiB NOR) was supported up to OpenWrt 19.07 (ar71xx) but never ported to ath79. This configuration provides the latest kernel along with WPA3, 802.11s mesh, and IPv6 support, and uses even less RAM than the previous 19.07 kernel. Created with Claude Code, see CHANGES.md for an in-depth analysis. Find the pre-built image in the releases section.

## Files
Two patches for OpenWrt v25.12.6:

- `0001`: the device (device tree, image, switch layout, Wi-Fi calibration)
- `0002`: a kernel slimmed for this board only. The shared ath79/mikrotik
  kernel runs out of memory: LED solid, no DHCP, no Wi-Fi.

`config.seed`: size-optimised kernel without printk, kallsyms, debugfs, memory cgroups or namespaces, PPPoE, ntpd; **includes luci-light, wpad-mesh-mbedtls (802.11s mesh, WPA3), zram-swap;** To add WireGuard support, add `CONFIG_PACKAGE_kmod-wireguard=y` and `CONFIG_PACKAGE_wireguard-tools=y`

`files/`: disable serial console (saves RAM), enable Wi-Fi on first boot, SSID `OpenWrt`. To build without open Wi-Fi, delete `files/etc/board.d/50_open_wifi`;

## Testing
The first images used the official ImageBuilder and the official ath79/mikrotik kernel. The first boot ran out of memory, and the OOM killer took dnsmasq and hostapd. Measured on the box, that kernel used about 10MB of RAM, against 5.1MB on 19.07. The final kernel image uses only 5.0MB RAM, tested with RouterBOOT 6 (upgraded from 19.07).

## Build
On Linux, with [OpenWrt's build prerequisites](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem):

```sh
git clone --depth 1 --branch v25.12.6 https://github.com/openwrt/openwrt.git
cd openwrt && git am ../patches/*.patch
./scripts/feeds update -a && ./scripts/feeds install -a
cp ../config.seed .config && make defconfig
cp -a ../files .
make -j"$(nproc)"
```

Output in `bin/targets/ath79/mikrotik/`: `…-squashfs-sysupgrade.bin` for RouterBOOT 6 (tested), `…-sysupgrade-v7.bin` for RouterBOOT 7 (untested).

Kernel modules for this kernel must come from this build: official `kmod-*` packages don't fit it.

## Install
- **From OpenWrt 19.07:** `sysupgrade -n` with the non-v7 image.
- **From RouterOS, or to recover:** netboot an [initramfs](https://downloads.openwrt.org/releases/19.07.10/targets/ar71xx/mikrotik/) i.e. `rb-nor-flash-16M-initramfs-kernel.bin` from [recovery mode](https://openwrt.org/toh/mikrotik/rb941-2nd) (BOOTP/TFTP on port 1; hold reset at power-on until the LED goes off), then write the image from RAM without copying it to `/tmp` first: `cat image.bin | ssh root@192.168.1.1 'mtd -e firmware write - firmware'`. This build's own `initramfs-kernel.bin` will likely OOM, and is therefore not built by default.

## After installing
- Set a root password (`passwd`).
- Install packages from one repository at a time: `apk add --no-cache --repositories-file /dev/null -X <repo>/packages.adb …`. A plain `apk update` loads every repository into RAM. Rebuilding kernel is safer.
- Reduce log size with `uci set system.@system[0].log_size='32'; uci commit system; /etc/init.d/log restart`
