# Image auf dem Router

Wie bekomm ich das Image auf den Router? Was passiert wenn das Image auf dem Router läuft? Wie kann ich den Router konfigurieren? Wie kann ich selbst etwas ändern und hinzufügen. 

## Das Firmware-Image. 

- Es gibt sysupgrade und factory Images. [Docs](https://wiki.openwrt.org/doc/techref/sysupgrade)
   - sysupgrade, wenn bereits OpenWRT/LEDE läuft. Mit `sysupgrade -n` können vorhandene Einstellungen gelöscht werden. Einstellungen bleiben sonst erhalten. In `/lib/upgrade/keep.d/*` konfigurierbar. 
   - factory, für das flashen von neuen Routern. TP-Link hat teilweise ein Problem mit zu langen Dateinamen. Dann einfach das Image unbennen vor dem flashen. 

## Das Image erkunden 

### squashfs Dateisystem mounten. 

Das Squashfs ist readonly und stark komprimiert. Auf dem freien Platz gibt es ein jffs2 wo z.B. vermerkt ist, dass etwas gelöscht wurde. Das jffs2 ist als overlay über das squashfs gemountet. 

Das originale Squashfs ist unter `/rom` erreichbar. 

    # ls /rom/etc/uci-defaults


Kein Router zur Hand? Das rootfs liegt in einem Squashfs-Image was man auch lokal mounten kann und ansehen kann:  

```bash
$ pwd
~/firmware/firmwares/beta+lede-r4753-2f0a8558be/master/ar71xx/weimarnetz
$ find . -name "*generic*root*"
./lede-snapshot-beta+lede-r4753-2f0a8558be-ar71xx-generic-root.squashfs
$ mkdir /tmp/img
$ sudo mount lede-snapshot-beta+lede-r4753-2f0a8558be-ar71xx-generic-root.squashfs /tmp/img
$ ls /tmp/img/etc/uci-defaults | cat
00_uhttpd_ubus
...
10-ffwizard-defaults.sh
..
11-migrate-meshwizard.sh
11_migrate-sysctl
..
20-autoconf.sh
...
30-freifunk.sh
...
freifunk 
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

Aus den Paketen owm und Freifunk Common, kommen weitere `uci-defaults`-Scripte - eventuell noch weitere durch andere Pakete.  

- owm
    - setzt cronjob für OpenWifiMap 
- freifunk-common 
    - cronjob für olsr watchdog. 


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

**Scripte in `/usr/lib/ffwizard.d` müssen [idempotent](https://de.wikipedia.org/wiki/Idempotenz) sein**. `ffwizard` mehrfach ausführen muss immer das gleiche Ergebnis, basierend auf der Konfiguration erzeugen. 

#### UCI Api 

[Dokumentation für UCI](https://wiki.openwrt.org/doc/uci)

[Configuration in Scripts](https://wiki.openwrt.org/doc/devel/config-scripting)

![](https://wiki.openwrt.org/_media/media/doc/howtos/uci_prg_named.png)
![](https://wiki.openwrt.org/_media/media/doc/howtos/uci_prg_unmaned_an.png)

Ist ziemlich praktisch, wird z.B. in `/etc/uci-defaults/12-migrate.system` [Source](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/etc/uci-defaults/12-migrate-system.sh) genutzt. Dort mit Pattern Matching ist es etwas lesbarer. Ist eine praktische API. 

```bash 
#!/bin/sh

. /lib/functions.sh 

# wird für jede Konfigurationsektion aufgerufen
config_cb() {
    local type="$1"
    local name="$2"
    case "$type" in

	profile) 
                # wird für jede Option aufgerufen
		option_cb() {						 
			local option="$1" 
			local value="$2" 
			uci_set ffwizard settings "$option" "$value"
		}
		uci_remove system profile
	;;
	system)
		option_cb() {
			local option="$1"
			local value="$2"
                        # Hostname von system.system.hostname zu ffwizard.settings.hostname kopieren
			[ "$option" = "hostname" ] && {
				uci_set ffwizard settings hostname "$value"
			}
			[ "$option" = "latitude" -o "$option" = "longitude" -o "$option" = "location" ] && {
				uci_set ffwizard settings "$option" "$value"
			}
		}
		uci_remove system noswinstall 
	;;
        # clean up old sections. 
	weblogin|monitoring|fwupdate|admin|vpn)  
		uci_remove system "$type"
	;;
	*) 
		option_cb() { return; }
	;;
	esac
}

config_load system

uci_commit
``` 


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

Der Router ist über die LAN-Ports auf 192.168.1.1 erreichbar und verteilt DHCP-Leases an Clients. 

Es genügt die Knontennummer in `/etc/config/ffwizard` unter `node.nodenumber` einzutragen und `ffwizard` einzutippen für eine Konfiguration. 

    # uci set ffwizard.node.nodenumber=123
    # uci commit 
    # ffwizard 

Der Router ist dann über seine Weimarnetz-IP erreichbar und sollte auf dem LAN-Port bei einer erneuten DHCP-Anfrage die lokale Netzwerkadresse aus dem `10.63.0.0/16` Netz zurückgeben. 

### Logfiles, dmesg, logread 

- Scripte loggen mit `logger`

```bash
log() {
	logger -s -t hotplug_05_netfilter-wan "$@"
}  

log "hi from the hotplug script!"
```  

- `logread` 16kbyte Buffer der letzten logs. Kurz: `logread -f` für Live logs. 

-  Logbuffer erhöhren: `uci set system.@system[0].log_buffer_size=2048`


### IP-System 

```bash 
# . /usr/lib/weimarnetz/ipsystem.sh 
# node2nets_json 123
```

```json
{
  "node_net": "10.63.123.1/26",
  "wifi": "10.63.123.1/27",
  "lan": "10.63.123.33/28",
  "radio0_mesh": "10.63.123.48/32",
  "radio1_mesh": "10.63.123.49/32",
  "vpn": "10.63.123.62/32",
  "roaming_block": "100.64.0.1/10",
  "roaming_net": "100.65.121.0/24",
  "roaming_gw": "100.64.0.1",
  "roaming_dhcp_offset": "96511"
}
```

Wird in `/usr/lib/ffwizard.d/10-network.sh` benutzt. 

### Wireless + Interfaces 

- `/etc/config/wireless`
   - je 1xAP für je 2.4+5GHz - gleiche SSID
   - je 1xMesh für je 2.4+5GHz  
   - Auch über `/etc/config/ffwizard` konfigurierbar. `vap=0` -> kein AP, nur Mesh-Interfaces.

- `/etc/config/network` 
    - `vap` - Bridge über 2.4+5GHz WLAN - Access Point 
    - `radio_mesh0` - Mesh Network 2.4 / 5GHz 
    - `radio_mesh1` - Mesh Network 2.4 / 5GHz 
    - `vpn` - vtun Interface im Moment.



### Hotplug-Scripte (Firewall, VPN, etc.pp). 

[Source](https://github.com/weimarnetz/weimarnetz/tree/ffwizard/files/etc/hotplug.d/iface) 

Scripte in `/etc/hotplug.d/iface` werden ausgeführt wenn ein Interface startet oder runterfährt. Praktisch z.B. wenn `wan` aktiv wird, weil jemand ein Netzwerkkabel eingesteckt hat. Dann startet `90-vpn` im master-Branch das VPN. 

Firewall-Regeln werden so in `05-netfilter` ausgeführt, wenn das Interface auch verfügbar ist. 


### Registrator 

[Source](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/usr/sbin/registrator) - WIP

### VPN 

[Source](https://github.com/weimarnetz/weimarnetz/blob/ffwizard/files/lib/netifd/proto/vtun.sh) - netifd Proto - WIP

### Meshkit 

Meshkit legt in `/etc/config/meshwizard` die Einstellungen ab. 

- **Migrationsscript in `/etc/uci-defaults` um damit `/etc/config/ffwizard` zu konfigurieren fehlt**

```
etc/config » cat meshwizard
config system 'system'
        option hostname 'meshkittest'
        option conloglevel '8'
        option cronloglevel '9'
        option latitude '50.989530'
        option longitude '11.338675'
        option location 'Markstr. 18'

config public 'community'
        option name 'weimar'
        option nodenumber '565'
        option ipschema 'ffweimar'
        option wifimode 'hybrid'

config public 'contact'
        option nickname ''
        option name ''
        list homepage ''
        option mail ''
        option phone ''
        option note ''

config core 'luci_main'
        option mediaurlbase '/luci-static/bootstrap'

config netconfig 'netconfig'

config defaults 'ipv6'
        option enabled '0'

config general 'general'
        option sharenet '0'
        option localrestrict '0'
```


### dnsmasq 

### OLSR 





## ubus 

## Luci 
