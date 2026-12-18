# DNS Security und DNSSEC

Zwölf Module zu DNS-Sicherheit und DNSSEC: Zielbild, DNS-Grundlagen, Kryptografie und Signaturen, Recordtypen, Schlüsselverwaltung (KSK, ZSK, Rollover), Signieren und Delegation, validierende Resolver, Sicherheit jenseits von DNSSEC, Monitoring und Fehleranalyse, Security Operations, Automation und Governance, Migration und Roadmap. Zu jedem Modul gehört eine Übung mit Hintergrund, Grundbegriffen, Aufgaben und nummerierten Schritten (Kommandozeile: BIND 9.18 und `dig`, im Container ausgeführt). Windows-DNS ist nicht Gegenstand.

> **Prüfstand, ehrlich:** **Die Kommandozeilenbefehle wurden im Cloud-Container ausgeführt** (Ubuntu 24.04, BIND 9.18): signierte Zonen, ein autoritativer Server (Port 5353) und ein validierender Resolver (Port 5354) mit erfundenen Zonen, Fehlerfälle (manipulierte Daten, abgelaufene Signaturen, falscher DS), ZSK-Rollover, TSIG-Transfer, `dnssec-policy`. **Nicht ausgeführt:** Hinterlegen eines DS-Eintrags bei einem Registrar, öffentliches DNS und Root-Anker, Windows-DNS, DoT/DoH, RRL und QNAME-Minimierung unter Last, KSK-Rollover, CDS/CDNSKEY mit einem Elternbetreiber. Die Übungen wurden mit keinem Lernenden erprobt und nicht von einer Fachperson durchgesehen. Offene Punkte: [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Umgebung

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit BIND 9.18 (`bind9`, `bind9-utils`, `bind9-dnsutils`), `openssl`, Python 3 mit `dnspython` und `git`; Administratorrechte für `named` und `pkill`. Einrichtung: [werkzeuge-einrichten.md](werkzeuge-einrichten.md).

## Module

| Nr. | Thema | Dauer | Prio | Prüfstand |
|---|---|---|---|---|
| [01](01-grundlagen-zielbild-und-dnssec-rolle/) | Grundlagen, DNS-Security-Zielbild und DNSSEC-Rolle | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [02](02-dns-grundlagen-fuer-dnssec/) | DNS-Grundlagen für DNSSEC | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [03](03-dnssec-kryptografie-signaturen-und-validierung/) | DNSSEC-Kryptografie, Signaturen und Validierung | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [04](04-dnssec-recordtypen-und-datenmodell/) | DNSSEC-Recordtypen und Datenmodell | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [05](05-key-management-ksk-zsk-und-rollovers/) | Key Management, KSK, ZSK und Rollovers | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [06](06-zone-signing-delegation-signing-und-betrieb/) | Zone Signing, Delegation Signing und Betrieb | 6,75 h (9 UE) | 1 | im Container ausgeführt; Registrar nicht |
| [07](07-validating-resolver-und-client-auswirkungen/) | Validierende Resolver und Client-Auswirkungen | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [08](08-dns-security-jenseits-von-dnssec/) | DNS Security jenseits von DNSSEC | 6,75 h (9 UE) | 1 | TSIG im Container; DoT nicht |
| [09](09-monitoring-logging-und-fehleranalyse/) | Monitoring, Logging und DNSSEC-Fehleranalyse | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [10](10-security-operations-incident-response-und-compliance/) | Security Operations, Incident Response und Compliance | 6,75 h (9 UE) | 2 | Kommandozeile im Container ausgeführt |
| [11](11-automation-dokumentation-und-governance/) | Automation, Dokumentation und Governance | 6,75 h (9 UE) | 2 | im Container ausgeführt; kein Zeitplaner |
| [12](12-migration-kosten-resilienz-und-roadmap/) | Migration, Kosten, Resilienz und Roadmap | 6,75 h (9 UE) | 2 | Modellrechnungen; Rückweg nicht |

Summe: 108 Unterrichtseinheiten zu 45 Minuten (81 Stunden). Priorität 1 = Pflicht, 2 = Vertiefung, 3 = bei Zeit. 

## Weitere Dateien

- [lehrplan.md](lehrplan.md): der überarbeitete Lehrplan mit zwölf Modulen.
- [werkzeuge-einrichten.md](werkzeuge-einrichten.md): Installation, Regeln, Aufräumen.
- [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Aufbau eines Moduls

Ordner `NN-kurzname/` mit `README.md` und der Übung `NN.1-kurzname.md` (Hintergrund, Grundbegriffe, Aufgaben, Schritt für Schritt, Hinweise, Kontrollfragen, Musterlösung eingeklappt, Erweiterungen, Quellen).

## Hinweise

- Alle Namen sind erfunden (`example.com`, `lab`, `kurs.lab`, Adressen aus `192.0.2.0/24`); `named` läuft nur auf `127.0.0.1`.
- Alle Schlüssel dieser Übungen sind Wegwerf-Werte und gehören nicht in ein Repository oder in den Betrieb.
- Es wird kein echter DS-Eintrag und keine öffentliche Domain verwendet.
- Die Übungen schreiben nur in `~/dn-NN`; jede endet mit „Aufräumen“.

## Lizenz

- **Code** (Beispieldateien und Skripte): [MIT-Lizenz](LICENSE)
- **Texte**: [CC BY 4.0](LICENSE-DOCS.md)
- BIND ist eine Marke des Internet Systems Consortium (ISC). Dieses Repository steht in keiner Verbindung zu ihm.

Autor: AnsibleArtisan4711
