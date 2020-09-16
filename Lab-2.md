Used Command:

Nmap -Pn -sS -T5  192.168.4.240/28 This does a scan of every host(PN) with a SYN scan(sS) at a high speed (T5) on the network provided.  

Some Parameters:
* iL: Uses a file of targets to scan
* sV: Detects Versions
* p: can be used to define ports 
* O: specify an output for a scan

Issues:
* If the scan is too big it will timeout the machine
* The faster the scan the more info you can get

Used [[fping]] in a previous lab.