# Unofficial Droidian port for Realme 5 (r5x)

A community port of [Droidian](https://droidian.org/) for the Realme 5 family (Snapdragon 665). It is **new and tested on only one phone**. It is not an official Droidian release.

> **Warning:** Installing erases your data and can leave the phone unable to boot. Use at your own risk.

## Devices

The kernel uses the `r5x` configuration, shared by the Realme 5 series. Only one r5x phone has been tested. Treat other models (5, 5i, 5s) as unverified.

## Status

| Feature | Status |
| --- | --- |
| Display (hwcomposer) and Phosh | Working |
| Touch | Working |
| Wi-Fi | Working |
| SSH over USB | Working |
| Bluetooth | Worked on Android with an earlier build of this kernel; not checked on Droidian |
| Microphone | Did not work on Android with an earlier build; not checked on Droidian |
| Camera | Possibly broken; not properly tested |
| Brightness, audio output, fingerprint, sensors, SD card, calls, mobile data, GPS | Not tested |
| Kernel text console (TTY) | Does not work (black screen) |

## Requirements

- Unlocked bootloader
- Custom recovery with ADB sideload
- Android 11 vendor partition. Tested only with Evolution X 5.8 (`EvolutionX_5.8_r5x-11-20210609`)
- A computer with `adb` and `fastboot`

## Install

1. Install Evolution X 5.8 and boot it once.
2. Back up your partitions, especially `persist`, `modemst1`, `modemst2`, `fsg`, `fsc` and `boot`. Keep these private.
3. Download from [droidian-images/droidian](https://github.com/droidian-images/droidian/releases) the `api30` arm64 phosh phone rootfs zip and the `api30` devtools zip. Download the boot image from this repository's Releases page.
4. In recovery, format data.
5. Start ADB sideload and run `adb sideload droidian-OFFICIAL-phosh-phone-rootfs-api30-arm64-*.zip`
6. Start ADB sideload again and run `adb sideload droidian-devtools-api30-arm64_*.zip`
7. Boot to fastboot (Volume Down + Power), then:

       fastboot flash boot droidian-boot-working.img
       fastboot reboot

8. Wait a few minutes. The default PIN is `1234`. **Change it.**

## Reporting problems

Give your exact model, the ROM you had underneath, and the output of `sudo dmesg` and `journalctl -b`. Logs can contain your serial number and network names, so check them before posting.

## Credits

- Kernel source: [KharaMe-devices/kernel_realme_r5x](https://github.com/KharaMe-devices/kernel_realme_r5x)
- [Droidian](https://droidian.org/) and [Halium](https://halium.org/)
