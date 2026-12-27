<div align="center">

# MineWatch — Long v1.1

**Your mining farm at a glance.**

A standalone Wi-Fi mining monitor for the **LILYGO T-Display S3 Long (3.4-inch touchscreen)**.

![Version](https://img.shields.io/badge/version-1.1-blue)
![ESP32-S3](https://img.shields.io/badge/hardware-ESP32--S3-orange)
![PlatformIO](https://img.shields.io/badge/build-PlatformIO-green)
![Local](https://img.shields.io/badge/network-local%20Wi--Fi-blue)

<img src="docs/Accueil.png" width="640" alt="MineWatch mining dashboard demonstration">

**DII Engineering** · [English](#what-is-minewatch) · [Français](#français)

</div>

## What is MineWatch?

MineWatch turns a LILYGO ESP32-S3 Long into a compact, dedicated monitoring dashboard for cryptocurrency miners. It discovers compatible devices on your local network and displays their reported hashrate, power consumption, temperature and operating status directly on its touchscreen.

No dedicated monitoring PC or cloud account is required for directly supported local miners. MineWatch is a monitoring tool, not a miner: it does not change mining settings, restart miners or control their power.

## Features

- Automatic discovery of compatible miners on the local network (up to 24 devices).
- Hashrate, temperature, power, fan and share statistics when available from the device API.
- Per-device detail screen with a history graph of up to 32 readings.
- Visual alerts for high temperature, low or zero hashrate, faults and missing devices.
- Automatic or manual page switching, screen rotation and adjustable display intensity.
- Wi-Fi setup directly on the touchscreen or through a temporary phone configuration portal.
- Automatic Wi-Fi reconnection and periodic device discovery.
- Browser-based USB installer, backup option and USB diagnostics.

## Interface preview

| Dashboard and alerts | Device details |
| :---: | :---: |
| ![Alerts](docs/Alertes.png) | ![Details](docs/Detail.png) |
| **Wi-Fi setup** | **Network selection** |
| ![Welcome](docs/Bienvenue.png) | ![Networks](docs/Reseaux.png) |
| **Touch keyboard** | **Settings** |
| ![Keyboard](docs/Clavier.png) | ![Settings](docs/Reglages.png) |

*These are actual firmware-generated interface previews with demonstration data, not live mining measurements. The current interface is in French.*

## Required hardware

| Component | Specification |
| --- | --- |
| Board | LILYGO T-Display S3 Long, H721 |
| MCU | ESP32-S3 |
| Display | 3.4-inch touchscreen, 640 × 180 landscape |
| Flash / PSRAM | 16 MB / 8 MB |
| Network | 2.4 GHz Wi-Fi |
| Connection | USB-C data cable |

[Official LILYGO product page](https://lilygo.cc/en-us/products/t-display-s3-long) · [Official board repository](https://github.com/Xinyuan-LilyGO/T-Display-S3-Long)

> This firmware targets the **Long** model specifically. Other T-Display S3 boards may have incompatible displays or pin assignments.

## Supported mining devices

| Device / software | Interface |
| --- | --- |
| Bitaxe, NerdAxe Gamma, NerdQAxe | Compatible AxeOS HTTP API |
| Antminer | CGMiner / BMminer TCP API |
| NMMiner | HTTP API or UDP announcements |
| NerdMiner V2 (BitMaker) | Optional beacon extension included |
| T-Rex | Local HTTP API |
| GMiner | Local HTTP API |
| XMRig | Local HTTP API |
| NVIDIA GPU rigs | Optional Python relay; available telemetry only |
| HiveOS rigs | Compatible local miner API or local relay; no HiveOS cloud integration |

Compatibility depends on the miner firmware and API configuration. Missing metrics are not fabricated.

## Installation

1. Download and extract the complete project archive.
2. Connect your LILYGO using a USB-C data cable.
3. Open `Installer.html` locally in desktop Chrome or Edge.
4. Back up the existing firmware if you want to restore it later. Keep the backup private.
5. Confirm the installation, select the USB serial port and wait for verification.
6. Restart the board if necessary, select your Wi-Fi network and enter its password.
7. Wait for automatic discovery. The LILYGO and miners must be reachable on the same local network.

**Warning:** flashing replaces the existing firmware and settings. Never flash this binary onto a mining device.

### Alternative installation with esptool

```bash
python -m pip install esptool==4.9.0
python -m esptool --chip esp32s3 --port COM7 --baud 460800 write_flash 0x0 MineWatch-Long.bin
```

Replace `COM7` with your actual serial port. Use the supplied merged binary, not the application-only build.

## Build from source

Install PlatformIO, then run:

```bash
cd firmware
pio run -e long
```

To upload the compiled project to the connected board:

```bash
pio run -e long -t upload
```

## Project structure

```text
MineWatch/
├── README.md
├── Installer.html
├── MineWatch-Long.bin
├── LIRE-EN-PREMIER.txt
├── docs/                 # User guide and interface previews
├── firmware/             # ESP32-S3 PlatformIO source code
├── extras/               # NerdMiner beacon and GPU rig relay
├── installer-src/        # Installer source
├── tests/                # Software tests
└── licenses/             # Third-party notices
```

## Network, privacy and limitations

Discovery is limited to the local private IPv4 subnet (at most the board's /24 block). Known devices are polled approximately every 15 seconds and discovery repeats every five minutes. Guest networks, VLANs, firewalls or disabled APIs may prevent detection. Do not expose miner APIs to the Internet.

Wi-Fi credentials are stored locally without additional encryption. Telemetry is unencrypted; use a trusted network. Reported power may be incomplete, and hashrates from different algorithms are not combined. Temperature alerts are informational and do not replace miner safety protections.

Version 1.1 includes startup recovery and USB diagnostics. The supplied guide documents software and simulated tests; it does not establish full hardware validation or compatibility with every miner.

For detailed instructions and troubleshooting, see the [complete French user guide](docs/GUIDE.md).

## Français

**MineWatch** transforme le LILYGO T-Display S3 Long tactile de 3,4 pouces en un petit tableau de bord autonome pour surveiller ses mineurs de cryptomonnaies.

Il détecte les appareils compatibles sur le réseau local et affiche leur hashrate, leur consommation, leur température et leurs alertes lorsque les API fournissent ces informations. Il permet de consulter les détails de chaque mineur sans ouvrir constamment son navigateur.

Le programme est conçu notamment pour les Bitaxe, NerdAxe, NerdQAxe et certains Antminer et rigs GPU. Il ne mine pas et ne modifie pas les réglages des machines. Les rigs distants visibles uniquement dans HiveOS ne sont pas pris en charge directement.

Pour l'installation, ouvre `Installer.html` dans Chrome ou Edge, sauvegarde ton ancien firmware, puis installe MineWatch sur le modèle Long compatible. Configure ensuite le Wi-Fi directement sur l'écran.

[Guide complet en français](docs/GUIDE.md) · [Instructions de démarrage](LIRE-EN-PREMIER.txt)

## Credits and licensing

**MineWatch — DII Engineering.**

Built with Arduino-ESP32, PlatformIO, ArduinoJson and esptool-js. See the included third-party license notices. No project-wide license is asserted here; consult the repository owner for reuse permissions.

---

<div align="center">

**Built for mining enthusiasts. Monitor locally. Stay informed.**

If you find MineWatch useful, consider giving the repository a star ⭐

</div>
