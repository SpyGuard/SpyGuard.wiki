## Detection rules

The Spyguard detection engine was designed with the understanding gained from observing cyber espionage campaigns conducted by malicious actors against governments and civil society. This engine has been developed with specific rules that will trigger an alert when they are meet in the analyzed network flow, such as:

1. Use of a TLS certificate that is not issued by a trusted certificate authority. 
2. Use of certificates from services such as Let's Encrypt or ZeroSSL.
3. Use of name servers from anonymous registrar services.
4. Communication over HTTP/HTTPS on a non-standard port.
5. Recent purchase of a domain name (less than one year).
6. Communication over plain HTTP or without prior DNS request. 
7. Communication to a domain name with a suspicious top-level domain.
8. Communication to a TOR node.
9. Communication to one of the more than 1,000 networks ranges known for malicious activities.

## Indicators of compromise (IOCs) from third parties publications

| Company/NGO | Description | Sources |
|---|---|---|
| SEKOIA | In light of the recent Citizenlab blogspot and in solidarity with the efforts against cyber mercenaries, SEKOIA.IO have chosen to shed light on one of the infrastructure clusters employed by Lycantrox, potentially for compromising their targets. | https://blog.sekoia.io/active-lycantrox-infrastructure-illumination/ |
| ESET | ESET researchers have identified two active campaigns targeting Android users, where the threat actors behind the tool are attributed to the China-aligned APT group GREF. Most likely active since July 2020 and since July 2022, respectively, the campaigns have distributed the Android BadBazaar espionage code through the Google Play store, Samsung Galaxy Store, and dedicated websites representing the malicious apps Signal Plus Messenger and FlyGram. The threat actors patched the open-source Signal and Telegram apps for Android with malicious code that we have identified as BadBazaar. | https://www.welivesecurity.com/en/eset-research/badbazaar-espionage-tool-targets-android-users-trojanized-signal-telegram-apps/ |
| Kaspersky | While monitoring the network traffic of our own corporate Wi-Fi network dedicated for mobile devices using the Kaspersky Unified Monitoring and Analysis Platform (KUMA), we noticed suspicious activity that originated from several iOS-based phones. Since it is impossible to inspect modern iOS devices from the inside, we created offline backups of the devices in question, inspected them using the Mobile Verification Toolkit’s [mvt-ios](https://docs.mvt.re/en/latest/) and discovered traces of compromise. We are calling this campaign “Operation Triangulation”, and all the related information we have on it will be collected on the [Operation Triangulation page](https://securelist.com/trng-2023/). If you have any additional details to share, please contact us: triangulation[at]kaspersky.com. | https://securelist.com/operation-triangulation/109842/ |
| Sekoia.io | IOCs related to infrastructure cluster related to known cyber mercenaries and threats targeting the civil society on mobile but also desktop. | https://www.sekoia.io/en/homepage/ |
| Amnesty and Google TAG | A sophisticated hacking campaign by a mercenary spyware company targeting Google’s Android operating system has been exposed by Amnesty International’s Security Lab. | https://www.amnesty.org/en/latest/news/2023/03/new-android-hacking-campaign-linked-to-mercenary-spyware-company/ |
| Microsoft | Microsoft Threat Intelligence analysts assess with high confidence that a threat group tracked by Microsoft as DEV-0196 is linked to an Israel-based private sector offensive actor (PSOA) known as QuaDream. QuaDream reportedly sells a platform they call REIGN to governments for law enforcement purposes. REIGN is a suite of exploits, malware, and infrastructure designed to exfiltrate data from mobile devices.   | https://www.microsoft.com/en-us/security/blog/2023/04/11/dev-0196-quadreams-kingspawn-malware-used-to-target-civil-society-in-europe-north-america-the-middle-east-and-southeast-asia/ |
| Lookout | Researchers at the [Lookout Threat Lab](https://www.lookout.com/resources/threat-lab) have discovered a new Android surveillance tool which we attribute with moderate confidence to the Law Enforcement Command of the Islamic Republic of Iran (FARAJA). Named BouldSpy for the “BoulderApplication” class which configures the tool’s command and control (C2), we have been tracking the spyware since March 2020. Starting in 2023, the malware has drawn the attention of security researchers on [Twitter](https://twitter.com/0x6rsk/status/1647289419001475072) and by [others](https://blog.cyble.com/2023/04/20/daam-android-botnet-being-distributed-through-trojanized-applications/) in the threat intelligence community characterizing it as an Android botnet and ransomware. While BouldSpy includes ransomware code, Lookout researchers assess that it is unused and nonfunctional, but could indicate ongoing development or an attempt at misdirection on the part of the actor. | https://www.lookout.com/blog/iranian-spyware-bouldspy |

## Stalkerware IOCs

The indicators of compromise (IOCs) linked to stalkerware are now fully managed by [ECHAP](https://echap.eu.org), a French association working against  cyberviolence. Even though stalkerware still remains a threat, remember that most of digital violence and surveillance is done by using simple means, such as hacking cloud & mail accounts. Therefore, we encourage you to consult the [ECHAP guides](https://echap.eu.org/ressources/) and apply their advice to your digital life alongside of device checks.

> It is worth mentioning that the IOCs are distributed under the **Creative Common BY-NC-SA** licence.
> This imply a **non commercial use** of them. Please respect this licence and ask ECHAP for any question related to that.