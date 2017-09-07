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

