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

[Ausführliches Tutorial zum OpenWRT/LEDE Boot Prozess](https://clockworkbird9.wordpress.com/2016/09/29/openwrtlede-system-boot-sequence/) und der Eintrag im OpenWRT-Wiki: [The Boot Process](https://wiki.openwrt.org/doc/techref/process.boot)

### Firstboot und Konfiguration des Routers.  

Für uns relevant sind die Scripte in `/etc/uci-defaults` im `weimarnetz` Paket ([Source](https://github.com/weimarnetz/weimarnetz/tree/ffwizard/files/etc/uci-defaults)) die beim **ersten** Boot ausgeführt werden und dann gelöscht werden. 

- [10-ffwizard-defaults.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/10-ffwizard-defaults.sh) 
    - Importiert die Defaults für den ffwizard nach `/etc/config/ffwizard` 
    - Vorhandene Einstellungen in `/etc/config/ffwizard` werden **nicht** überschrieben. 

- [11-migrate-meshwizard.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/11-migrate-meshwizard.sh)
    - **No-Op** im Moment. Eventuell notwendig für Meshkit, da Einstellungen vom MeshKit in `/etc/config/meshwizard` stehen.

- [12-migrate-system](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/12-migrate-system.sh) 
    - Update-Funktion für alte Firmwares. Holt die Settings aus `/etc/config/system` und schreibt sie nach `/etc/config/ffwizard` 
    - Nutzt die UCI-Script API aus `/lib/functions.sh`. [Docs](https://wiki.openwrt.org/doc/devel/config-scripting).

- [20-autoconf.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/20-autoconf.sh) 
    - **Aktiviert den ffwizard** durch setzen von 2 UCI-Variablen: `ffwizard.settings.firstboot=1` und `ffwizard.settings.enabled=1`

- [30-freifunk.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/30-freifunk.sh) 
    - Setzt das Profil für Weimarnetz in `/etc/config/profiles`. Wird von luci-mod-freifunk genutzt. 
    - **Defaults** für API-Urls wie Registrator, OpenWifiMap

## Wie funktioniert der ffwizard? 

### Boot 

Es gibt 2 Initscripte `/etc/init.d/ffwizard` und `/etc/init.d/ffwizard_autoconf` 


- [ffwizard](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/init.d/ffwizard
) 
    - Wenn `ffwizard.settings.enabled=1` startet `/usr/sbin/ffwizard` der alle Scripte der Reihe nach in `/usr/lib/ffwizard.d` ausführt. [Source](https://github.com/weimarnetz/weimarnetz/tree/ffwizard/files/usr/lib/ffwizard.d)
    - Setzt wieder `ffwizard.settings.enabled=0` 
    - **Läuft nur bei erstem Boot automatisch** 
    - procd Service Trigger für Änderungen an `/etc/config/ffwizard`  

- [ffwizard_autoconf](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/init.d/ffwizard_autoconf
) 
    - Fügt vorhandene Ethernet und Wifi-Interfaces zu `/etc/config/ffwizard` hinzu.  
    - procd Service Trigger für Änderungen an `/etc/config/ffwizard`. 

### Scripte in `/usr/lib/ffwizard.d` 

Das neue `apply_profile.code`. 

Die Idee ist möglichst viel über Uci-Variablen zu konfigurieren. Nutzt die OpenWRT/LEDE APIs für Uci Konfiguration in Shellscripten. 

#### Beispiel

```bash
#!/bin/sh 

. /lib/functions.sh 

# callback funktion 
setup_system() {
   # die uci section um die es geht. 
   local cfg="$1"

   echo "...working on $cfg"
}

# uci variablen 
#

# lade /etc/config/ffwizard 
config_load ffwizard 

# Variable "$hostname" auf Attribut von ffwizard.settings.hostname setzen. 
# Wenn leer ist die Variable nicht gesetzt. "LEDE" ist der Default-Wert. 
config_get hostname settings hostname "LEDE"


# Analog für $nodenumber 
config_get nodenumber settings nodenumber

# callbacks 
#

# /etc/config/system laden 
config_load system

# für jede section von system.system die Funktion setup_system() aufrufen. 
# Sectionsname ist $1
config_foreach setup_system system
```
 

[Docs](https://wiki.openwrt.org/doc/devel/config-scripting) für `/lib/functions.sh` 
[Source](https://github.com/lede-project/source/blob/master/package/base-files/files/lib/functions/network.sh) für `network.sh` 


- [10-system.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/usr/lib/ffwizard.d/10-system.sh)
   - Hostname, sysctl, Zeitzone etc.pp 
- [20-network.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/usr/lib/ffwizard.d/20-network.sh)
   - IP-Konfiguration, WLAN, Interfaces 
- [30-olsrd.ipv4.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/usr/lib/ffwizard.d/30-olsrd.ipv4.sh)
   - OLSRv4 
- [60-dhcp.sh](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/usr/lib/ffwizard.d/60-dhcp.sh)
   - dnsmasq, hosts-Files, DNS. 


## Wie funktioniert die Konfiguration? 

### Registrator 

### System 

### dnsmasq 

### OLSR 

### VPN 



## ubus 

## Luci 
