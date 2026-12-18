# Lehrplan: DNS Security (DNSSEC)

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Netzwerk- und Systemadministratoren, die DNS-Zonen betreiben (Raum Österreich/EU) |
| **Vorkenntnisse** | DNS-Grundlagen (Zonen, Records), Linux-Kommandozeile, Grundkenntnisse in Python |
| **Gesamtumfang** | 12 Module, 108 UE (zu 45 Minuten; 81 Stunden) |
| **Fokus-Technologien** | DNSSEC mit BIND 9.18, dig, dnssec-signzone, dnssec-policy, Schlüsselverwaltung, validierende Resolver, TSIG, Monitoring |
| **Thematische Abgrenzung (Out of Scope)** | Kein Betrieb im öffentlichen DNS, keine Registrar- oder Domain-Beratung, kein Windows-DNS, keine Rechtsberatung. Es wird keine fremde Zone untersucht. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, DNS-Security-Zielbild und DNSSEC-Rolle | 1 | 9 |
| 2 | DNS-Grundlagen für DNSSEC | 1 | 9 |
| 3 | DNSSEC-Kryptografie, Signaturen und Validierung | 1 | 9 |
| 4 | DNSSEC-Recordtypen und Datenmodell | 1 | 9 |
| 5 | Key Management, KSK, ZSK und Rollovers | 1 | 9 |
| 6 | Zone Signing, Delegation Signing und Betrieb | 1 | 9 |
| 7 | Validierende Resolver und Client-Auswirkungen | 1 | 9 |
| 8 | DNS Security jenseits von DNSSEC | 1 | 9 |
| 9 | Monitoring, Logging und DNSSEC-Fehleranalyse | 1 | 9 |
| 10 | Security Operations, Incident Response und Compliance | 2 | 9 |
| 11 | Automation, Dokumentation und Governance | 2 | 9 |
| 12 | Migration, Kosten, Resilienz und Roadmap | 2 | 9 |
| **Gesamt** | 12 Module | | **108** |

### 2. Quellen

**Verwendet:** die Excel-Vorlage „Lehrplan - DNS Security (DNSSEC).xlsx“ (Modul- und Detail-Blatt). **Nicht gelesen:** RFC 4033, 4034, 4035, 5155, 6781, 6605, BIND-Handbuch (ARM). Aussagen zu Protokoll und Betrieb sind Allgemeinwissen; alle Ausgaben stammen aus Läufen im Container.

### 3. Labor-Setup & Rahmenbedingungen

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit BIND 9.18; kein Registrar, keine öffentliche Domain.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, DNS-Security-Zielbild und DNSSEC-Rolle
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: bedrohungen des DNS (Fälschen, Umleiten, Cache-Vergiftung) benennen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Grenzen von DNSSEC nennen: Echtheit und Unverändertheit, keine Verschlüsselung.
  * Nach Abschluss dieses Moduls kann der Lernende: das Raten einer Antwort (Transaktions-ID und Port) als Rechenbeispiel nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine ungesicherte und eine signierte Antwort vergleichen.
* **Voraussetzungen:** Grundkenntnisse in DNS (Zonen, Records), Linux-Kommandozeile. Empfohlen: der Kurs DNS-Grundlagen.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 1.1 | DNS-Bedrohungen und Cache-Vergiftung | 1.5 |
| 1.2 | DNSSEC im Überblick: Ziele und Grenzen | 1.5 |
| 1.3 | Vertrauensanker und Kette | 1 |
| 1.4 | Zielbild einer DNS-Sicherheitsstrategie | 1 |
| 1.5 | Laborübersicht | 1 |
| 1.6 | Begriffe und Rollen | 1 |
| 1.7 | Einsatzszenarien | 1 |
| 1.8 | Fehlersuche: unsignierte Zone erkennen | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Raten rechnen:** Berechne den Suchraum eines Antwort-Fälschers mit und ohne Quellport-Zufall.
2. **Unsignierter Server:** Starte einen Server mit einer ungesicherten Zone.
3. **Antwort ansehen:** Frage ab und prüfe, ob Signaturen vorkommen.
4. **Zielbild:** Ordne Bedrohungen den Maßnahmen zu.

Die ausgearbeitete Übung mit Schritten steht in `01-grundlagen-zielbild-und-dnssec-rolle/01.1-grundlagen-zielbild-und-dnssec-rolle.md`.

#### Kontrollfragen
1. Was schützt DNSSEC, und was nicht?
2. Warum macht der Quellport-Zufall das Raten schwerer?
3. Was prüft ein validierender Resolver?
4. Woran erkennt man eine unsignierte Zone in einer Antwort?

---

### Modul 2: DNS-Grundlagen für DNSSEC
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: zonen, Records, autoritative Server und Resolver unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Delegation (NS-Eintrag und Glue) in der Eltern- und Kindzone anlegen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Zone mit `named-checkzone` prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: mit `dig` gezielt abfragen (`+norec`, `+short`, `+trace` einordnen).
* **Voraussetzungen:** Modul 01.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 2.1 | Zonen und Records | 1.5 |
| 2.2 | Delegation und Glue | 1.5 |
| 2.3 | Autoritative Server und Resolver | 1 |
| 2.4 | Zonendateien und Prüfung | 1 |
| 2.5 | Abfragen mit dig | 1 |
| 2.6 | TTL und Cache | 1 |
| 2.7 | Zonentransfer im Überblick | 1 |
| 2.8 | Fehlersuche: Zonenfehler | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Zonen schreiben:** Lege Eltern- und Kindzone an.
2. **Prüfen:** Prüfe beide Zonen.
3. **Server starten und abfragen:** Frage Records ab.
4. **Delegation ansehen:** Zeige NS und Glue in der Elternzone.
5. **Fehlerbild:** Eine Zone mit Syntaxfehler prüfen.

Die ausgearbeitete Übung mit Schritten steht in `02-dns-grundlagen-fuer-dnssec/02.1-dns-grundlagen-fuer-dnssec.md`.

#### Kontrollfragen
1. Was ist eine Delegation?
2. Wozu braucht man Glue?
3. Worin unterscheiden sich autoritativer Server und Resolver?
4. Warum ist die Delegation für DNSSEC wichtig?

---

### Modul 3: DNSSEC-Kryptografie, Signaturen und Validierung
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: das Prinzip digitaler Signaturen (Hash, Signatur, Prüfung) an einem Beispiel nachvollziehen.
  * Nach Abschluss dieses Moduls kann der Lernende: algorithmen in DNSSEC einordnen (RSA, ECDSA, Ed25519).
  * Nach Abschluss dieses Moduls kann der Lernende: die Prüfung einer Signatur und das Scheitern bei geänderten Daten zeigen.
  * Nach Abschluss dieses Moduls kann der Lernende: schlüsselerzeugung mit `dnssec-keygen` ausführen.
* **Voraussetzungen:** Modul 02; Grundlagen asymmetrischer Kryptografie.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 3.1 | Hash und digitale Signatur | 1.5 |
| 3.2 | RRset und Signierung | 1 |
| 3.3 | Algorithmen: RSA, ECDSA, Ed25519 | 1.5 |
| 3.4 | Schlüssellängen und Antwortgrößen | 1 |
| 3.5 | Validierung und Vertrauenskette | 1 |
| 3.6 | Zeitstempel und Gültigkeit | 1 |
| 3.7 | Schlüssel erzeugen und aufbewahren | 1 |
| 3.8 | Fehlersuche: Signatur ungültig | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Signieren und prüfen:** Signiere eine Textdatei mit OpenSSL und prüfe.
2. **Änderung bemerken:** Ändere die Datei und prüfe erneut.
3. **Schlüssel erzeugen:** Erzeuge einen DNSSEC-Schlüssel.
4. **Schlüsseldatei lesen:** Lies Algorithmus und Typ.
5. **Größen vergleichen:** Vergleiche Signaturgrößen von RSA und ECDSA.

Die ausgearbeitete Übung mit Schritten steht in `03-dnssec-kryptografie-signaturen-und-validierung/03.1-dnssec-kryptografie-signaturen-und-validierung.md`.

#### Kontrollfragen
1. Wozu dient der private, wozu der öffentliche Schlüssel?
2. Was passiert, wenn sich signierte Daten ändern?
3. Was bedeuten die Flags 256 und 257?
4. Warum ist ECDSA für DNS vorteilhaft?

---

### Modul 4: DNSSEC-Recordtypen und Datenmodell
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: dNSKEY, RRSIG, NSEC, NSEC3 und DS lesen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Zone signieren (NSEC und NSEC3) und die neuen Records finden.
  * Nach Abschluss dieses Moduls kann der Lernende: den Nachweis der Nichtexistenz (NSEC) erklären.
  * Nach Abschluss dieses Moduls kann der Lernende: rRSIG-Felder (Typ, Algorithmus, Ablauf, Schlüssel-ID) auswerten.
* **Voraussetzungen:** Module 02 und 03.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 4.1 | DNSKEY und DS | 1.5 |
| 4.2 | RRSIG und Gültigkeit | 1.5 |
| 4.3 | NSEC und Zone Walking | 1 |
| 4.4 | NSEC3 | 1 |
| 4.5 | Signierte Zonendatei lesen | 1 |
| 4.6 | Antwortgrößen und EDNS | 1 |
| 4.7 | Nichtexistenzbeweise | 1 |
| 4.8 | Fehlersuche: fehlende Records | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Zone signieren:** Signiere mit NSEC.
2. **Records zählen:** Zähle die neuen Recordtypen.
3. **RRSIG lesen:** Werte Gültigkeit und Schlüssel-ID aus.
4. **Nichtexistenz:** Frage einen nicht vorhandenen Namen ab.
5. **NSEC3:** Signiere mit NSEC3 und vergleiche.

Die ausgearbeitete Übung mit Schritten steht in `04-dnssec-recordtypen-und-datenmodell/04.1-dnssec-recordtypen-und-datenmodell.md`.

#### Kontrollfragen
1. Wozu dient RRSIG, wozu DS?
2. Wie beweist NSEC die Nichtexistenz?
3. Welchen Vorteil und welche Grenze hat NSEC3?
4. Welche Daten enthält ein RRSIG?

---

### Modul 5: Key Management, KSK, ZSK und Rollovers
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: kSK und ZSK unterscheiden und den Schlüssellebenszyklus (Publish, Activate, Inactive, Delete) beschreiben.
  * Nach Abschluss dieses Moduls kann der Lernende: zeitmetadaten eines Schlüssels mit `dnssec-settime` setzen und lesen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen ZSK-Rollover nach dem Pre-Publish-Verfahren durchführen und prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Rollover-Zeitleiste berechnen (TTL, Signaturgültigkeit).
* **Voraussetzungen:** Module 03 und 04.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 5.1 | KSK und ZSK | 1.5 |
| 5.2 | Schlüssellebenszyklus | 1 |
| 5.3 | Zeitmetadaten mit dnssec-settime | 1 |
| 5.4 | ZSK-Rollover (Pre-Publish) | 1.5 |
| 5.5 | KSK-Rollover und DS | 1 |
| 5.6 | Notfall-Rollover und Kompromittierung | 1 |
| 5.7 | Schlüsselablage und Sicherung | 1 |
| 5.8 | Fehlersuche: Rollover hängt | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Ausgangslage:** Zone mit KSK und einem ZSK signieren.
2. **Neuen ZSK veröffentlichen:** Zweiten ZSK anlegen und die Zone neu signieren.
3. **Umschalten:** Neuen ZSK aktivieren, alten inaktiv setzen.
4. **Zeitmetadaten lesen:** Zeige die Zeitpunkte des alten ZSK.
5. **Zeitleiste berechnen:** Berechne die Mindestwartezeiten.

Die ausgearbeitete Übung mit Schritten steht in `05-key-management-ksk-zsk-und-rollovers/05.1-key-management-ksk-zsk-und-rollovers.md`.

#### Kontrollfragen
1. Warum trennt man KSK und ZSK?
2. Wozu dient der Zustand „inaktiv, aber veröffentlicht“?
3. Was bedeutet Pre-Publish?
4. Wann darf der alte ZSK gelöscht werden?

---

### Modul 6: Zone Signing, Delegation Signing und Betrieb
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: eltern- und Kindzone signieren und mit einem DS-Eintrag verketten.
  * Nach Abschluss dieses Moduls kann der Lernende: den DS-Eintrag aus dem KSK erzeugen und in die Elternzone übernehmen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Vertrauenskette mit einem validierenden Resolver prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen falschen DS-Eintrag als Fehlerbild erkennen.
* **Voraussetzungen:** Module 04 und 05.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 6.1 | Signieren einer Zone im Betrieb | 1.5 |
| 6.2 | DS und Delegation | 1.5 |
| 6.3 | Vertrauensanker im Resolver | 1 |
| 6.4 | Neu-Signieren und Seriennummern | 1 |
| 6.5 | Signaturgültigkeit und Fristen | 1 |
| 6.6 | Registrar-Prozess | 1 |
| 6.7 | Betriebsprüfung vor und nach Änderungen | 1 |
| 6.8 | Fehlersuche: DS passt nicht | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Kindzone signieren:** Signiere `kurs.lab` und erzeuge den DS.
2. **Elternzone signieren:** Übernimm den DS und signiere `lab`.
3. **Resolver und Anker:** Starte den Resolver mit dem Anker von `lab`.
4. **Kette prüfen:** Frage ab und prüfe das `ad`-Flag.
5. **Falscher DS:** Ersetze den DS durch einen falschen Wert.

Die ausgearbeitete Übung mit Schritten steht in `06-zone-signing-delegation-signing-und-betrieb/06.1-zone-signing-delegation-signing-und-betrieb.md`.

#### Kontrollfragen
1. Was steht im DS-Eintrag?
2. Wer veröffentlicht den DS?
3. Was geschieht bei falschem DS?
4. Welche Schritte nach einer Zonenänderung?

---

### Modul 7: Validierende Resolver und Client-Auswirkungen
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: einen validierenden Resolver konfigurieren (Anker, `dnssec-validation`).
  * Nach Abschluss dieses Moduls kann der Lernende: die Zustände secure, insecure und bogus unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende: fehlerbilder erzeugen: manipulierte Daten und abgelaufene Signaturen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Wirkung des `cd`-Flags (Checking Disabled) erklären.
* **Voraussetzungen:** Module 04 bis 06.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 7.1 | Validierender Resolver: Aufbau | 1.5 |
| 7.2 | Vertrauensanker verwalten | 1 |
| 7.3 | secure, insecure, bogus | 1.5 |
| 7.4 | Fehlerbilder erzeugen | 1 |
| 7.5 | Wirkung auf Clients und Anwendungen | 1 |
| 7.6 | Diagnose mit `cd` und Protokollen | 1 |
| 7.7 | Negative Trust Anchors | 1 |
| 7.8 | Fehlersuche: SERVFAIL | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Aufbau:** Zone signieren, Server und Resolver starten.
2. **secure:** Prüfe die Antwort und das `ad`-Flag.
3. **Manipulierte Daten:** Ändere ein A-Record in der signierten Zone.
4. **Mit und ohne `cd`:** Frage mit `+cd` ab.
5. **Abgelaufene Signaturen:** Signiere mit Ablauf in der Vergangenheit.

Die ausgearbeitete Übung mit Schritten steht in `07-validating-resolver-und-client-auswirkungen/07.1-validating-resolver-und-client-auswirkungen.md`.

#### Kontrollfragen
1. Wie unterscheiden sich secure, insecure und bogus?
2. Was sieht ein Client bei bogus?
3. Was bewirkt `cd`?
4. Welche Betriebsfehler führen zu SERVFAIL?

---

### Modul 8: DNS Security jenseits von DNSSEC
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: tSIG zum Schutz von Zonentransfers einsetzen und prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: rekursion und Abfragen mit Zugriffslisten einschränken.
  * Nach Abschluss dieses Moduls kann der Lernende: response Rate Limiting und QNAME-Minimierung einordnen und die Konfiguration prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: doT/DoH als Schutz der Privatsphäre von DNSSEC abgrenzen.
* **Voraussetzungen:** Module 06 und 07.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 8.1 | TSIG und Zonentransfer | 1.5 |
| 8.2 | Zugriffslisten | 1 |
| 8.3 | Offene Resolver und Verstärkung | 1 |
| 8.4 | Response Rate Limiting | 1 |
| 8.5 | QNAME-Minimierung | 1 |
| 8.6 | DoT und DoH | 1.5 |
| 8.7 | DNS-Filter und Richtlinien | 1 |
| 8.8 | Fehlersuche: Transfer verweigert | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **TSIG-Schlüssel:** Erzeuge einen TSIG-Schlüssel.
2. **Transfer schützen:** Erlaube AXFR nur mit Schlüssel.
3. **Mit und ohne Schlüssel:** Teste den Transfer.
4. **RRL und Minimierung:** Konfiguration prüfen.
5. **DoT einordnen:** Konfigurationsbeispiel prüfen (nicht ausgeführt).

Die ausgearbeitete Übung mit Schritten steht in `08-dns-security-jenseits-von-dnssec/08.1-dns-security-jenseits-von-dnssec.md`.

#### Kontrollfragen
1. Wozu dient TSIG?
2. Warum sind offene Resolver gefährlich?
3. Was begrenzt RRL?
4. Welchen Schutz bietet DoT, den DNSSEC nicht bietet?

---

### Modul 9: Monitoring, Logging und DNSSEC-Fehleranalyse
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: das DNSSEC-Protokoll eines Resolvers einrichten und Validierungsfehler darin finden.
  * Nach Abschluss dieses Moduls kann der Lernende: die Restlaufzeit von Signaturen automatisiert prüfen und bei Unterschreitung warnen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen Fehlerfall von der Meldung (SERVFAIL) bis zur Ursache verfolgen.
  * Nach Abschluss dieses Moduls kann der Lernende: messwerte im Textformat für ein Monitoring ausgeben.
* **Voraussetzungen:** Module 06 und 07.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 9.1 | Was überwachen: Signaturen, DS, Validierung | 1.5 |
| 9.2 | Logging-Kategorien in BIND | 1.5 |
| 9.3 | Restlaufzeit und Schwellwerte | 1 |
| 9.4 | Messwerte und Dashboards | 1 |
| 9.5 | Sondierung von außen | 1 |
| 9.6 | Alarmierung | 1 |
| 9.7 | Ursachenanalyse | 1 |
| 9.8 | Fehlersuche: SERVFAIL von der Meldung zur Ursache | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Aufbau mit Protokoll:** Resolver mit Kategorie `dnssec` starten.
2. **Fehler erzeugen:** Manipuliere die Daten und frage ab.
3. **Protokoll lesen:** Finde die Meldung zum Fehler.
4. **Restlaufzeit prüfen:** Prüfe die Signaturen mit Schwellwert.
5. **Messwerte ausgeben:** Gib die Restlaufzeit als Messwert aus.

Die ausgearbeitete Übung mit Schritten steht in `09-monitoring-logging-und-fehleranalyse/09.1-monitoring-logging-und-fehleranalyse.md`.

#### Kontrollfragen
1. Welche Fehler führen zu einem DNSSEC-Ausfall?
2. Was meldet die Kategorie `dnssec`?
3. Wie lang sollte die Restlaufzeit mindestens sein?
4. Warum reicht eine Prüfung der Datei allein nicht?

---

### Modul 10: Security Operations, Incident Response und Compliance
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: ein DNSSEC-Problem mit einem Diagnoseskript einer Ursache zuordnen (abgelaufen, manipuliert, falscher DS).
  * Nach Abschluss dieses Moduls kann der Lernende: beweise sichern und mit Prüfsummen belegen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Zone gegen eine Compliance-Checkliste prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: ein Runbook für DNSSEC-Störungen schreiben.
* **Voraussetzungen:** Module 06 bis 09.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 10.1 | DNSSEC im SOC: Ereignisse und Rollen | 1 |
| 10.2 | Störungsarten und Ursachen | 1.5 |
| 10.3 | Diagnoseskript | 1.5 |
| 10.4 | Beweissicherung | 1 |
| 10.5 | Compliance-Anforderungen | 1 |
| 10.6 | Runbooks und Eskalation | 1 |
| 10.7 | Kommunikation mit Registrar und Anbietern | 1 |
| 10.8 | Fehlersuche und Nachbereitung | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Drei Störfälle erzeugen:** Erzeuge Zonen mit abgelaufenen Signaturen, manipulierten Daten und falschem DS.
2. **Diagnose:** Ordne jeden Fall automatisch zu.
3. **Beweise sichern:** Sichere die Ausgaben mit Prüfsummen.
4. **Compliance-Prüfung:** Prüfe die Zone gegen Mindestanforderungen.
5. **Runbook:** Schreibe ein Runbook (Entwurf).

Die ausgearbeitete Übung mit Schritten steht in `10-security-operations-incident-response-und-compliance/10.1-security-operations-incident-response-und-compliance.md`.

#### Kontrollfragen
1. Woran erkennt man abgelaufene Signaturen?
2. Wie unterscheidet sich falscher DS von manipulierten Daten?
3. Warum Beweise mit Prüfsumme sichern?
4. Welche Mindestanforderungen sind sinnvoll?

---

### Modul 11: Automation, Dokumentation und Governance
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: ein Signierskript schreiben, das nur bei Bedarf neu signiert (idempotent).
  * Nach Abschluss dieses Moduls kann der Lernende: bIND mit `dnssec-policy` und `inline-signing` die Signierung selbst verwalten lassen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Richtlinie dokumentieren (Algorithmen, Laufzeiten, Verantwortliche).
  * Nach Abschluss dieses Moduls kann der Lernende: änderungen an der Zonenkonfiguration nachvollziehbar halten.
* **Voraussetzungen:** Module 05 bis 09.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 11.1 | Signierskript und Zeitplaner | 1.5 |
| 11.2 | dnssec-policy | 1.5 |
| 11.3 | Inline-Signing | 1 |
| 11.4 | CDS und CDNSKEY | 1 |
| 11.5 | Dokumentation | 1 |
| 11.6 | Versionsverwaltung | 1 |
| 11.7 | Rollen und Verantwortung | 1 |
| 11.8 | Fehlersuche: Automatik signiert nicht | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Signierskript:** Schreibe ein Skript, das nur bei Bedarf neu signiert.
2. **Zweimal ausführen:** Zeige die Idempotenz.
3. **dnssec-policy:** Lass BIND die Zone selbst signieren.
4. **Richtlinie dokumentieren:** Erzeuge die Dokumentation aus der Konfiguration.
5. **Versionsverwaltung:** Halte Zone und Richtlinie in `git`.

Die ausgearbeitete Übung mit Schritten steht in `11-automation-dokumentation-und-governance/11.1-automation-dokumentation-und-governance.md`.

#### Kontrollfragen
1. Was leistet `dnssec-policy`?
2. Wozu `inline-signing`?
3. Warum prüft das Skript Zonenänderung und Restlaufzeit?
4. Warum gehören Schlüssel nicht in die Versionsverwaltung?

---

### Modul 12: Migration, Kosten, Resilienz und Roadmap
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: eine schrittweise Einführung von DNSSEC planen (TTL senken, signieren, DS, prüfen).
  * Nach Abschluss dieses Moduls kann der Lernende: einen Algorithmus-Wechsel als Zeitplan darstellen.
  * Nach Abschluss dieses Moduls kann der Lernende: kosten und Aufwand mit erfundenen Zahlen rechnen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Wiederherstellung der Schlüssel aus einer Sicherung testen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Roadmap (30-60-90 Tage) formulieren.
* **Voraussetzungen:** Module 05 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 12.1 | Einführung in Schritten | 1.5 |
| 12.2 | Rückweg und Notfallplan | 1 |
| 12.3 | Algorithmus-Wechsel | 1 |
| 12.4 | Kostenmodell | 1 |
| 12.5 | Resilienz: Signaturdauer und Ausfall | 1 |
| 12.6 | Schlüsselsicherung und Wiederherstellung | 1 |
| 12.7 | Lieferanten und Registrar | 1 |
| 12.8 | Roadmap | 1.5 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Einführungsplan:** Berechne die Wartezeiten der Einführung.
2. **Algorithmus-Wechsel:** Stelle den Zeitplan dar.
3. **Kosten:** Rechne Betrieb und Risiko.
4. **Schlüssel-Wiederherstellung:** Sichere und stelle die Schlüssel wieder her.
5. **Roadmap:** Schreibe die Roadmap.

Die ausgearbeitete Übung mit Schritten steht in `12-migration-kosten-resilienz-und-roadmap/12.1-migration-kosten-resilienz-und-roadmap.md`.

#### Kontrollfragen
1. Warum TTL vor der Einführung senken?
2. Wie schaltet man DNSSEC sicher wieder ab?
3. Welche Kosten sind bei DNSSEC am größten?
4. Was beweist der Wiederherstellungstest?

---
