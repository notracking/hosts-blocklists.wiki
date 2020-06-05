## How to install using dnsmasq

 - Download the following file (or use a daily cronjob to do it automatically)
```
https://github.com/notracking/hosts-blocklists/raw/master/dnsmasq/dnsmasq.blacklist.txt
```
 - Add the following lines to your dnsmasq.conf
```
conf-file=/path/to/dnsmasq.blacklist.txt
```
 - Restart dnsmasq (reload will **not** update list changes) `sudo service dnsmasq restart`