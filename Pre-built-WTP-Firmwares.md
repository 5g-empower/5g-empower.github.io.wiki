We release a set of firmwares for a selected number of wireless routers. The default root password for all the images is `empower`. All images are pre-configured to use `192.168.100.158` as the controller.

The following platforms are supported:

1. [PC Engines Alix 2D](#alix) ([website](http://www.pcengines.ch/alix.htm))
2. [PC Engines APU 2D](#apu) ([website](http://www.pcengines.ch/apu2.htm))
3. [TP-Link WDR4300](#wdr4300) ([website](http://www.tp-link.it/products/details/TL-WDR4300.html))
4. [Netgear WNDR 4300](#wndr4300) ([website](http://www.netgear.it/home/products/networking/wifi-routers/wndr4300.aspx))

We will add more pre-built firmwares shortly. Please contact us if you would like to see a particular platform officially supported. Please consider that we will upload only firmwares that we can test, meaning that we must have the actual wireless router in our lab.

Firmwares can be downloaded from the [releases](https://github.com/5g-empower/empower-openwrt/releases) page. Instructions for uploading them onto the wireless routers are provided in the following sections.

## <a name="alix"/> PC Engines Alix 2D

Alix boards are manufactured and sold by PC Engines. They utilize the x86-based AMD Geode CPUs. The boards and other components (enclosures, power supplies, wireless cards, CompactFlash cards, etc) are sold separately, although some retailers sell pre-build kits.

A picture of one of the Alix WTPs in our lab is reported below. Notice how they are equipped with two Wireless 802.11n NICs, hence the reason for the four antennas.

![PC Engines ALIX 2D WTP](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/wtp_alix_2d.jpg)

The EmPOWER firmware downloaded from the releases section:

* [openwrt-x86-geode-combined-squashfs.img](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-x86-geode-combined-squashfs.img)

The easiest method of installation for ALIX boards is to use the `dd` command. Notice that after you do this the first time you can also update the firmware using the router web interface. Attach a USB CompactFlash reader/writer to the flashing machine and insert the CompactFlash card.

Watch the output from the `dmesg` command to see what device ID it has picked up (it will be something like /dev/sdb). Ensure that /dev/sdb (or whatever is determined in the previous step) is not mounted through the use of the 'mount' command. If it is, unmount it with `umount`.

Flash the image to the CompactFlash card with:

``` bash
dd if=openwrt-x86-geode-combined-squashfs.img of=/dev/sdb
```

Removed the CompactFlash card, place it in the ALIX board and power on.

The eth0 interface (the one close to the power plug) is the WAN interface and it is configured to obtain an IP address from a DHCP server.

The eth1 interface is the LAN interface and is configured to give IP addresses on the 192.168.1.x subnet. The wireless router itself is reachable from the LAN interface at the 192.168.1.1.

## <a name="apu"/> PC Engines APU 2D

APU boards are manufactured and sold by PC Engines. Boards are based on AMD Bobcat low consumption CPU. The boards and other components (enclosures, power supplies, wireless cards, CompactFlash cards, etc) are sold separately, although some retailers sell pre-build kits.

A picture of one of the APU WTPs in our lab is reported below. Notice how they are equipped with two Wireless 802.11n NICs, hence the reason for the four antennas.

![PC Engines APU WTP](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/wtp_apu.jpg)

The EmPOWER firmware downloaded from the releases section:

* [openwrt-x86-64-combined-squashfs.img](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-x86-64-combined-squashfs.img)

The easiest method of installation for ALIX boards is to use the `dd` command. Notice that after you do this the first time you can also update the firmware using the router web interface. Please refer to the flashing procedure for ALIX boards for the detailed instructions.

Notice that in the APU the ethernet interface order is reversed and that the eth0 interface is the one next to the serial interface.

## <a name="wdr4300"/> TP-Link WDR 4300

The TP-Link WDR4300 is a commercial WiFi router equipped with two 802.11n interfaces and Gigabit Ethernet. The router supports Dual-Stream (2x2) on the 2.4 GHz Band and Triple-Stream (3x3) on the 5 GHz Band.

A picture of one of the WDR4300 WTPs in our lab is reported below.

![TP-Link WDR4300 WTP](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/wtp_wdr4300.jpg)

The EmPOWER firmware can be uploaded directly from the router web interface. Notice that two different firmwares are available in our releases section:

* [openwrt-ar71xx-generic-tl-wdr4300-v1-squashfs-factory.bin](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-ar71xx-generic-tl-wdr4300-v1-squashfs-factory.bin), this must be used only for upgrading from the stock firmware to the empower firmware.
* [openwrt-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-ar71xx-generic-tl-wdr4300-v1-squashfs-sysupgrade.bin), this can be used to re-flash a router that is already using the EmPOWER firmware, for example, because you were to reset to the initial configuration or because a new version of the firmware has been released.

## <a name="wndr4300"/> Netgear WNDR 4300

The Netgear WNDR 4300 is a commercial WiFi router equipped with two 802.11n interfaces and Gigabit Ethernet. The router supports Dual-Stream (2x2) on the 2.4 GHz Band and Triple-Stream (3x3) on the 5 GHz band.

A picture of one of the WNDR 4300 WTPs in our lab is reported below.

![Netgear WNDR 4300](https://raw.githubusercontent.com/wiki/5g-empower/5g-empower.github.io/figures/wtp_wndr4300.jpg)

The EmPOWER firmware can be uploaded directly from the router web interface. Notice that two different firmwares are available in our releases section:

* [openwrt-ar71xx-nand-wndr4300-ubi-factory.img](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-ar71xx-nand-wndr4300-ubi-factory.img), this must be used only for upgrading from the stock firmware to the empower firmware.
* [openwrt-ar71xx-nand-wndr4300-squashfs-sysupgrade.tar](https://github.com/5g-empower/empower-openwrt-15.05/releases/download/v20170803/openwrt-ar71xx-nand-wndr4300-squashfs-sysupgrade.tar), this can be used to re-flash a router that is already using the EmPOWER firmware, for example, because you were to reset to the initial configuration or because a new version of the firmware has been released.