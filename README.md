# OpenWrt — ZyXEL Keenetic 4G III Rev.B

**Stock U-Boot Edition**

![OpenWrt](https://img.shields.io/badge/OpenWrt-25.12.6-blue)
![Kernel](https://img.shields.io/badge/Linux-6.12.112-orange)
![Status](https://img.shields.io/badge/Status-Experimental-yellow)
![Architecture](https://img.shields.io/badge/Architecture-MIPS-green)

## 🇷🇺 О проекте

Модифицированная прошивка OpenWrt для маршрутизатора ZyXEL Keenetic 4G III Rev.B с сохранением оригинального загрузчика U-Boot.

Цель проекта — продлить срок эксплуатации устройства и обеспечить возможность установки современной версии OpenWrt без аппаратного вмешательства.

### Особенности

- OpenWrt 25.12.6.
- Ядро Linux 6.12.112.
- Установка через Zyxel Keenetic Recovery Utility 1.1.
- Сохранение оригинального загрузчика U-Boot.
- Сохранение штатных границ раздела firmware.
- Не требуется программатор, UART или пайка.
- Исправлено управление питанием USB: GPIO 37, Active High.
- Поддержка USB-модемов при наличии необходимых драйверов.
- Веб-интерфейс LuCI.

### Аппаратная платформа

| Параметр | Значение |
|---|---|
| Модель | ZyXEL Keenetic 4G III Rev.B |
| Процессор | MediaTek MT7628 |
| Частота | 575 MHz |
| RAM | 64 MB |
| Flash | 16 MB |
| USB | 2.0 |
| Wi-Fi | 2.4 GHz |
| Ethernet | 2 × 100 Mbps |
| Target | ramips/mt76x8 |
| Architecture | mipsel_24kc |
| Bootloader | Original U-Boot |

### Способ установки

Для установки используется программа Zyxel Keenetic Recovery Utility 1.1.

Прошивка адаптирована для установки через штатный механизм восстановления маршрутизатора без замены оригинального загрузчика.

Подробная пошаговая инструкция будет опубликована вместе с первым релизом.

### Статус разработки

- [x] Адаптация образа factory.bin
- [x] Установка через Zyxel Keenetic Recovery Utility 1.1
- [x] Загрузка OpenWrt
- [x] Работа Wi-Fi
- [x] Исправление питания USB
- [x] Проверка USB-модема ZTE MF833V
- [ ] Интеграция необходимых драйверов USB-модемов
- [ ] Автоматическая загрузка cdc_ether из заводского образа
- [ ] Подготовка совместимого sysupgrade.bin
- [ ] Проверка восстановления Keenetic OS
- [ ] Публикация первого релиза

### Исправление USB

В исходном образе использовался GPIO 14 для управления питанием USB.

Для данной аппаратной ревизии используется GPIO 37 с активным высоким уровнем.

Исправление внесено в Device Tree.

### Предупреждение

Прошивка находится на экспериментальной стадии и проверена на одном устройстве.

Предназначена исключительно для ZyXEL Keenetic 4G III Rev.B.

Не устанавливайте оригинальные образы sysupgrade с разметкой ubootmod поверх данной модификации.

Перед установкой рекомендуется сохранить резервные копии важных разделов Flash.

Первый публичный релиз находится в разработке.

---

## 🇬🇧 About

Modified OpenWrt firmware for the ZyXEL Keenetic 4G III Rev.B router with the original U-Boot bootloader preserved.

The project aims to extend the useful life of this device without requiring hardware modifications.

### Features

- OpenWrt 25.12.6.
- Linux kernel 6.12.112.
- Installation using Zyxel Keenetic Recovery Utility 1.1.
- Original U-Boot bootloader preserved.
- Original firmware partition boundaries preserved.
- No UART, soldering or external programmer required.
- Fixed USB power control: GPIO 37, Active High.
- USB modem support with appropriate drivers.
- LuCI web interface.

### Installation

The firmware is installed using Zyxel Keenetic Recovery Utility 1.1 through the router's original recovery mechanism.

Replacing the original bootloader is not required.

Detailed installation instructions will be provided with the first release.

### Project status

Experimental firmware tested on one device.

USB modem driver integration, compatible sysupgrade images and stock firmware recovery verification are planned.

Do not install upstream ubootmod sysupgrade images over this modified firmware.

### Credits

- [OpenWrt Project](https://github.com/openwrt/openwrt)
- [postmdk — original firmware build](https://github.com/postmdk/openwrt)
- [Padavan-NG](https://gitlab.com/hadzhioglu/padavan-ng)
- [fireproof357-debug — firmware adaptation](https://github.com/fireproof357-debug)

### Licensing

This project is based on existing open-source software. Original copyrights and component licenses apply. Corresponding source code and modification scripts will be provided before public binary releases.

---

**Project maintained by fireproof357-debug.**
