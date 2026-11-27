# Maia SDR firmware for PUZHI PZSDR P201Pro (`pzsdr_p201pro`)

This fork of [maia-sdr/plutosdr-fw](https://github.com/maia-sdr/plutosdr-fw) adds firmware builds and prebuilt DFU images for the **PUZHI PZSDR P201Pro** (`XC7Z020-2CLG400` + `AD9361`/`AD9363`).

- Latest P201Pro release: [Releases (`pzsdr-p201pro-v0.8.3`)](https://github.com/GlassOnTin/plutosdr-fw/releases/latest)
- Hardware reverse-engineering notes, pinout tables, and recovery tools: [GlassOnTin/pzsdr-p201pro](https://github.com/GlassOnTin/pzsdr-p201pro)
- Upstream Maia SDR project: [maia-sdr.org](https://maia-sdr.org) ([maia-sdr/maia-sdr#163](https://github.com/maia-sdr/maia-sdr/issues/163))

## Flashing the PUZHI PZSDR P201Pro

Neither the upstream `pluto` nor `plutoplus` firmware image boots or probes the AD9361 on the P201Pro (different Zynq `XC7Z020` fabric, board-specific AD9361 CMOS/SPI pinout, SPI mode 1, and `MIO48` USB ULPI reset).

> [!CAUTION]
> The P201Pro ships with a Winbond `W25Q256` 32 MiB QSPI flash (`failed to read ear reg` under Linux `spi-nor`). Writing QSPI partitions from Linux (`pluto.frm` USB mass-storage updates, `flashcp`, `dd`, or `fw_setenv`) corrupts QSPI flash above 16 MiB. Always flash from U-Boot DFU (`run dfu_sf`) and keep the factory `mtd0` `BOOT.bin` intact.

1. Download `pzsdr-p201pro-fw-pzsdr-p201pro-v0.8.3.zip` (or `pzsdr_p201pro.dfu` and `uboot-env.dfu`) from [Releases](https://github.com/GlassOnTin/plutosdr-fw/releases/latest).
2. Remove any SD card, set the boot switch to the SD/QSPI position, and connect the USB-C port to your host. The onboard FT2232 exposes the PS UART1 console on its second serial port (`/dev/ttyUSB1` on Linux, `115200 8N1`).
3. Open `/dev/ttyUSB1` at `115200 8N1`, power-cycle the board, press Enter during the 3-second boot countdown to stop at the `PZSDR>` U-Boot prompt, and start QSPI DFU mode:
   ```
   PZSDR> run dfu_sf
   ```
4. From the host (`0456:b674` USB download gadget), flash `uboot-env.dfu` (needed on first install so `bootargs` includes `uio_pdrv_genirq.of_id=uio_pdrv_genirq` and `fit_size=0x1400000`) and `pzsdr_p201pro.dfu`:
   ```
   dfu-util -d 0456:b674 -D uboot-env.dfu -a uboot-env.dfu
   dfu-util -d 0456:b674 -D pzsdr_p201pro.dfu -a firmware.dfu
   ```
5. Cold power-cycle the board (unplug and reconnect USB-C) so the Winbond `W25Q256` resets to 3-byte addressing mode before Zynq BootROM reads QSPI. Do not use `dfu-util -e` warm reset.
6. After ~15 seconds, open `http://192.168.2.1:8000` over USB RNDIS (`root` / `analog` over SSH).

### Verified vs unverified on hardware

- Verified on P201Pro (`XC7Z020-2CLG400` + `AD9363`): cold QSPI boot (`uboot-env.dfu` on `mtd1` + `pzsdr_p201pro.dfu` on `mtd3` with factory `BOOT.bin` on `mtd0`), `ad9361` + `cf-ad9361-lpc` RX PRBS digital interface calibration up to 61.44 MSPS, `/waterfall` WebSocket 4096-FFT (+95.4 dB RX BIST CW SNR, 105.5 dB image rejection), and 61.44 MSPS `IQ16bit` SigMF DMA recording.
- Unverified: `boot.dfu` (FSBL + U-Boot replacement for `mtd0`) has not been flashed over the factory `BOOT.bin`, and 11 of the 12 `tx_data_out` intra-bus bit positions are unverified on RF because Maia SDR is RX-only (`DAC_DDS_DISABLE = 1`).

### Building from source

Clone with submodules (`GlassOnTin/{maia-sdr,linux,buildroot,u-boot-xlnx}` on `pzsdr-p201pro`):
```
git clone --recursive https://github.com/GlassOnTin/plutosdr-fw.git
cd plutosdr-fw
DOCKER_USER="$(id -u):$(id -g)" TARGET=pzsdr_p201pro docker compose run --rm build
```
If Vivado is not installed inside the container, `Makefile` downloads `pzsdr_p201pro_system_top.xsa` from the release assets automatically (or pass `XSA_FILE=/path/to/pzsdr_p201pro_system_top.xsa`).

---

# Upstream Maia SDR ADALM Pluto firmware README

This repository contains the modified ADALM Pluto firmware for the
[Maia SDR](https://maia-sdr.org) project. See
[analogdevicesinc/plutosdr-fw](https://github.com/analogdevicesinc/plutosdr-fw)
for the default ADI firmware.

Latest binary Release : [![GitHub Release](https://img.shields.io/github/release/maia-sdr/plutosdr-fw.svg)](https://github.com/maia-sdr/plutosdr-fw/releases/latest)  [![Github Releases](https://img.shields.io/github/downloads/maia-sdr/plutosdr-fw/total.svg)](https://github.com/maia-sdr/plutosdr-fw/releases/latest)

Firmware License : [![Many Licenses](https://img.shields.io/badge/license-LGPL2+-blue.svg)](https://github.com/analogdevicesinc/plutosdr-fw/blob/master/LICENSE.md)  [![Many License](https://img.shields.io/badge/license-GPL2+-blue.svg)](https://github.com/analogdevicesinc/plutosdr-fw/blob/master/LICENSE.md)  [![Many License](https://img.shields.io/badge/license-BSD-blue.svg)](https://github.com/analogdevicesinc/plutosdr-fw/blob/master/LICENSE.md)  [![Many License](https://img.shields.io/badge/license-apache-blue.svg)](https://github.com/analogdevicesinc/plutosdr-fw/blob/master/LICENSE.md) and many others.

## Installation and supported hardware

This repository contains Maia SDR firmware images for the ADI Pluto, the
Pluto+, and the PUZHI PZSDR P201Pro.

See the [installation instructions](https://maia-sdr.org/installation/) for how
to install the firmware and for other supported devices.

## Support

Support is handled through Github issues or dicussions. Issues dealing with the ADALM Pluto
firmware itself (building the firmware, flashing the firmware, etc.) should go
as
[issues in the plutosdr-fw repository](https://github.com/maia-sdr/plutosdr-fw/issues).
Issues having to do with Maia SDR (software or FPGA bugs, features requests, etc.)
should go as [issues in the maia-sdr repository](https://github.com/maia-sdr/maia-sdr/issues).
There are also
[Github discussions in the maia-sdr repository](https://github.com/maia-sdr/maia-sdr/discussions)
for any topics which are not issues (general questions, comments, etc.).

## Build instructions

Using the `ghcr.io/maia-sdr/maia-sdr-devel` Docker image from
[maia-sdr-docker](https://github.com/maia-sdr/maia-sdr-docker) is recommended to build
the firmware. To build the FPGA bitstream, Vivado 2023.2 is required.

Once the environment variables and `PATH` have been set as indicated in the
[Docker container README](https://github.com/maia-sdr/maia-sdr-docker#readme),
the firmware can be built using
```
make
```

It is also possible to build using `docker compose` by running
```
DOCKER_USER="$(id -u):$(id -g)" TARGET=pluto docker compose run --rm build
```
 
## Pluto+

**Disclaimer:** The Maia SDR project acknowledges that the name Pluto+ is
  unfortunate, because this hardware device is unrelated to Analog Devices
  ADALM products. However, this device is not known by any other name, so us
  referring to it in another way would have been very confusing. Therefore,
  within Maia SDR, the firmware build for the Pluto+ is refered to as Pluto+ or
  `plutoplus`.

Here are some notes about the Pluto+ Maia SDR firmware.

The Pluto+ is largerly compatible with the ADALM-Pluto in terms of firmware. It
uses a different Zynq 7010 package and FPGA pinout, but its pinout ensures that
all the signals go to the same FPGA wirebonding pads (even though the BGA pins
are called differently and placed differently in the package). This means that a
regular ADALM-Pluto firmware mostly works on the Pluto+, though Ethernet and the
SD card will not work because the ADALM-Pluto does not have this hardware. There
is one pinout difference between the ADALM-Pluto and the Pluto+: the USB PHY
reset (URST) on the ADALM-Pluto is connected to MIO52. On the Pluto+ it is
usually connected to MIO46, because MIO52 is required for the Ethernet
MDIO. However, the Pluto+ has a jumper to allow connecting the USB PHY reset to
MIO52 instead when a firmware for the ADALM-Pluto (which does not support
Ethernet) is used (see the [plutoplus
README](https://github.com/plutoplus/plutoplus/tree/master#jumpers-and-pinouts)). When
using the Pluto+ Maia SDR firmware, it is required to connect the jumper to
MIO46.

There is usually no point in using the ADALM-Pluto Maia SDR firmware in a
Pluto+. Generally, the Pluto+ Maia SDR firmware should be used, as it supports
Ethernet and the SD card.

In order to distinguish it from the ADALM-Pluto firmware, the files for the
Pluto+ Maia SDR firmware are called `plutoplus` instead of `plutosdr` or
`pluto`. When using the USB storage firmware update method, the file that is
copied to the USB storage device must be called `pluto.frm`. The file
`plutoplus.frm` must be renamed to `pluto.frm`.

The
[`ipaddrmulti`](https://maia-sdr.org/installation/#configure-the-pluto-usb-ethernet)
feature can conflict with the IP address assignment for the Pluto+ Ethernet. It
is probably better to disable `ipaddrmulti` in the Pluto+.

The Pluto+ firmware can be built with
```
TARGET=plutoplus make
```
