# Changelog

## 25.12.6-beta.1 — Unreleased

### Added
- Support for the original ZyXEL Keenetic 4G III Rev.B U-Boot bootloader.
- Installation using Zyxel Keenetic Recovery Utility 1.1.
- OpenWrt 25.12.6 with Linux kernel 6.12.112.

### Fixed
- Firmware partition size: 0x790000.
- USB power control: GPIO 37, Active High.
- Compatibility with the original firmware recovery mechanism.

### Tested
- System boot.
- LuCI web interface.
- Wi-Fi.
- USB power.
- ZTE MF833V USB modem with additional drivers.

### Known limitations
- USB modem drivers are not yet integrated into the firmware image.
- Automatic cdc_ether module loading requires additional configuration.
- Compatible sysupgrade image is not yet available.
- Recovery to stock Keenetic OS has not been verified.

### Upstream
- OpenWrt.
- postmdk OpenWrt build 25.12.6.
