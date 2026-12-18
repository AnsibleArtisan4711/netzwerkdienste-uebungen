# LDAP und Verzeichnisdienste

Zwölf Module zu LDAP und Verzeichnisdiensten mit OpenLDAP: Grundlagen, Schema und Objektklassen, DIT-Design, Abfragen und Filter, Bind und Zugriffsregeln, TLS, Serverbetrieb, Integration von Anwendungen, Replikation und Performance, Monitoring und Audit, Migration und Synchronisation, Governance und Wiederherstellung. Zu jedem Modul gehört eine Übung mit Hintergrund, Grundbegriffen, Aufgaben und nummerierten Schritten (Kommandozeile; ausgeführt mit OpenLDAP 2.6 im Container). 389 Directory Server, AD LDS und Active Directory sind nur eingeordnet.

> **Prüfstand, ehrlich:** **Die Kommandozeilenbefehle wurden im Cloud-Container ausgeführt** (Ubuntu 24.04, OpenLDAP 2.6): Server, Schema, ACLs, TLS (LDAPS und StartTLS), `slapd.d`, Sicherung und Wiederherstellung, Replikation mit `syncrepl`, Überwachung, Auditprotokoll, Synchronisationsskript mit erfundenen Daten. **Nicht ausgeführt:** 389 Directory Server, AD LDS, Active Directory, `sssd`/`nslcd` auf einem Client, Lastverteiler, Multi-Provider, Anbindung an Personalsysteme oder Cloud-Verzeichnisse. Die Übungen wurden mit keinem Lernenden erprobt und nicht von einer Fachperson durchgesehen. Offene Punkte: [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Umgebung

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit `slapd` und `ldap-utils` (OpenLDAP 2.6), `openssl`, Python 3; Administratorrechte nur für Modul 06 (`/etc/hosts`). Einrichtung: [werkzeuge-einrichten.md](werkzeuge-einrichten.md).

## Module

| Nr. | Thema | Dauer | Prio | Prüfstand |
|---|---|---|---|---|
| [01](01-grundlagen-verzeichnisdienste-und-zielbild/) | Grundlagen, Verzeichnisdienste und Zielbild | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [02](02-datenmodell-schema-und-objektklassen/) | Datenmodell, Schema und Objektklassen | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [03](03-dit-design-und-naming/) | DIT-Design und Naming | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [04](04-abfragen-und-filter/) | Abfragen und Filter | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [05](05-bind-authentifizierung-und-acl/) | Bind, Authentifizierung und ACL | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [06](06-tls-und-zertifikate/) | TLS und Zertifikate | 6,75 h (9 UE) | 1 | im Container ausgeführt; Zertifikat selbst signiert |
| [07](07-serverbetrieb-openldap-389ds-und-ad-lds/) | Serverbetrieb (OpenLDAP, 389 DS, AD LDS) | 6,75 h (9 UE) | 1 | OpenLDAP ausgeführt; 389 DS und AD LDS nicht |
| [08](08-integration-anwendungen-und-betriebssysteme/) | Integration von Anwendungen und Betriebssystemen | 6,75 h (9 UE) | 1 | Skript ausgeführt; sssd nicht |
| [09](09-replikation-ha-und-performance/) | Replikation, Hochverfügbarkeit und Performance | 6,75 h (9 UE) | 1 | zwei Server im Container; Lastverteiler nicht |
| [10](10-monitoring-logging-und-audit/) | Monitoring, Logging und Audit | 6,75 h (9 UE) | 1 | Kommandozeile im Container ausgeführt |
| [11](11-migration-synchronisation-und-identity-integration/) | Migration, Synchronisation und Identity-Integration | 6,75 h (9 UE) | 2 | mit erfundenen Daten; kein Personalsystem |
| [12](12-governance-kosten-bcdr-und-roadmap/) | Governance, Kosten, BCDR und Roadmap | 6,75 h (9 UE) | 2 | Wiederherstellung ausgeführt; Kosten Modell |

Summe: 108 Unterrichtseinheiten zu 45 Minuten (81 Stunden). Priorität 1 = Pflicht, 2 = Vertiefung, 3 = bei Zeit. 

## Weitere Dateien

- [lehrplan.md](lehrplan.md): der überarbeitete Lehrplan mit zwölf Modulen.
- [werkzeuge-einrichten.md](werkzeuge-einrichten.md): Installation, Regeln, Aufräumen.
- [befehle-nicht-bestaetigt.md](befehle-nicht-bestaetigt.md) und [lehrplan-korrekturen.md](lehrplan-korrekturen.md).

## Aufbau eines Moduls

Ordner `NN-kurzname/` mit `README.md` und der Übung `NN.1-kurzname.md` (Hintergrund, Grundbegriffe, Aufgaben, Schritt für Schritt, Hinweise, Kontrollfragen, Musterlösung eingeklappt, Erweiterungen, Quellen).

## Hinweise

- Alle Namen und Daten sind erfunden (`dc=example,dc=com`); `slapd` hört nur auf Loopback-Adressen.
- Das Übungs-Passwort `Beispiel123` und alle Schlüssel gehören nur in das Labor, nie in den Betrieb oder ein Repository.
- Die Übungen schreiben nur in `~/ld-NN`; jede endet mit „Aufräumen“. Modul 06 ergänzt kurzzeitig `/etc/hosts`.
- Es wird kein echtes Verzeichnis und kein Personalsystem angebunden.

## Lizenz

- **Code** (Beispieldateien und Skripte): [MIT-Lizenz](LICENSE)
- **Texte**: [CC BY 4.0](LICENSE-DOCS.md)
- OpenLDAP ist ein Projekt der OpenLDAP Foundation; Active Directory und AD LDS sind Marken von Microsoft; 389 Directory Server gehört zu Red Hat. Dieses Repository steht in keiner Verbindung zu ihnen.

Autor: AnsibleArtisan4711
