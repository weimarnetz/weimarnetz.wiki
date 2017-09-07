# Firmware basteln und Router von Hand aufsetzen zu Fuss. 

- Firmware wie? wo? was? 
- Firmware bauen 
- Firmware einrichten 

## Wie? Wo? Was? 

- [Meshkit](https://meshkit.weimarnetz.de) baut fertige Images mit der letzten stabilen Version. 

### Warum? 

- Das hier ist grad etwas wilder Westen. Ziel ist es langfristig die Konfiguration auf ein `.json` zu reduzieren, was idealerweise überall erzeugt, editiert und geladen werden kann. Der Weg ist steiniger als gedacht. 
- ...aber erstmal ein Release mit luci was funktioniert. Der Unterbau sollte aber nur mit [ubus](https://wiki.openwrt.org/doc/techref/ubus) über rpcd laufen. Ein ausführliches Tutorial gibt es [hier](https://wiki.onion.io/Tutorials/Contents#introduction-to-openwrt). 
- Idee: Berliner Firmware für Weimar anzupassen. 

### Was gehört dazu? 
 
- Firmware Builder 
- Packagefeed - https://gitlab.bau-ha.us/weimarnetz/packages/blob/master/utils/weimarnetz-ffwizard/Makefile
    - weimarnetz-ffwizard - https://github.com/weimarnetz/weimarnetz/ - ffwizard-Branch
    - weimarnetz-next - NextRelease-Branch 
    - luci-app-owm - owm.lua
    - luci-app-weimarnetz
    - vtun
    - olsrd-arproaming - https://gitlab.bau-ha.us/weimarnetz/olsrd-arproaming - kaputt, C. 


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
-kmod-ppp
-ppp
-ppp-mod-pppoe
-wpad-mini
-wpad 
-firewall

# Defaults
hostapd-mini
kmod-ipt-nat

# Common
dnsmasq
#iwinfo
#libiwinfo-lua
rpcd-mod-iwinfo
rpcd

# GUI-basics
uhttpd
uhttpd-mod-ubus
luci-mod-admin-full
luci-mod-freifunk
luci-app-olsr
luci-app-olsr-services
luci-app-owm
luci-app-owm-cmd
luci-theme-bootstrap
# GUI addon
#luci-i18n-base-de
#luci-i18n-base-en
#luci-i18n-olsr-de
#luci-i18n-olsr-en

# OLSR
olsrd
olsrd-mod-arprefresh
olsrd-mod-jsoninfo
olsrd-mod-txtinfo
olsrd-mod-nameservice
olsrd-mod-watchdog
olsrd-mod-dyn-gw

# Weimarnetz
weimarnetz-ffwizard
#luci-app-weimarnetz
#kmod-sched-cake
#kmod-ifb
#sqm-scripts
iw

# HERE! 
# VPN
kmod-wireguard
wireguard
# vtun 

```
