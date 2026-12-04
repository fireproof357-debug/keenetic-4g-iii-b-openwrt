# Upstream firmware

## Source

- Author: postmdk
- Repository: https://github.com/postmdk/openwrt
- Release: https://github.com/postmdk/openwrt/releases/tag/build-2026.10.30-0935
- OpenWrt: 25.12.6
- Kernel: 6.12.112

## Original image

`openwrt-25.12.6-ramips-mt76x8-zyxel_keenetic-4g-iii-b-ubootmod-squashfs-sysupgrade.bin`

## Modifications

- Firmware partition offset: 0x050000.
- Firmware partition size: 0x790000.
- USB power GPIO: 37.
- USB power polarity: Active High.
- Recalculated U-Boot image checksums.
- Added Zyxel ZNBG trailer.
- Zyxel Device ID: 4865 (0x1301).

## Warning

The original upstream sysupgrade image is not compatible with the modified stock bootloader firmware layout.
