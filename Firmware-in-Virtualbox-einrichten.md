# Firmware in Virtualbox einrichten 

- Aktuelle Firmware-Builds gibt es vom [Buildbot](https://buildbot.weimarnetz.de), aktuelle Builds finden sich [hier](https://buildbot.weimarnetz.de/builds)
- unter dem Target x86/64 gibt es 64-bit `.vdi` images mit squashfs oder ext4 Dateisystem, die man direkt in Virtualbox importieren kann. z.B. [hier](http://buildbot.weimarnetz.de/builds/brauhaus/brauhaus-beta-14-g42533d1%2Bopenwrt-r7798-97ae9e0ccb/x86/64/weimarnetz_x86/) 

## Image herunterladen und neue VM erstellen. 

Das `openwrt-x86-64-combined-squashfs.vdi` Image auf die lokale Festplatte herunter und dann in Virtualbox eine neue Virtuelle Machine erstellen und das Image als Festplatte hinzufügen. 

![](images/vbox-1.png)

## Jetzt das `.vdi` Image als Festplatte einbinden 

Es erscheint noch ein weiteres Fenster wo man das `.vdi` Image als Festplatte einbinden kann. 

![](images/vbox-2.png)

![](images/vbox-3.png)

![](images/vbox-4.png)

![](images/vbox-5.png)