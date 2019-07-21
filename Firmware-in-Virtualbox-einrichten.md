# Firmware in Virtualbox einrichten 

- Aktuelle Firmware-Builds gibt es vom [Buildbot](https://buildbot.weimarnetz.de), aktuelle Builds finden sich [hier](https://buildbot.weimarnetz.de/builds)
- unter dem Target x86/64 gibt es 64-bit `.vdi` images mit squashfs oder ext4 Dateisystem, die man direkt in Virtualbox importieren kann. z.B. [hier](http://buildbot.weimarnetz.de/builds/brauhaus/brauhaus-beta-14-g42533d1%2Bopenwrt-r7798-97ae9e0ccb/x86/64/weimarnetz_x86/) 

## Image herunterladen und neue VM erstellen. 

Das `openwrt-x86-64-combined-squashfs.vdi` Image auf die lokale Festplatte herunter und dann in Virtualbox eine neue Virtuelle Machine erstellen und das Image als Festplatte hinzufügen. 

![](images/vbox-1.png)

## Jetzt das `.vdi` Image als Festplatte einbinden 

Es erscheint noch ein weiteres Fenster wo man das `.vdi` Image als Festplatte einbinden kann. 

![](images/vbox-2.png)

## Netzwerk-Konfigurieren 

Das erste Netzwerk-Interface sollte ein Internes-Netzwerk oder ein Host-Only Netzwerk sein, das entspricht dem `lan` Netzwerk in OpenWrt was per default als `eth0` verfügbar ist. 

![](images/vbox-3.png)

Das zweite Interface sollte als NAT-Konfiguriert werden und erscheint als `eth1` in der VM und wird per Default dort dem `wan` Interface zugeordnet. So sollte man nach dem Booten Internet-Zugriff haben. 

![](images/vbox-4.png)

![](images/vbox-5.png)