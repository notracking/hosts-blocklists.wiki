## Pre note
Even though Pi-Hole can be used, by default their filtering system is technically inferior compared to others because they are not using the dnsmasq configuration features for domain remapping (address= rules), see for [details here](https://github.com/pi-hole/pi-hole/blob/1e87850952b6d886674b487f57e47fae1c20dc8a/gravity.sh#L338). However, it is still possible to make use of the Notracking blocklists by omitting the Pi-Hole GUI and configuring dnsmasq directly using a custom script (Pi-Hole is a graphical interface on top of dnsmasq).

In case you can do without a web-interface, it is strongly recommended to switch to [dnscrypt-proxy](https://github.com/DNSCrypt/dnscrypt-proxy) or a bare-bone dnsmasq installation for you network wide dns filtering.

## How to install using Pi-hole
In order to use the dnsmasq domain capabilities you should add your own `.conf` file in `/etc/dnsmasq.d/`. This way you can still use the notracking blocklists within Pi-hole. 

Please note that it is required to update the notracking lists automatically by using an external [daily cronjob](https://github.com/notracking/hosts-blocklists#automatic-update-and-whitelist-script) (instructions inside). It's also recommended to remove all default Pi-hole lists, since these are already included in our list in a more efficient manner.

 - Add (and edit) the following lines to `/etc/dnsmasq.d/99-notracking-lists.conf`
```
conf-file=/path/to/domains.txt
addn-hosts=/path/to/hostnames.txt
```
 - Remove the default Pi-hole lists in `/etc/pihole/adlists.list`
 - Update Pi-hole `pihole -g`
 - Add a [daily cronjob](https://github.com/notracking/hosts-blocklists#automatic-update-and-whitelist-script) to automatically update