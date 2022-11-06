### What is SpyGuard?

SpyGuard is a forked and enhanced version of [TinyCheck](https://github.com/KasperskyLab/TinyCheck), developed by the same author when he was working at Kaspersky. SpyGuard's main objective is to detect signs of compromise by monitoring network flows transmitted by a device. 

As it uses WiFi, SpyGuard can be used against a wide range of devices, such as smartphones, laptops, IOTs or workstations. To do its job, the analysis engine of SpyGuard is using Indicators of Compromise (IOCs) and anomaly detection and is supported by [Suricata](https://suricata.io).

### Notable differences with TinyCheck

* Most of the code have been refactored in order to be more stable and fast;
* New design embedding a taskbar for tablet implementation;
* Better WiFi handling from the frontend;
* Backend access from the frontend (vice versa);
* All of the network operations are now using nmcli;
* Suricata is now the only engine used during the detection;
* TLSv1.3 and JARM ready by actively requesting the remote servers;
* New DOH and DUAL use IOCs tags;
* Reports now contain the activated detection methods;
* Displaying uncategorized hosts in the report;
* Possiblity to whitelist hosts from the frontend;
* Watchers management from the backend;
* Selection of IOC type for detection in backend;
* Pre-compliled Javascript for a quicker installation;
* Non connected detection (only on knwon IOCs such as Domains, IPs, CIDRs);
* Updated whitelist and IOCs list;
* AZERTY / QUERTY keyboards;
* Errors logging during the analysis;
*  ... and much more!
