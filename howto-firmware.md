# Firmware basteln und Router von Hand aufsetzen zu Fuss. 

- Unsere Freifunk Firmware nutzt OpenWRT/LEDE als darunter liegende Linuxdistribution. Wir bauen darauf auf mit Paketen und Scripten, die für uns angepasst sind. Wir bauen diese Änderungen mit unseren Buildsystem zu Images, die man auf Routern installieren kann. Dieses HowTo erklärt wie man selbst alle notwendigen anpassungen vornehmen kann. 

- [Meshkit](https://meshkit.weimarnetz.de) baut fertige Images mit der letzten stabilen Version. 

### Warum? 

- Weil es Spass macht. Internet selber bauen mit Plasteroutern. Das hier sind die schmutzigen Details. 
- Die Entwicklerversion der Weimarnetz-Firmware ist grad etwas wilder Westen. Ziel ist es langfristig die Konfiguration auf ein `.json` zu reduzieren, was idealerweise überall erzeugt, editiert und geladen werden kann. Der Weg ist steiniger als gedacht. 
- Konkretes Ziel ist: Erstmal ein Release was funktioniert mit Luci. 
- Der Unterbau sollte aber nach Möglichkeit weitestgehend OpenWRT/LEDE Funktionalität nutzen und alle Konfigurationsmöglichkeiten sollten über [ubus](https://wiki.openwrt.org/doc/techref/ubus) (das impliziert auch uci) sowie über rpcd Scripte laufen. Ein ausführliches Tutorial gibt es [hier]
(https://wiki.onion.io/Tutorials/Contents#introduction-to-openwrt). 
- Damit haben wir eine JSON-RPC API für den Router und die Firmware die wir über [uhttpd-mod-ubus](https://blog.freifunk.net/2017/07/02/easy-ubus-daemons-rpcd/) von jedem Browser steuern können. 
- Idee: Berliner Firmware, die das grad Umsetzt für Weimar anzupassen. 

### Was gehört dazu? 
 
- [Firmware Builder](https://gitlab.bau-ha.us/weimarnetz/firmware)
- [Packagefeed](https://gitlab.bau-ha.us/weimarnetz/packages/) für unsere eigenen Pakete - insbesondere sind das: 
    - [weimarnetz-ffwizard](https://github.com/weimarnetz/weimarnetz/tree/ffwizard) ffwizard-Branch. Bleeding Edge. 
    - [weimarnetz-next](https://github.com/weimarnetz/weimarnetz/tree/NextRelease) - NextRelease-Branch. Stabile Features.
    - [luci-app-owm](https://gitlab.bau-ha.us/weimarnetz/packages/tree/master/utils/luci-app-own) - owm.lua für unsere Map
    - [luci-app-weimarnetz](https://gitlab.bau-ha.us/weimarnetz/packages/tree/master/utils/luci-app-weimarnetz) DEPRECATED - Settings für Weimarnetz.
    - [luci-app-ffwizard](https://gitlab.bau-ha.us/weimarnetz/packages/tree/master/utils/luci-app-ffwizard) - Möglicher Ersatz. 
    - vtun - VPN
    - olsrd-arproaming - https://gitlab.bau-ha.us/weimarnetz/olsrd-arproaming - kaputt, C. Richtiges Roaming für OLSR. Roaming Clients werden per HNA im Netz annonciert und TCP-Verbindungen düften nicht kaputt gehen. Vorrausetzung für einheitliche Roaming-SSID `weimar.freifunk.net`. 
 
Zusätzlich nutzen wir noch folgende Pakete von Luci und OpenWRT: 

- Basics: 
    - hostapd-mini - für WLAN-AP zuständig. 
    - kmod-ipt-nat - NAT-Unterstützung auf dem Router. 
    - dnsmasq - DHCP&DNS Server 
    - rpcd-mod-iwinfo - `ubus call iwinfo` 
    - rpcd - [Docs](https://wiki.openwrt.org/doc/techref/ubus#rpcd) 
    - uhttpd - Webserver 
    - uhttpd-mod-ubus - ubus JSON-RPC Web-API. 
    - iw - Wireless Info. 
    - [freifunk-common](https://github.com/openwrt/luci/tree/master/contrib/package/freifunk-common/files) - `neigh.sh`, `ffdzero`, OLSR-Watchdog Cronjob. 

- Shaping mit sqm-scripts (tc + sched-cake)
    - kmod-sched-cake - [Intro](https://www.bufferbloat.net/projects/codel/wiki/Cake/)
    - kmod-ifb - Für das Shapen von eingehenden Traffic. Download-Limit. 
    - sqm-scripts - `/etc/config/sqm` - [Docs](https://wiki.openwrt.org/doc/uci/sqm)


- Optionale Tools für 8MB+ Geräte. 
    - mtr - Traceroute + Ping. Praktisch um zu Schauen wo es klemmt auf einer Verbindung. 
    - iperf - Speedtest. Router A: `iperf -s`, Router B: `iperf -c A` 


- [Luci](https://github.com/openwrt/luci/wiki)
    - luci-mod-admin-full - Luci 
    - luci-mod-freifunk - Freifunk Addons basierend auf MeshKit-Firmware. 
    - luci-app-olsr - OLSR Info für Luci. 
    - luci-app-olsr-services - OLSR Dienste Plugin für Luci. 
    - luci-theme-bootstrap - CSS-Theme. 
    - luci-i18n-base-de
    - luci-i18n-base-en
    - luci-i18n-olsr-de
    - luci-i18n-olsr-en

- [olsrd](https://github.com/OLSR/olsrd)
    - [olsrd-mod-arprefresh](https://github.com/OLSR/olsrd/blob/master/lib/arprefresh/README_ARPREFRESH)
    - [olsrd-mod-jsoninfo](https://github.com/OLSR/olsrd/blob/master/lib/jsoninfo/README_JSONINFO)
    - [olsrd-mod-txtinfo](https://github.com/OLSR/olsrd/blob/master/lib/txtinfo/README_TXTINFO)
    - [olsrd-mod-nameservice](https://github.com/OLSR/olsrd/blob/master/lib/nameservice/README_NAMESERVICE)
    - [olsrd-mod-watchdog](https://github.com/OLSR/olsrd/blob/master/lib/watchdog/README_WATCHDOG) - es gibt in freifunk-common ein kleines [Check-Script](https://github.com/openwrt/luci/blob/master/contrib/package/freifunk-common/files/usr/sbin/ff_olsr_watchdog) dafür. 
    - [olsrd-mod-dyn-gw](https://github.com/OLSR/olsrd/blob/master/lib/dyn_gw/README_DYN_GW)

- VPN
    - kmod-wireguard - Work in Progress. [Wireguard](https://www.wireguard.com/). 
    - wireguard
    - vtun - vtun. Momentaner VPN.  


## Firmware bauen. 

Siehe auch: https://gitlab.bau-ha.us/weimarnetz/firmware/

```bash

# Abhängigkeiten (für Debian/Ubuntu) 

$ sudo apt-get install sudo git subversion build-essential libncurses5-dev zlib1g-dev \
    gawk unzip libxml-perl flex wget gawk libncurses5-dev gettext \ 
    quilt python libssl-dev rsync 

# Repo Klonen

$ git clone https://gitlab.bau-ha.us/weimarnetz/firmware/

$ cd firmware 

# Hier sind die wichtigsten Parameter: 

$ cat config.mk
..
TARGET=ar71xx
PACKAGES_LIST_DEFAULT=weimarnetz-next weimarnetz
LEDE_SRC=git://git.lede-project.org/source.git
LEDE_COMMIT=HEAD

# wenn man den 17.01 branch haben will, andere feeds.conf etc.pp
$ git checkout lede-17.01 

# bauen 
$ make TARGET=ar71xx -j$(nproc) 

# Fertige Images sind in `firmware/firmwares/<version>/...`
```
## Lokale Änderungen einbauen 

- Im firmware Verzeichnis `feeds.conf` editieren und `packages_weimar` zur lokalen git-Arbeitskopie ändern: 


Package Repository clonen: 

    $ git clone https://gitlab.bau-ha.us/weimarnetz/packages.git 

feeds.conf im firmware-Verzeichnis: 
```
# Symlink für Pakete
src-link packages_weimar /home/user/weimarnetz/packages

# Alternativ: lokale git Kopie wird genutzt für Pakete
src-git packages_weimar /home/user/weimarnetz/packages
# verweis zu einem git-repo 
src-git packages_weimar https://gitlab.bau-ha.us/weimarnetz/packages.git

# Zusätzlich: Auswahl nach branch oder hash 
src-git packages https://github.com/reponame/packages.git;special_branch
src-git packages https://github.com/reponame/packages.git^commithash
```


    $ make clean && make -j$(nproc) 

# LEDE `menuconfig` settings & Pakete ändern / hinzufügen / eigene Builds. 

- Paketfeeds gibt es über `feeds.conf`
    - weimarnetz/packages 
    - openwrt/packages
    - openwrt/luci 
    - openwrt/routing 

- Paket muss in der `.config` enthalten sein: 
    - `configs/common.config` alles was nicht spezifisch für eine Plattform ist. 
    - `configs/ar71xx.config` Flags für ar71xx 

- Pakete können unter `packages` beliebig zusammengestellt werden. `weimarnetz` und `weimarnetz-next` sind nur 2 Paketlisten mit einen unterschiedlichen weimarnetz-Paket aus dem packages-Feed. 
    
## Beispiel 

Baue die Wireguard-Pakete und kmods mit:  

```
# firmware/configs/common.config: 
...
CONFIG_PACKAGE_wireguard=m
CONFIG_PACKAGE_wireguard-tools=m
CONFIG_PACKAGE_kmod-wireguard=m
...
```

In eine neue oder alte Paketliste eintragen. 

    # Images nur für neue Paketliste bauen
    $ make PACKAGES_LIST_DEFAULT=wireguard -j$(nproc) 

```
$ cd firmware/packages
$ cp weimarnetz.txt wireguard.txt 
$ cp weimarnetz_4MB.txt wireguard_4MB.txt 
# firmware/packages/wireguard.txt 
...
# VPN
kmod-wireguard
wireguard
# vtun 

```
