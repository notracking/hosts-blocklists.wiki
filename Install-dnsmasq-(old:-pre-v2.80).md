## How to install using dnsmasq
This is for dnsmasq versions below v2.80, newer versions should use [this](https://github.com/notracking/hosts-blocklists/raw/master/dnsmasq/dnsmasq.blacklist.txt) version of the list.

It's important to use both `domains.txt` and `hostnames.txt` simultaneously in dnsmasq to get full coverage!

 - Download the following two files (or use a daily cronjob to do it automatically)
```
https://raw.githubusercontent.com/notracking/hosts-blocklists/master/hostnames.txt
https://raw.githubusercontent.com/notracking/hosts-blocklists/master/domains.txt
```
 - Add the following lines to your dnsmasq.conf
```
conf-file=/path/to/domains.txt
addn-hosts=/path/to/hostnames.txt
```
 - Restart dnsmasq (reload will **not** update list changes) `sudo service dnsmasq restart`

## Automatic update and whitelist script
For automatic updates and whitelisting on Debian based systems you can use the [notracking update script](https://raw.githubusercontent.com/notracking/hosts-blocklists-scripts/master/notracking_update) as a daily cronjob (detailed instructions inside).