### Debugging _openfortivpn_

* Run _openfortivpn_ in verbose mode using command line option `-v`.
* Retrieve the _pppd_ log using command line option `--pppd-log`. Some issues are related to _pppd_ which is forked by _openfortivpn_.

### Reporting issues

* Create a new ticket under [Issues](https://github.com/adrienverge/openfortivpn/issues) instead of adding comments to existing issues. Similar symptoms do not necessarily mean identical causes.
* Specify the versions of the operating system and _openfortivpn_.
* Provide the verbose _openfortivpn_ output obtained with command line option `-v` and the _pppd_ log obtained with command line option `--pppd-log`. Remember to redact confidential information such as IP addresses.

### starting _openfortivpn_ as a system service

* `StandardOutput=` should redirect the output of _openfortivpn_ to a file.
* With `Type=simple` the PID of _openfortivpn_ should be known to _systemd_.
* `Restart=` can be used instead of `--persistent`.

### How to add specific routes using pppd

1. run `openfortivpn` with `--no-route` flag, or add `set-routes = 0` in your configuration file
2. create a ppp script when link is up: `sudo touch /etc/ppp/ip-up.d/fortivpn`
3. make it executable: `sudo chmod a+x /etc/ppp/ip-up.d/fortivpn`
4. add your own routes. I've decided to look up domains by their name:
```
    #!/bin/bash
    #
    # Whitelist here all domains that need to go through FortiVPN
    # Domains are separated by a space
    #
    domains='example.com example.fr'

    let ip
    for domain in $domains; do
      ip=`dig +short $domain | tail -n1`
      route add $ip dev ppp0
    done
```
5. check the created routes:
```
    $ route
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    default         192.168.10.254  0.0.0.0         UG    600    0        0 wlp3s0
    one.one.one.one *               255.255.255.255 UH    0      0        0 ppp0
    IP-OF-FIRST-DOMAIN *               255.255.255.255 UH    0      0        0 ppp0
    IP-OF-SECOND-DOMAIN *               255.255.255.255 UH    0      0        0 ppp0
    link-local      *               255.255.0.0     U     1000   0        0 br-cc6b09fa8986
    172.16.238.0    *               255.255.255.0   U     0      0        0 br-30ec352ff3e1
    172.17.0.0      *               255.255.0.0     U     0      0        0 docker0
    172.18.0.0      *               255.255.0.0     U     0      0        0 br-44b22a74e13d
    172.19.0.0      *               255.255.0.0     U     0      0        0 br-cc6b09fa8986
    172.20.0.0      *               255.255.0.0     U     0      0        0 br-2718c069c2ed
    192.168.10.0    *               255.255.255.0   U     600    0        0 wlp3s0
```
6. check your IP: https://duckduckgo.com/?q=what%27s+my+ip&t=lm&atb=v110-5_h&ia=answer It should be your regular IP, while you should have access to white-listed domains through the VPN.
