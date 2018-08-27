### Debugging _openfortivpn_

* Run _openfortivpn_ in verbose mode using command line option `-v`.
* Retrieve the _pppd_ log using command line option `--pppd-log`. Some issues are related to _pppd_ which is forked by _openfortivpn_.

### Reporting issues

* Create a new ticket under [Issues](https://github.com/adrienverge/openfortivpn/issues) instead of adding comments to existing issues. Similar symptoms do not necessarily mean identical causes.
* Specify the versions of the operating system and _openfortivpn_.
* Provide the verbose _openfortivpn_ output obtained with command line option `-v` and the _pppd_ log obtained with command line option `--pppd-log`. Remember to redact confidential information such as IP addresses.