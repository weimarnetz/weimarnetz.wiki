# WLAN-BUW

*Da hängt ja ein stadtweiter Layer2-Switch in der Luft rum!*

- offene SSID die parallel zu eduroam ausgestrahlt wird. Für VPN Zugang. Kein Internet. Private IPv4 IPs aus /16. 
- in jedem Unigebäude in Weimar sowie Projekt Eins. 

Idee: Router scannt automatisch nach SSID und richtet alles ein. Für Dualbandgeräte als Backbone über 5GHz nutzbar. Wireguard Tunnel bis in die m18. 

Implementierung: 

- `wan` ist halt das 5GHz WLAN im Client-Modus. VPN Adresse wäre Wireguard Endpunkt in der m18. 
- ffwizward überschreibt grad die Konfiguration dafür. 
    - `persist` option für uci? 
    - `mode` variable? 
- Autoconfig wäre großartig. Wäre auch prinzipiell möglich - entsprechender Code ist im Berliner Repository. 
- Sollte ein Knopf auf der Web-Oberfläche sein. 
- Benötigt aber funktionierende Wireguard-Tunnelinfrastruktur inklusive Key-Exchange (bzw. besser automatischer Freischaltung neuer Public-Keys). 

- Wenn das läuft wären das nur ein paar Zeilen Shellscript zur Einrichtung. 

Warum? 
- weil es geht! 
- hätten eine generelle Lösung für Freifunk im Uni-Dunstkreis. 
- Alle Nichtstudenten, die im Einzugsbereich wohnen hätten kostengünstige Möglichkeit für Internet. 
- Vermutlich einziger Projekt Eins Uplink. 
- Bauhausstr. 

Nachteil: 
- single point of VPN failure in der m18. 
- bestimmt irgendwo im kleingedruckten problematisch. 

