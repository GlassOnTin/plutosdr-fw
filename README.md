# Maia SDR firmware for PUZHI PZSDR P201Pro and OpenSource SDRLab 7020 / PlutoSky R2

This fork of [maia-sdr/plutosdr-fw](https://github.com/maia-sdr/plutosdr-fw) provides Maia SDR firmware builds and prebuilt images for two Zynq-7020 + AD936x boards:

- **OpenSource SDRLab 7020 / PlutoSky R2** (`TARGET=opensourcesdrlab`, `XC7Z020-2CLG484` + LVDS `AD9361` + Gigabit Ethernet + `ADF4001` VCTCXO PLL): [Release `opensourcesdrlab-v0.8.3`](https://github.com/GlassOnTin/plutosdr-fw/releases/tag/opensourcesdrlab-v0.8.3)
- **PUZHI PZSDR P201Pro / P203Pro** (`TARGET=pzsdr_p201pro`, `XC7Z020-2CLG400` + CMOS `AD9361`/`AD9363`): [Release `pzsdr-p201pro-v0.8.3`](https://github.com/GlassOnTin/plutosdr-fw/releases/tag/pzsdr-p201pro-v0.8.3)
- HDL fork (`maia-hdl/projects/{opensourcesdrlab,pzsdr_p201pro}`): [GlassOnTin/maia-sdr](https://github.com/GlassOnTin/maia-sdr)
- P201Pro pinout & reverse-engineering notes: [GlassOnTin/pzsdr-p201pro](https://github.com/GlassOnTin/pzsdr-p201pro)
- Upstream Maia SDR project: [maia-sdr.org](https://maia-sdr.org) ([maia-sdr/maia-sdr#163](https://github.com/maia-sdr/maia-sdr/issues/163))

> [!CAUTION]
> Both boards ship with a Winbond `W25Q256` 32 MiB QSPI flash (`failed to read ear reg` under Linux `spi-nor`). Never write QSPI partitions from Linux (`pluto.frm` USB mass-storage updates, `flashcp`, `dd`, or `fw_setenv`), as 4-byte addressing mode corrupts QSPI above 16 MiB or prevents warm Zynq BootROM boot. Only write flash from U-Boot (`saveenv` or `run dfu_sf`) and keep the factory `mtd0` `BOOT.bin` intact.

---

## 1. OpenSource SDRLab 7020 / PlutoSky R2 (`opensourcesdrlab`)

The OpenSource SDRLab Z7020 (identical 83-pin FPGA I/O assignment to PlutoSky R2) uses an `XC7Z020-2CLG484`, 1 GiB 32-bit DDR3, LVDS `AD9361` on Bank 13, PS UART1 on `MIO 8..9`, USB0 ULPI reset on `MIO 46`, an `ADF4001` 40 MHz VCTCXO / 10 MHz REFIN controller on Bank 33, and Gigabit Ethernet (`eth0`, default `192.168.1.10/24`) via a PL Xilinx `gmii_to_rgmii` bridge to an onboard `RTL8211F` PHY.

### Option A (Recommended): Persistent microSD-first dual-boot

This keeps the stock QSPI firmware untouched below the 16 MiB `W25Q256` boundary. With the microSD card inserted, the board boots Maia SDR automatically; with the card removed, it falls back to the factory QSPI firmware.

1. Download `opensourcesdrlab.itb` from [Release `opensourcesdrlab-v0.8.3`](https://github.com/GlassOnTin/plutosdr-fw/releases/tag/opensourcesdrlab-v0.8.3) and copy it to the root of a FAT32 microSD card (`/opensourcesdrlab.itb`).
2. Insert the microSD card and connect the JTAG/UART USB-C port (`/dev/ttyUSB1` or `/dev/serial/by-id/usb-Digilent_*-if01-port0`, `115200 8N1`) and Gigabit Ethernet (`192.168.1.1/24` on the host).
3. Halt in U-Boot (from stock Linux run `/usr/sbin/device_reboot break`, or press a key at power-on if `bootdelay` > 0) and configure `try_sd_maia` in U-Boot (`mtd1`):
   ```
   Pluto> setenv try_sd_maia 'if mmcinfo && test -e mmc 0 /opensourcesdrlab.itb; then echo Booting Maia SDR from microSD... && fatload mmc 0 ${fit_load_address} opensourcesdrlab.itb && run adi_loadvals; setenv bootargs console=ttyPS0,115200 maxcpus=2 rootfstype=ramfs root=/dev/ram0 rw earlyprintk clk_ignore_unused uio_pdrv_genirq.of_id=uio_pdrv_genirq uboot="${uboot-version}" && bootm ${fit_load_address}#config@0; fi'
   Pluto> setenv qspiboot 'set stdout nulldev;adi_hwref;test -n $PlutoRevA || gpio input 10 && set stdout serial@e0001000 && sf probe && sf protect lock 0 100000 && run dfu_sf;  set stdout serial@e0001000;itest *f8000258 == 480003 && run clear_reset_cause && run dfu_sf; itest *f8000258 == 480007 && run clear_reset_cause && run ramboot_verbose; itest *f8000258 == 480006 && run clear_reset_cause && run qspiboot_verbose; itest *f8000258 == 480002 && run clear_reset_cause && exit; run try_sd_maia; echo Booting silently && set stdout nulldev; run read_sf && run adi_loadvals; envversion;setenv bootargs console=ttyPS0,115200 maxcpus=${maxcpus} rootfstype=ramfs root=/dev/ram0 rw quiet loglevel=4 clk_ignore_unused uboot="${uboot-version}" && bootm ${fit_load_address}#${fit_config} || set stdout serial@e0001000;echo BOOT failed entering DFU mode ... && sf protect lock 0 100000 && run dfu_sf'
   Pluto> sf probe 0:0 50000000 0 && saveenv
   Pluto> reset
   ```
4. After ~15 seconds, open `http://192.168.1.10:8000` (or `https://192.168.1.10/`) over Gigabit Ethernet (or `http://192.168.2.1:8000` over USB RNDIS). SSH login is `root` / `analog`.

### Option B: Direct QSPI DFU flash

Stock QSPI caps `firmware.dfu` at `14 MiB` (`0x0E00000`), so flashing `opensourcesdrlab.dfu` (`17.0 MiB`) directly to QSPI requires flashing `opensourcesdrlab-uboot-env.dfu` first to expand `firmware.dfu` to `0x1E00000`, then cold power-cycling after DFU:
```
Pluto> run dfu_sf
```
On the host (with the USB OTG port connected):
```
dfu-util -d 0456:b674 -D opensourcesdrlab-uboot-env.dfu -a uboot-env.dfu
dfu-util -d 0456:b674 -D opensourcesdrlab.dfu -a firmware.dfu
```
Unplug and reconnect power (cold power-cycle) to reset the `W25Q256` to 3-byte addressing mode.

### Verified vs unverified on OpenSource SDRLab hardware

- Verified on OpenSource SDRLab (`XC7Z020-2CLG484` + `AD9361` Rev 0): unattended microSD-first boot (`try_sd_maia` in `mtd1` + `opensourcesdrlab.itb` on `mmcblk0p1`), 1 GiB DDR3, `RTL8211F` 1000Mb/Full Gigabit Ethernet (`0.21 ms` RTT, deterministic MAC), `ADF4001` free-run init (`cp_active = 0`), `ad9361` LVDS RX calibration up to 61.44 MSPS, `/waterfall` 4096-FFT (+95.47 dB RX BIST CW SNR at bin 2560, 111.49 dB image rejection), DDC decimation, and 61.44 MSPS `IQ16bit` SigMF capture (`30,720,000` samples, 0 dropped samples, downloaded at 293 Mbps over Gigabit Ethernet).
- Unverified: locking `ADF4001` to an external 10 MHz reference on `REFIN`, physical SD-ejected fallback boot, direct QSPI flashing above 16 MiB on this unit, and `boot.dfu` (`mtd0` FSBL + U-Boot replacement).

---

## 2. PUZHI PZSDR P201Pro / P203Pro (`pzsdr_p201pro`)

Neither the upstream `pluto` nor `plutoplus` firmware image boots or probes the AD9361 on the P201Pro (different Zynq `XC7Z020-2CLG400` fabric, board-specific AD9361 CMOS/SPI pinout, SPI mode 1, and `MIO48` USB ULPI reset).

1. Download `pzsdr-p201pro-fw-pzsdr-p201pro-v0.8.3.zip` (or `pzsdr_p201pro.dfu` and `uboot-env.dfu`) from [Release `pzsdr-p201pro-v0.8.3`](https://github.com/GlassOnTin/plutosdr-fw/releases/tag/pzsdr-p201pro-v0.8.3).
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

### Verified vs unverified on P201Pro hardware

- Verified on P201Pro (`XC7Z020-2CLG400` + `AD9363`): cold QSPI boot (`uboot-env.dfu` on `mtd1` + `pzsdr_p201pro.dfu` on `mtd3` with factory `BOOT.bin` on `mtd0`), `ad9361` + `cf-ad9361-lpc` RX PRBS digital interface calibration up to 61.44 MSPS, `/waterfall` WebSocket 4096-FFT (+95.4 dB RX BIST CW SNR, 105.5 dB image rejection), and 61.44 MSPS `IQ16bit` SigMF DMA recording.
- Unverified: `boot.dfu` (FSBL + U-Boot replacement for `mtd0`) has not been flashed over the factory `BOOT.bin`, and 11 of the 12 `tx_data_out` intra-bus bit positions are unverified on RF because Maia SDR is RX-only (`DAC_DDS_DISABLE = 1`).

---

## Building from source

Clone recursively (`GlassOnTin/{maia-sdr,linux,buildroot,u-boot-xlnx}`):
```
git clone --recursive https://github.com/GlassOnTin/plutosdr-fw.git
cd plutosdr-fw
# For OpenSource SDRLab 7020 / PlutoSky R2:
DOCKER_USER="$(id -u):$(id -g)" TARGET=opensourcesdrlab docker compose run --rm build
# For PUZHI PZSDR P201Pro:
DOCKER_USER="$(id -u):$(id -g)" TARGET=pzsdr_p201pro docker compose run --rm build
```
If Vivado is not installed inside the container, `Makefile` downloads the target's `*_system_top.xsa` from the GitHub Releases assets automatically (or pass `XSA_FILE=/path/to/system_top.xsa`).

---

# Upstream Maia SDR ADALM Pluto firmware README

This repository contains the modified ADALM Pluto firmware for the
[Maia SDR](https://maia-sdr.org) project. See
[analogdevicesinc/plutosdr-fw](https://github.com/analogdevicesinc/plutosdr-fw)
for the default ADI firmware.
