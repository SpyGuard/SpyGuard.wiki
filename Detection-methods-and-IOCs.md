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
| Amnesty and Google TAG | A sophisticated hacking campaign by a mercenary spyware company targeting Google’s Android operating system has been exposed by Amnesty International’s Security Lab. | https://www.amnesty.org/en/latest/news/2023/03/new-android-hacking-campaign-linked-to-mercenary-spyware-company/ |
| Microsoft | Microsoft Threat Intelligence analysts assess with high confidence that a threat group tracked by Microsoft as DEV-0196 is linked to an Israel-based private sector offensive actor (PSOA) known as QuaDream. QuaDream reportedly sells a platform they call REIGN to governments for law enforcement purposes. REIGN is a suite of exploits, malware, and infrastructure designed to exfiltrate data from mobile devices.   | https://www.microsoft.com/en-us/security/blog/2023/04/11/dev-0196-quadreams-kingspawn-malware-used-to-target-civil-society-in-europe-north-america-the-middle-east-and-southeast-asia/ |

## Stalkerware IOCs

The indicators of compromise (IOCs) linked to stalkerware are now fully managed by [ECHAP](https://echap.eu.org), a French association working against  cyberviolence. Even though stalkerware still remains a threat, remember that most of digital violence and surveillance is done by using simple means, such as hacking cloud & mail accounts. Therefore, we encourage you to consult the [ECHAP guides](https://echap.eu.org/ressources/) and apply their advice to your digital life alongside of device checks.

> It is worth mentioning that the IOCs are distributed under the **Creative Common BY-NC-SA** licence.
> This imply a **non commercial use** of them. Please respect this licence and ask ECHAP for any question related to that.