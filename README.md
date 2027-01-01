# Shane Murray

**IT-Support · Junior-Systemadministration · Netzwerktechnik**  
Mainz, Deutschland · [LinkedIn](https://www.linkedin.com/in/shane-murray-a96aa83a7/)

Ich suche den Einstieg in den IT-Support oder die Junior-Systemadministration. In meinem Homelab betreibe ich Linux-Dienste, virtuelle Maschinen und ein segmentiertes Netzwerk. In einem früheren Dual-WAN-Projekt habe ich Gateway-Meldungen mit Schnittstellenprotokollen verglichen und so die Ursache sporadischer Abbrüche auf ein Treiberproblem eingegrenzt.

## Technische Arbeitsproben

- **Security Lab** · Der Aufbauplan erklärt die Abhängigkeiten und [die Installationsmatrix](https://github.com/Shanomac88/enterprise-security-lab/blob/main/Installationsmatrix.md) führt alle 14 Gäste mit Erstprüfung auf.
- **Proxmox und OPNsense** · [Bestandsaufbau und Testaufbau](https://github.com/Shanomac88/proxmox-homelab/blob/main/Bestand-und-Nachbau.md) zeigen Verkabelung, VLANs und Prüfwege. Im Betriebsleitfaden folgt der Wiederherstellungstest.

### Drei Aufgaben zum Ausprobieren

- [Enterprise Security Lab · Zugriff auf eine Datei prüfen](https://github.com/Shanomac88/enterprise-security-lab) – acht Fälle ohne VMware simulieren oder den Dateifall in einem isolierten Labornetz nachbauen.
- [Verbindungsabbrüche mit OPNsense untersuchen](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/opnsense.md) – meine Prüfschritte und ein Beispielprotokoll für die Fehlersuche.
- [HomeControl Pro · Quellcode und sechs Tests](https://github.com/Shanomac88/homecontrol-pro) – wie sich Vorräte und Packungsgrößen auf den Wocheneinkauf auswirken.

## Wo kann ich direkt anfangen?

| Was du ausprobieren möchtest | Erster Schritt | Woran du erkennst, dass es klappt |
| --- | --- | --- |
| Zugriffsrechte in einem kleinen Unternehmensnetz verstehen | [Security Lab und Offline-Simulation](https://github.com/Shanomac88/enterprise-security-lab#simulation) | Acht Fälle liefern unterschiedliche, erwartete Zugriffs- und Fehlerbefunde. |
| Eine DNS-Antwort lesen | [Kurzübung mit Unbound](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/DNS-Labor.md) | Du kannst eine gültige Antwort, einen fehlenden Namen und einen nicht erreichbaren Server unterscheiden. |
| Ein Gastnetz abtrennen und Daten wiederherstellen | [Proxmox und OPNsense vom Kabel zum Restore](https://github.com/Shanomac88/proxmox-homelab/blob/main/Betrieb.md) | Ein Gast kann surfen, die Verwaltung bleibt gesperrt und eine Testdatei lässt sich zurückholen. |
| Die Familien-App und ihre Anbindungen verstehen | [HomeControl mit Bildern und Testfällen](https://github.com/Shanomac88/homecontrol-pro/blob/main/Bedienung.md) | Du kannst Kalender, Chat, Standortfreigabe und den ausführbaren Wochenplaner getrennt nachvollziehen. |
| Eine Sailfish-App paketieren | [Jolla-Paketbau](https://github.com/Shanomac88/jolla-build-factory/blob/main/Paketbau.md) | Der Inhalt eines ARM64-RPM stimmt mit der eingereichten Quelle überein. |
| Eine kleine Website lokal öffnen | [sjasa.de im Browser](https://github.com/Shanomac88/sjasa-de) | Die Startseite und die Antwort des lokalen Webservers zeigen den erwarteten Inhalt. |

## Anleitungen zum Nachbauen

In den Anleitungen verwende ich eigene Laboradressen. Jeder Versuch beschreibt ein erwartetes Ergebnis und wie sich ein Fehler eingrenzen lässt.

| Projekt | Was du ausprobieren kannst |
| --- | --- |
| [Heimnetz mit OPNsense](https://github.com/Shanomac88/proxmox-homelab/blob/main/Nachbau.md) | Vom Glasfasermodem bis zum Gast-WLAN ein Netz planen, VLANs einrichten und Zugriffsregeln prüfen. |
| [Proxmox VE und NAS](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/proxmox.md) | VM und Container anlegen, auf ein NAS sichern und eine ältere Datei isoliert wiederherstellen. |
| [DNS-Server](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/Nachbau.md) | Eine Anfrage von AdGuard Home über Unbound bis zum verschlüsselten Upstream verfolgen. |
| [Dual-WAN](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/dual-wan.md) | Eine von zwei Laborleitungen trennen und die Umschaltung anhand von Protokollen untersuchen. |
| [NetBird und IKEv2](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/fernzugriff.md) | Zwei Wege zum Fernzugriff testen und den Zugriff auf einen einzelnen Dienst begrenzen. |
| [mailcow](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/mailcow.md) | Zwei lokale Postfächer einrichten und eine Nachricht bis zur Zustellung verfolgen. |

## Betrieb und Automatisierung

- [Infrastruktur-Dashboard](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/dashboard.md) · Eine interaktive Übung zeigt, warum ein erfolgreicher Sicherungsauftrag eine Warnung für einen anderen Gast offen lässt.
- [Second Brain](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/second-brain.md) · Eine Nachricht nach einem Abbruch erneut zustellen, Duplikate vermeiden und eine PostgreSQL-Sicherung prüfen.
- [HAProxy](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/haproxy.md) · Einen internen HTTPS-Dienst aufbauen und einen Ausfall des Backends untersuchen.
- [Paperless und NAS](https://github.com/Shanomac88/proxmox-homelab/blob/main/docs/datenverwaltung.md) · Zuordnungsregeln mit künstlichen Dokumenten und lokalen Dateinamen testen.

## App-Entwicklung für Android und Sailfish OS

- [HomeControl Pro](https://github.com/Shanomac88/homecontrol-pro) verbindet Familienorganisation, Kommunikation und Einkauf. Der [Wochenplaner](https://github.com/Shanomac88/homecontrol-pro/blob/main/Nachbau.md) lässt sich mit dem veröffentlichten Originalmodul und den zugehörigen Tests lokal ausführen.
- Mit der [Jolla Build Factory](https://github.com/Shanomac88/jolla-build-factory) habe ich eine native ARM64-Demo gebaut und auf einem Jolla-Gerät gestartet. Die [Bauanleitung](https://github.com/Shanomac88/jolla-build-factory/blob/main/Nachbau.md) erklärt den Weg zum prüfbaren RPM.

## Laborplanung und weitere Projekte

Für mein [Enterprise Security Lab](https://github.com/Shanomac88/enterprise-security-lab) habe ich 14 virtuelle Maschinen unter VMware konzipiert. Der [Aufbauplan](https://github.com/Shanomac88/enterprise-security-lab/blob/main/Nachbau.md) verbindet Active Directory, Zertifikatsdienste und zentrale Protokollauswertung mit Wazuh. Die vollständige Inbetriebnahme und Abnahme stehen aus.

Eine kleine [statische Website](https://github.com/Shanomac88/sjasa-de) ist im Aufbau. Die Anleitung zeigt, wie sich die Startseite lokal testen lässt.

Aus der Systemgastronomie bringe ich Teamleitung und Erfahrung in der Koordination von Störungen mit.
