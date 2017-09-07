# usbstorage (ext4) + squid 

- Kunstfest Weimar Setup. 

```
# packages/kunstfest.txt 
-kmod-ppp
-ppp
-ppp-mod-pppoe
-wpad
-wpad-mini
-firewall
-freifunk-firewall

hostapd-mini
tc
kmod-ipt-nat
kmod-sched-cake
kmod-ifb
sqm-scripts

# Common
dnsmasq
libiwinfo-lua
rpcd-mod-iwinfo

# GUI
luci-mod-admin-full
luci-mod-freifunk
luci-theme-bootstrap
luci-app-olsr
luci-app-olsr-services
uhttpd

# owm 
iwinfo
libiwinfo-lua
luci-app-owm
luci-app-owm-cmd

# OLSR
olsrd
olsrd-mod-arprefresh
olsrd-mod-jsoninfo
olsrd-mod-nameservice
olsrd-mod-txtinfo
olsrd-mod-dyn-gw

# VPN
vtun

# github.com/weimarnetz/weimarnetz
weimarnetz-next
kmod-fs-ext4
squid
kmod-usb-storage
kmod-scsi-core
kmod-usb-ohci
kmod-usb2
usbutils
block-mount
```
# UCI 

```
root@dnt-theaterplatz-a:~ :) cat /etc/config/fstab 
config mount
        option enabled '1'
        option device '/dev/sda1'
        option fstype 'ext4'
        option enabled_fsck '1'
        option target '/tmp/squid'
```

```
root@dnt-theaterplatz-a:/etc/squid :) cat squid.conf 
acl localnet src 10.0.0.0/8
acl localnet src 172.16.0.0/12
acl localnet src 192.168.0.0/16
acl localnet src fc00::/7
acl localnet src fe80::/10

acl ssl_ports port 443

acl safe_ports port 80
acl safe_ports port 21
acl safe_ports port 443
acl safe_ports port 70
acl safe_ports port 210
acl safe_ports port 1025-65535
acl safe_ports port 280
acl safe_ports port 488
acl safe_ports port 591
acl safe_ports port 777
acl connect method connect

http_access deny !safe_ports
http_access deny connect !ssl_ports

http_access allow localhost manager
http_access deny manager

http_access deny to_localhost

http_access allow localnet
http_access allow localhost

http_access deny all

refresh_pattern ^ftp: 1440 20% 10080
refresh_pattern ^gopher: 1440 0% 1440
refresh_pattern . 14400 20% 43200

#range_offset -1

access_log /tmp/squid/access_log 
cache_log /dev/null
cache_store_log stdio:/dev/null
logfile_rotate 0
cache allow all
logfile_daemon /dev/null
maximum_object_size 150 MB
cache_mem 32 MB

# cache_dir aufs Directory-Name Mbytes L1 L2 [options]
cache_dir aufs /tmp/squid/cache 3600 16 512

http_port 3128 intercept
```

```
root@dnt-theaterplatz-a:/etc/hotplug.d/iface :) cat 05-netfilter 
#!/bin/sh
# shellcheck disable=SC2039

. /lib/functions.sh
. /lib/functions/network.sh

log() {
        logger -s -t hotplug_05_netfilter-wan "$@"
}

up_rules() {
        local iface="$1"
        local dev="$2"

        log "$ACTION: $1 $2"  
 
        case "$iface" in
                wan)
                        # mss clamping 
                        iptables -t mangle -A POSTROUTING -p tcp \
                                --tcp-flags SYN,RST SYN -o "$dev" \
                                -j TCPMSS --clamp-mss-to-pmtu
                        # nat
                        iptables -t nat -A POSTROUTING -o "$dev" -j MASQUERADE
                        # forbid access to wan subnet (e.g. fritzbox of user)
                        [ "$(uci_get meshnode wan restrict)" -eq 1 ] && {
                                network_get_subnets wan_subnet  "$iface"
                                network_get_subnets6 wan_subnet6 "$iface" 
                                [ -n "$wan_subnet" ]  && {
                                        iptables -N paranoia-local
                                        iptables -A paranoia-local \
                                                -s "$wan_subnet" -i "$dev" -j REJECT
                                        iptables -A FORWARD \
                                                -j paranoia-local
                                }
                                [ -n "$wan_subnet6" ] && { 
                                        ip6tables -N paranoia-local6
                                        ip6tables -A paranoia-local6 \
                                                -s "$wan_subnet6" -i "$dev" -j REJECT
                                        ip6tables -A FORWARD \
                                                -j paranoia-local6
                                } 
                        }
                        # no internet without vpn
                        [ "$(uci_get meshnode vpn disabled)" -eq 0 ] && {
                                iptables -N paranoia-vpn
                                iptables -A paranoia-vpn -i wlan+ -o "$dev" -j REJECT
                                iptables -A paranoia-vpn -i br-vap -o "$dev" -j REJECT
                                iptables -A FORWARD -j paranoia-vpn
                        }
                ;;
                vpn)
                        # mss clamping 
                        iptables -t mangle -A POSTROUTING -p tcp \
                                --tcp-flags SYN,RST SYN -o "$dev" \
                                -j TCPMSS --clamp-mss-to-pmtu
                        # nat
                        iptables -t nat -N natvpn
                        iptables -t nat -A natvpn -s 10.63.0.0/16 -j RETURN
                        #iptables -t nat -A natvpn -s 100.64.0.0/10 -j RETURN
                        iptables -t nat -A natvpn -j MASQUERADE
                        iptables -t nat -A POSTROUTING -o "$dev" -j natvpn
                ;;
                vap)
                        # kunstfest
                        iptables -t nat -A PREROUTING -i br-vap -p tcp --dport 80 -j DNAT --to 10.63.68.97:3128
                ;;
 
        esac
}

```