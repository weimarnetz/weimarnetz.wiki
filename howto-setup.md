# Image auf dem Router

Was passiert wenn das Image auf dem Router läuft? Wie kann ich den Router konfigurieren? Wie kann ich das eine UI umsetzen? 

### Image lokal mounten. 

Das rootfs liegt in einem Squashfs-Image was man auch lokal mounten kann und ansehen kann:  

```bash
$ pwd
~/firmware/firmwares/beta+lede-r4753-2f0a8558be/master/ar71xx/weimarnetz
$ find . -name "*generic*root*"
./lede-snapshot-beta+lede-r4753-2f0a8558be-ar71xx-generic-root.squashfs
$ mkdir /tmp/img
$ sudo mount lede-snapshot-beta+lede-r4753-2f0a8558be-ar71xx-generic-root.squashfs /tmp/img
$ ls /tmp/img/etc/uci-defaults | cat
00_uhttpd_ubus
03_network-switchX-migration
03_network-vlan-migration
04_led_migration
09_fix-checksum
09_fix-seama-header
10-ffwizard-defaults.sh
10_migrate-shadow
11-migrate-meshwizard.sh
11_migrate-sysctl
12-migrate-system.sh
12_network-generate-ula
13_fix_group_user
20-autoconf.sh
20_migrate-feeds
30-freifunk.sh
30_luci-theme-bootstrap
30_uboot-envtools
40_luci-olsr
50_luci-mod-admin-full
freifunk
odhcpd.defaults
owm
```



## Was passiert nach dem flashen? 


[Ausführliches Tutorial zum OpenWRT/LEDE Boot Prozess] und der Eintrag im OpenWRT-Wiki:
 (https://clockworkbird9.wordpress.com/2016/09/29/openwrtlede-system-boot-sequence/)
[The Boot Process](https://wiki.openwrt.org/doc/techref/process.boot)

### Firstboot und Konfiguration des Routers.  

Für uns relevant sind die Scripte in `/etc/uci-defaults` im `weimarnetz` Paket ([Source])(https://github.com/weimarnetz/weimarnetz/tree/ffwizard/files/etc/uci-defaults) die beim **ersten** Boot ausgeführt werden und dann gelöscht werden. 


## Wo ist die Konfiguration? 

## Wie funktioniert die Konfiguration? 

### Registrator 

### System 

### dnsmasq 

### OLSR 

### VPN 



## ubus 

## Luci 
