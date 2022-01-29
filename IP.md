Current IP address in Linux:


While logged into any shell or its equivalant GUI the applicable local address
could be any number objects.

Below are all forms of trying to get at the host name and IP address or more
generally the effective address of the host machine we are logged into.


`ip a|grep inet`   

`ifconfig interface_name inet` displays the IPv4 of the interface. (does not work!!)

ifconfig -a
ip addr (ip a)
hostname -I | awk '{print $1}'
ip route get 1.2.3.4 | awk '{print $7}'
nmcli -p device show

<a href="https://opensource.com/article/18/5/how-find-ip-address-linux">
  Sourced from here
</a>
curl ifconfig.me
curl -4/-6 icanhazip.com
curl ipinfo.io/ip
curl api.ipify.org
curl checkip.dyndns.org
dig +short myip.opendns.com @resolver1.opendns.com
host myip.opendns.com resolver1.opendns.com
curl ident.me
curl bot.whatismyipaddress.com
curl ipecho.net/plain
curl -s http://tnx.nl/ip
curl -s https://checkip.amazonaws.com
curl -s api.infoip.io/ip
curl -s ip.appspot.com
wget -O - -q https://icanhazip.com/


This must be inspected:
https://www.computernetworkingnotes.com/linux-tutorials/network-configuration-files-in-linux-explained.html#:~:text=To%20store%20IP%20addresses%20and,sysconfig%2Fnetwork%2Dscripts%20directory.

So we can insert a script which would update Enviromental varaible

The virtual file at /proc/*/net cotains the IP addresses and conections details
per socket.
# source https://gist.github.com/jkstill/5095725  best explanation

https://unix.stackexchange.com/questions/8518/how-to-get-my-own-ip-address-and-save-it-to-a-variable-in-a-shell-script#

https://unix.stackexchange.com/questions/365225/how-to-get-the-ipv4-address-for-an-interface-from-proc
using awk:-->
awk '/32 host/ { print f } {f=$2}' /proc/net/fib_trie | sort | uniq | grep -v 127.0.0.1
https://pet2cattle.com/2021/07/bash-netstat-ss-listen-tcp-alternative

https://gist.github.com/Reboare/2e0122b993b8557935fd37b27436f8c2

https://matt.sh/netmatt
