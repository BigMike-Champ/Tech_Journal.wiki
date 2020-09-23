Used to scan hosts and networks:

URL OF GUIDE: https://nmap.org/book/port-scanning-options.html

* p: specify ports
* -sS: Stealth scan
* -Pn: Ping
* -T(1-5): Speed
* -O: operating system scan
* -il: specify a target list file.
## Run a script
nmap --script=_(script wanted)_   _target_

The options I used here for scripts were
* default
* auth
* exploit
* fuzzer

Url of choices: https://nmap.org/book/nse-usage.html