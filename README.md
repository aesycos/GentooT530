# GentooT530

A historical collection of Gentoo Linux configuration notes for a Lenovo ThinkPad T530 with an Intel Core i7-3720QM. It captures machine-specific Portage settings and Linux kernel driver choices recorded in October 2018.

**Status:** historical reference; not a finished distribution, automated installer, or complete kernel configuration. No current Gentoo installation or hardware test is documented in this repository.

## Repository contents

| File | Purpose |
| --- | --- |
| [`make.conf`](make.conf) | Original Portage build settings, USE flags, graphics and input selections, package paths, and bootloader target. |
| `README.md` | Hardware inventory, historical kernel menu notes, and guidance for revisiting the configuration. |

## Recorded hardware

| Component | Recorded identifier | Driver or note |
| --- | --- | --- |
| CPU | Intel Core i7-3720QM | Historical target |
| Wi-Fi | Intel Centrino Advanced-N 6205, PCI `03:00.0` | `iwlwifi`, `iwldvm`; 802.11a/b/g/n, 2.4/5 GHz |
| Webcam | Acer, USB `5986:02d2` | `uvcvideo` |
| Bluetooth | Broadcom BCM20702, USB `0a5c:21e6` | Detected; driver setup not documented |
| Fingerprint reader | Upek TouchChip, USB `147e:2020` | Detected; driver setup not documented |
| WWAN | Sierra Wireless Gobi 3000 MC8355, USB `1199:9013` | `sierra`, `usbserial` in the original notes |
| USB receiver | Logitech Unifying, USB `046d:c52b` | Detected; peripheral rather than built-in hardware |
| USB | USB 2.0 and 3.0 host controllers | EHCI and xHCI options recorded |

The Portage file also selects Intel, fbdev, and nouveau graphics, libinput, and snd-hda-intel. Those selections alone do not establish the exact installed GPU or working driver combinations.

## Using this repository today

There is nothing to compile or install directly here. Use the configuration as a reference when planning or comparing a Gentoo installation on comparable hardware.

1. Identify the actual CPU, PCI devices, USB devices, and running kernel (the T530 came with different hardware configurations). For an existing Linux installation, the following read-only commands can help:

   ```sh
   uname -r
   lscpu
   lspci -nnk
   lsusb
   ```

   Availability depends on the installed tools (PCI and USB inventory utilities may not be installed).
2. Follow the current [Gentoo AMD64 Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64) for installation and profile choices.
3. Compare the historical `make.conf` with your existing Portage configuration and merge **only** individually verified settings. Back up the working configuration first. Do not overwrite a functioning system's configuration with this file.
4. Review driver and firmware requirements against the Linux kernel version you intend to use. Preserve a bootable kernel and bootloader entry before changing kernel settings.
5. Validate Wi-Fi, graphics, USB, webcam, audio, suspend/resume, and any optional hardware individually before treating the result as a working configuration.

### Portage settings that need review

The snapshot records `-O2 -march=native -pipe`, `MAKEOPTS="-j9 -s"`, debug features and broad desktop/media USE flags. It also contains several 2018-specific assumptions:

- Legacy `/usr/portage` paths and mirror URLs, including unencrypted HTTP/FTP addresses.
- Python 2.7/3.6 and PHP 7 targets; old browser and plugin flags.
- `VIDEO_CARDS="intel fbdev nouveau"`, `GRUB_PLATFORMS="efi-64"`, and CPU-native compilation settings that may not suit another system.
- The `puseaudio` spelling in `MEDIA` and duplicate `${MEDIA}` expansion in `USE` are present in the original snapshot. Review them rather than silently relying on them.

No modernized replacement is shipped. The original file remains unchanged for historical comparison.

## Historical hardware inventory

The following USB listing is retained from the original README.

<details>
<summary>Original lsusb output (2018)</summary>

```
$ lsusb
Bus 002 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 002 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 006: ID 5986:02d2 Acer, Inc
Bus 001 Device 005: ID 0a5c:21e6 Broadcom Corp. BCM20702 Bluetooth 4.0 [ThinkPad]
Bus 001 Device 004: ID 147e:2020 Upek TouchChip Fingerprint Coprocessor (WBF advanced mode)
Bus 001 Device 003: ID 046d:c52b Logitech, Inc. Unifying Receiver
Bus 001 Device 002: ID 8087:0024 Intel Corp. Integrated Rate Matching Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 003 Device 003: ID 1199:9013 Sierra Wireless, Inc. Sierra Wireless Gobi 3000 Modem device (MC8355)
Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```

</details>

## Historical kernel configuration notes

The menu paths, selections, and driver names below reflect the original Linux kernel configuration notes. Kernel menu labels and options may have changed, and this repository does not provide a complete `.config`. These excerpts are not instructions to apply unchanged to a newer system.

### Acer UVC webcam
Bus 001 Device 006: ID 5986:02d2 Acer Inc.
Driver: uvcvideo

```
Device Drivers  --->
 <M> Multimedia support  --->
  [*]   Cameras/video grabbers support
  [*]   Media USB Adapters  --->
   <M>   USB Video Class (UVC)
   [*]     UVC input events device support (NEW)
```

### Networking

#### Intel Centrino Advanced-N 6205 dual-band wireless card
03:00.0 Network controller: Intel Corporation Centrino Advanced-N 6205 [Taylor Peak] (rev 34)

Driver: iwlwifi, iwldvm

Bands: 2.4 GHz/5 GHz

Max Speed: 300 Mbps

WiFi: 802.11a/b/g/n

Form Factor: PCIe Half MiniCard

The original notes enabled the generic IEEE 802.11 stack, including cfg80211 and mac80211. The recorded card supports 802.11a/b/g/n; the broader driver family can cover other devices.

```
[*] Networking support  --->
    [*] Wireless  --->
        <*>   cfg80211 - wireless configuration API
        [ ]     nl80211 testmode command
        [ ]     enable developer warnings
        [ ]     cfg80211 regulatory debugging
        [ ]     cfg80211 certification onus
        [*]     enable powersave by default
        [ ]     cfg80211 DebugFS entries
        [ ]     use statically compiled regulatory rules database
        [ ]     cfg80211 wireless extensions compatibility
        <*>   Generic IEEE 802.11 Networking Stack (mac80211)
        [*]   Minstrel
        [*]     Minstrel 802.11n support
        [ ]       Minstrel 802.11ac support
              Default rate control algorithm (Minstrel)  --->
        [ ]   Enable mac80211 mesh networking (pre-802.11s) support
        -*-   Enable LED triggers
        [ ]   Export mac80211 internals in DebugFS
        [ ]   Trace all mac80211 debug messages
        [ ]   Select mac80211 debugging features  ---->
```

The 2018 configuration excerpt below shows iwlwifi with both DVM and MVM firmware support as modules. The recorded 6205 uses iwldvm; select the appropriate module and firmware for the detected card rather than treating the excerpt as a current universal recipe.

```
Device Drivers  --->

        [*] Network device support  --->

        --- Network device support
        [*]   Wireless LAN  --->

            --- Wireless LAN
            [ ]   ADMtek devices
            [ ]   Atheros/Qualcomm devices
            [ ]   Atmel devices
            [ ]   Broadcom devices
            [ ]   Cisco devices
            [*]   Intel devices
            < >     Intel PRO/Wireless 2100 Network Connection
            < >     Intel PRO/Wireless 2200BG and 2915ABG Network Connection
            < >     Intel Wireless WiFi 4965AGN (iwl4965)
            < >     Intel PRO/Wireless 3945ABG/BG Network Connection (iwl3945)
            <M>     Intel Wireless WiFi Next Gen AGN - Wireless-N/Advanced-N/Ultimate-N (iwlwifi)
            <M>       Intel Wireless WiFi DVM Firmware support
            <M>       Intel Wireless WiFi MVM Firmware support
            [ ]       Enable broadcast filtering (NEW)
            [ ]       Enable runtime power management mode for PCIe devices (NEW)
                      Debugging Options  --->
            [ ]   Intersil devices
            [ ]   Marvell devices
            [ ]   MediaTek devices
            [ ]   Ralink devices
            [ ]   Realtek devices
            [ ]   Redpine Signals Inc devices
            [ ]   STMicroelectronics devices
            [ ]   Texas Instrument devices
            [ ]   ZyDAS devices
            < >   Simulated radio testing tool for mac80211
            < >   Wireless RNDIS USB support
```
```
Device Drivers  --->
    [*]   USB support  --->
            ...
        <M>   USB Wireless Device Management support
```

#### Sierra Wireless 3G WWAN card

Bus 003 Device 003: ID 1199:9013 Sierra Wireless, Inc. Sierra Wireless Gobi 3000 Modem device (MC8355)

Driver: sierra, usbserial

```
Device Drivers  --->
    [*]   USB support  --->
        <M>   USB Serial Converter support  --->
          <M>   USB Sierra Wireless Driver
```

### Peripherals

#### Webcam (additional historical note)
Bus 001 Device 006: ID 5986:02d2 Acer, Inc
Driver: uvcvideo
```
Device Drivers  --->
    <M>   Multimedia support  --->
        [*]   Cameras/video grabbers support
    [*]   USB support  --->
        [ ]   USB Gadget functions
```

#### USB 2.0 / 3.0 (EHCI / xHCI)

```
Device Drivers  --->
    [*]   USB support  --->
        {*}   Support for Host-side USB
        [*]   USB announce new devices
            ...
        <*>   USB Monitor
              *** USB Host Controller Drivers ***
        <*>   xHCI HCD (USB 3.0) support
        <*>   EHCI HCD (USB 2.0) support
```

#### USB printer
```
Device Drivers  --->
    [*]   USB support  --->
        <M>   USB Printer support
```

## Future work

If this project is revived, record the tested kernel and Gentoo profile, provide a versioned kernel configuration, verify modern Portage settings and firmware, and document results on the actual machine. There is no automated test suite or reproducible install procedure in the current repository.
