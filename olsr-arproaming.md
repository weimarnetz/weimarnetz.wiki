# ARP-Roaming mit OLSR

# Testen 

- Plugin in Firmware integrieren
    - `feeds.conf` anpassen - `packages_weimar` muss als erstes in der Liste stehen
    - `configs/common.config` muss `CONFIG_PACKAGE_olsrd-mod-arproaming=m` haben
    - `packages/weimarnetz.txt` braucht `olsrd-mod-arproaming` Eintrag 

- In der Firmware: 
    - `/etc/config/ffwizard` -> `option roaming 1` und nochmal `ffwizard` ausführen -> Plugin ist in OLSR config
    - `/etc/config/olsrd` prüfen sowie die erstellte olsrd Konfigurationsdatei 

# TODO 

- nur `.ipk` bauen lassen -> normales LEDE nehmen, `packages_weimar` feed hinzufügen
- Binärkompatibilität??? 
- Eventuell olsr komplett updaten... 


# Links

- verbastelter Source: 
    - https://gitlab.bau-ha.us/weimarnetz/olsrd-arproaming
    - LEDE Paket: https://github.com/weimarnetz/packages/blob/master/routing/olsrd/Makefile 
        - `olsrd-mod-arproaming`


Links: 

- Bastians Ansatz: http://lists.freifunk.net/pipermail/firmware-devel-freifunk.net/2015-February/000186.html
    - siehe https://github.com/bittorf/kalua - für Details müssten wir Bastian nochmal fragen. 

- Originale Idee/Seite (Freifunk Chemnitz ~2011): http://olsr-arproaming.sourceforge.net/
    - Basics: http://olsr-arproaming.sourceforge.net/details.html
    - http://blog.benny-baumann.de/?p=1054

- https://niccokunzmann.github.io/blog/2017-03-25/olsr-roaming-with-arp-spoofing
- ML-Thread: https://lists.berlin.freifunk.net/pipermail/berlin/2017-March/035415.html


- babel/gluon l3roamd Konzepte (IPv6 only): 
    - http://l3-freifunk.readthedocs.io
    - https://nilsschneider.net/2016/04/10/babel-in-gluon.html

Idee für Weimar: 

Erstmal IPv4 only, eventuell nl80211 Netlink Code aus l3roamd leihen und schnelligkeit der HNAs verbessern. Nur ein HNA senden, wenn wirklich Roaming stattfindet. Erstmal alles verstehen.