# Lehrplan: LDAP

| Eigenschaft | Details |
| :--- | :--- |
| **Zielgruppe** | Systemadministratoren und IT-Support-Mitarbeitende, die Verzeichnisdienste betreiben oder anbinden (Raum Österreich/EU) |
| **Vorkenntnisse** | Linux-Kommandozeile, Grundkenntnisse in Netzwerk und Python |
| **Gesamtumfang** | 12 Module, 108 UE (zu 45 Minuten; 81 Stunden) |
| **Fokus-Technologien** | OpenLDAP 2.6 (slapd, ldap-utils), Schema, ACL, TLS, syncrepl, Sicherung, Überwachung, Synchronisation |
| **Thematische Abgrenzung (Out of Scope)** | Kein Betrieb mit echten Daten, kein Active-Directory-Aufbau, keine Rechtsberatung. Es werden keine fremden Verzeichnisse abgefragt. |

## A. Kursübersicht & Metadaten

### 1. Tabellarische Gesamtübersicht (Master-Tabelle)

| Modul-Nr. | Modultitel | Priorität (1/2/3) | Stunden (UE) |
|---|---|---|---|
| 1 | Grundlagen, Verzeichnisdienste und Zielbild | 1 | 9 |
| 2 | Datenmodell, Schema und Objektklassen | 1 | 9 |
| 3 | DIT-Design und Naming | 1 | 9 |
| 4 | Abfragen und Filter | 1 | 9 |
| 5 | Bind, Authentifizierung und ACL | 1 | 9 |
| 6 | TLS und Zertifikate | 1 | 9 |
| 7 | Serverbetrieb (OpenLDAP, 389 DS, AD LDS) | 1 | 9 |
| 8 | Integration von Anwendungen und Betriebssystemen | 1 | 9 |
| 9 | Replikation, Hochverfügbarkeit und Performance | 1 | 9 |
| 10 | Monitoring, Logging und Audit | 1 | 9 |
| 11 | Migration, Synchronisation und Identity-Integration | 2 | 9 |
| 12 | Governance, Kosten, BCDR und Roadmap | 2 | 9 |
| **Gesamt** | 12 Module | | **108** |

### 2. Quellen

**Verwendet:** die Excel-Vorlage „Lehrplan - LDAP.xlsx“ (Modul- und Detail-Blatt). **Nicht gelesen:** RFC 4510 bis 4519, OpenLDAP-Administratorhandbuch. Aussagen zu Protokoll und Betrieb sind Allgemeinwissen; alle Ausgaben stammen aus Läufen im Container.

### 3. Labor-Setup & Rahmenbedingungen

Eine Linux-Umgebung (Ubuntu 24.04 in VM oder WSL) mit OpenLDAP 2.6; kein echtes Verzeichnis.

## B. Detaillierter Modulaufbau

### Modul 1: Grundlagen, Verzeichnisdienste und Zielbild
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: ein Verzeichnis von einer relationalen Datenbank abgrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen eigenen `slapd` aufbauen und mit `ldapsearch` abfragen.
  * Nach Abschluss dieses Moduls kann der Lernende: den Aufbau eines Eintrags (DN, Attribute, Objektklassen) lesen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Wurzel des Servers (`rootDSE`) auswerten.
* **Voraussetzungen:** Grundkenntnisse in der Linux-Kommandozeile. Keine LDAP-Vorkenntnisse.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 1.1 | Verzeichnis versus Datenbank | 1.5 |
| 1.2 | LDAP im Überblick: Ports, Operationen | 1.5 |
| 1.3 | Aufbau eines Eintrags | 1 |
| 1.4 | Server aufsetzen | 1 |
| 1.5 | Abfragen und rootDSE | 1 |
| 1.6 | Produkte im Überblick | 1 |
| 1.7 | Einsatzszenarien | 1 |
| 1.8 | Fehlersuche: Server startet nicht | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server konfigurieren:** Lege eine `slapd.conf` mit Datenbank `dc=example,dc=com` an.
2. **Daten laden:** Lade die Basiseinträge und starte den Server.
3. **Abfragen:** Frage den ganzen Baum anonym ab.
4. **`rootDSE`:** Lies die Eigenschaften des Servers.
5. **Eintrag lesen:** Bestimme DN, Objektklassen und Attribute eines Eintrags.

Die ausgearbeitete Übung mit Schritten steht in `01-grundlagen-verzeichnisdienste-und-zielbild/01.1-grundlagen-verzeichnisdienste-und-zielbild.md`.

#### Kontrollfragen
1. Wodurch unterscheidet sich ein Verzeichnis von einer relationalen Datenbank?
2. Was ist ein DN?
3. Was liefert die `rootDSE`?
4. Warum braucht jeder Eintrag eine Objektklasse?

---

### Modul 2: Datenmodell, Schema und Objektklassen
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: strukturelle und hilfsweise Objektklassen unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Schemaverletzung erkennen und deuten.
  * Nach Abschluss dieses Moduls kann der Lernende: ein eigenes Attribut und eine eigene Objektklasse definieren.
  * Nach Abschluss dieses Moduls kann der Lernende: das Schema des Servers abfragen.
* **Voraussetzungen:** Modul 01.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 2.1 | Attribute, Syntaxen, Vergleichsregeln | 1.5 |
| 2.2 | Objektklassen: strukturell und hilfsweise | 1.5 |
| 2.3 | Standardschemas | 1 |
| 2.4 | Schemaverletzung erkennen | 1 |
| 2.5 | Eigenes Schema | 1 |
| 2.6 | Schema abfragen | 1 |
| 2.7 | Änderungsregeln | 1 |
| 2.8 | Fehlersuche: Schemafehler | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Daten:** Starte den Server mit den Basiseinträgen und lege Personen an.
2. **Schemaverletzung:** Versuche, eine Person ohne Nachnamen anzulegen.
3. **Eigenes Schema:** Definiere das Attribut `kostenstelle` und die Hilfsklasse `firmenPerson`.
4. **Eintrag erweitern:** Ergänze eine Person um die Hilfsklasse.
5. **Schema abfragen:** Lies die Definition von `inetOrgPerson` aus dem Server.

Die ausgearbeitete Übung mit Schritten steht in `02-datenmodell-schema-und-objektklassen/02.1-datenmodell-schema-und-objektklassen.md`.

#### Kontrollfragen
1. Was ist der Unterschied zwischen `MUST` und `MAY`?
2. Was bedeutet `AUXILIARY`?
3. Warum lehnt der Server den Eintrag von Dora ab?
4. Wozu dient eine OID?

---

### Modul 3: DIT-Design und Naming
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: einen Verzeichnisbaum entwerfen (flach versus tief).
  * Nach Abschluss dieses Moduls kann der Lernende: rDN-Attribute sinnvoll wählen.
  * Nach Abschluss dieses Moduls kann der Lernende: einträge umbenennen und verschieben.
  * Nach Abschluss dieses Moduls kann der Lernende: sonderzeichen in DNs behandeln.
* **Voraussetzungen:** Modul 01 und 02.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 3.1 | DN und RDN | 1.5 |
| 3.2 | Flache und tiefe Bäume | 1.5 |
| 3.3 | Stabile Namen | 1 |
| 3.4 | Umbenennen und Verschieben | 1 |
| 3.5 | Sonderzeichen | 1 |
| 3.6 | Gruppen statt Baumstruktur | 1 |
| 3.7 | Entwurfsprüfung | 1 |
| 3.8 | Fehlersuche: DN nicht gefunden | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Daten:** Starte den Server mit Personen.
2. **Umbenennen:** Ändere den RDN einer Person von `uid=ben` in `uid=benjamin`.
3. **Verschieben:** Verschiebe eine Person in eine neue Organisationseinheit.
4. **Sonderzeichen:** Lege eine Person mit Komma im Namen an.
5. **Entwurf prüfen:** Zähle Ebenen und Einträge je Ebene.

Die ausgearbeitete Übung mit Schritten steht in `03-dit-design-und-naming/03.1-dit-design-und-naming.md`.

#### Kontrollfragen
1. Warum ist `uid` ein besserer RDN als `cn`?
2. Wann ist ein tiefer Baum ungünstig?
3. Wie maskiert man ein Komma im DN?
4. Was macht `-r` bei `ldapmodrdn`?

---

### Modul 4: Abfragen und Filter
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: suchbereich (`scope`) und Basis richtig setzen.
  * Nach Abschluss dieses Moduls kann der Lernende: filter mit UND, ODER, NICHT und Platzhaltern schreiben.
  * Nach Abschluss dieses Moduls kann der Lernende: antworten mit Attributlisten und Limits begrenzen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Suche als Skript auswerten.
* **Voraussetzungen:** Modul 01 bis 03.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 4.1 | Suchbasis und Suchbereich | 1.5 |
| 4.2 | Filtersyntax | 1.5 |
| 4.3 | Platzhalter und Vergleiche | 1 |
| 4.4 | Attributlisten | 1 |
| 4.5 | Limits | 1 |
| 4.6 | Auswertung im Skript | 1 |
| 4.7 | Typische Abfragen | 1 |
| 4.8 | Fehlersuche: keine Treffer | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Daten:** Lade drei Personen.
2. **Suchbereiche:** Vergleiche `base`, `one` und `sub`.
3. **Filter:** Suche mit UND, ODER, NICHT und Platzhalter.
4. **Begrenzung:** Setze ein Limit und beobachte den Fehler.
5. **Auswertung:** Zähle Personen je Abteilung.

Die ausgearbeitete Übung mit Schritten steht in `04-abfragen-und-filter/04.1-abfragen-und-filter.md`.

#### Kontrollfragen
1. Welche Suchbereiche gibt es?
2. Wie schreibt man UND, ODER und NICHT?
3. Was bewirkt `sizelimit`?
4. Warum soll man nur benötigte Attribute anfordern?

---

### Modul 5: Bind, Authentifizierung und ACL
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: anonymen und authentifizierten Bind unterscheiden.
  * Nach Abschluss dieses Moduls kann der Lernende: zugriffsregeln (ACL) für Attribute und Teilbäume schreiben.
  * Nach Abschluss dieses Moduls kann der Lernende: fehlercodes 49 und 50 deuten.
  * Nach Abschluss dieses Moduls kann der Lernende: eine ACL mit `slapacl` testen.
* **Voraussetzungen:** Modul 01 bis 04.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 5.1 | Bind-Arten | 1.5 |
| 5.2 | Passwörter und Hashes | 1 |
| 5.3 | ACL-Syntax | 1.5 |
| 5.4 | Auswertungsreihenfolge | 1 |
| 5.5 | Gruppen in ACLs | 1 |
| 5.6 | Passwort ändern | 1 |
| 5.7 | ACLs testen | 1 |
| 5.8 | Fehlersuche: Fehler 49 und 50 | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit ACL:** Konfiguriere Zugriffsregeln und lade Personen und eine Gruppe.
2. **Anmelden:** Prüfe anonymen, gültigen und ungültigen Bind.
3. **Sichtbarkeit:** Vergleiche, was anonym und als Anna sichtbar ist.
4. **Schreibrechte:** Ändere die eigene und eine fremde Adresse.
5. **ACL testen:** Teste Rechte mit `slapacl`.

Die ausgearbeitete Übung mit Schritten steht in `05-bind-authentifizierung-und-acl/05.1-bind-authentifizierung-und-acl.md`.

#### Kontrollfragen
1. Warum verweigert der Server Anna das Lesen von `userPassword`?
2. Welche Regel gilt, wenn zwei passen?
3. Was bedeutet Fehler 49 im Unterschied zu 50?
4. Wozu dient `slapacl`?

---

### Modul 6: TLS und Zertifikate
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: ein Zertifikat mit passendem Namen erzeugen.
  * Nach Abschluss dieses Moduls kann der Lernende: lDAPS und StartTLS unterscheiden und testen.
  * Nach Abschluss dieses Moduls kann der Lernende: einen Namens- und einen Vertrauensfehler deuten.
  * Nach Abschluss dieses Moduls kann der Lernende: tLS am Server vorschreiben.
* **Voraussetzungen:** Modul 05. Der Lauf ändert `/etc/hosts` (Administratorrechte).

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 6.1 | Warum TLS? | 1 |
| 6.2 | LDAPS und StartTLS | 1.5 |
| 6.3 | Zertifikate und Namen | 1.5 |
| 6.4 | Vertrauen: CA und Prüfung | 1 |
| 6.5 | Server konfigurieren | 1 |
| 6.6 | TLS vorschreiben | 1 |
| 6.7 | Zertifikatserneuerung | 1 |
| 6.8 | Fehlersuche: Verbindungsfehler | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Namen und Zertifikat:** Lege einen Testnamen an und erzeuge ein Zertifikat.
2. **Server mit TLS:** Starte den Server auf der Adresse `127.0.0.2` mit TLS.
3. **LDAPS und StartTLS:** Verbinde beide Wege.
4. **Fehlerbilder:** Erzeuge Vertrauens- und Namensfehler.
5. **TLS vorschreiben:** Verweigere Binds ohne Verschlüsselung.

Die ausgearbeitete Übung mit Schritten steht in `06-tls-und-zertifikate/06.1-tls-und-zertifikate.md`.

#### Kontrollfragen
1. Worin unterscheiden sich LDAPS und StartTLS?
2. Warum meldet der Client mit `127.0.0.2` einen Fehler?
3. Was bewirkt `security ssf=128`?
4. Wo gehört der private Schlüssel hin?

---

### Modul 7: Serverbetrieb (OpenLDAP, 389 DS, AD LDS)
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: eine `slapd.conf` in das Verzeichnis `slapd.d` (`cn=config`) umwandeln.
  * Nach Abschluss dieses Moduls kann der Lernende: daten mit `slapcat` sichern und mit `slapadd` wiederherstellen.
  * Nach Abschluss dieses Moduls kann der Lernende: indizes anlegen und aufbauen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Produkte OpenLDAP, 389 DS und AD LDS einordnen.
* **Voraussetzungen:** Modul 01 bis 06.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 7.1 | Konfigurationsformen | 1.5 |
| 7.2 | Start, Stopp, Dienstverwaltung | 1 |
| 7.3 | Sicherung und Wiederherstellung | 1.5 |
| 7.4 | Indizes | 1 |
| 7.5 | Datenbank-Backend | 1 |
| 7.6 | 389 DS im Überblick | 1 |
| 7.7 | AD LDS im Überblick | 1 |
| 7.8 | Fehlersuche: Start- und Importfehler | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Daten:** Starte den Server und lade Personen.
2. **Konfiguration umwandeln:** Wandle `slapd.conf` nach `slapd.d` und starte damit.
3. **Sichern und wiederherstellen:** Sichere mit `slapcat`, lösche und stelle wieder her.
4. **Index:** Füge einen Index hinzu und baue ihn auf.
5. **Produktvergleich:** Lege eine Entscheidungstabelle an.

Die ausgearbeitete Übung mit Schritten steht in `07-serverbetrieb-openldap-389ds-und-ad-lds/07.1-serverbetrieb-openldap-389ds-und-ad-lds.md`.

#### Kontrollfragen
1. Wann ist `cn=config` besser als `slapd.conf`?
2. Was leistet `slapcat`?
3. Wann baut man den Index neu auf?
4. Wofür eignet sich AD LDS?

---

### Modul 8: Integration von Anwendungen und Betriebssystemen
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: das Anmeldemuster „Suchen, dann Binden“ umsetzen.
  * Nach Abschluss dieses Moduls kann der Lernende: ein Dienstkonto mit minimalen Rechten einrichten.
  * Nach Abschluss dieses Moduls kann der Lernende: gruppenzugehörigkeit über `memberOf` abfragen.
  * Nach Abschluss dieses Moduls kann der Lernende: posix-Konten als Passwortliste auswerten.
* **Voraussetzungen:** Modul 05 und 06.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 8.1 | Anmeldemuster | 1.5 |
| 8.2 | Dienstkonten und Rechte | 1 |
| 8.3 | Gruppen und `memberOf` | 1 |
| 8.4 | Injektion vermeiden | 1 |
| 8.5 | Linux-Konten | 1.5 |
| 8.6 | Clients: sssd und nslcd (nur Konfiguration) | 1 |
| 8.7 | Windows und Active Directory im Überblick | 1 |
| 8.8 | Fehlersuche: Anmeldung schlägt fehl | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Konten:** Lege Personen, Gruppe und Dienstkonto an.
2. **Gruppen:** Frage `memberOf` ab.
3. **Anmeldung:** Schreibe ein Skript für Suchen und Binden.
4. **Passwortliste:** Erzeuge aus Posix-Konten Zeilen im Format von `/etc/passwd`.
5. **Client-Anbindung:** Dokumentiere die `sssd`-Einstellungen (nicht ausgeführt).

Die ausgearbeitete Übung mit Schritten steht in `08-integration-anwendungen-und-betriebssysteme/08.1-integration-anwendungen-und-betriebssysteme.md`.

#### Kontrollfragen
1. Warum sucht die Anwendung zuerst und bindet dann?
2. Was ist ein Dienstkonto?
3. Was bewirkt das Overlay `memberof`?
4. Wie verhindert man LDAP-Injektion?

---

### Modul 9: Replikation, Hochverfügbarkeit und Performance
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: einen Provider und einen Consumer mit `syncrepl` einrichten.
  * Nach Abschluss dieses Moduls kann der Lernende: replikationsstand mit `contextCSN` prüfen.
  * Nach Abschluss dieses Moduls kann der Lernende: schreibzugriffe auf dem Consumer als Weiterleitung (Referral) deuten.
  * Nach Abschluss dieses Moduls kann der Lernende: den Nutzen eines Index am Suchplan des Servers belegen.
* **Voraussetzungen:** Modul 01 bis 08.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 9.1 | Replikationsmodelle | 1.5 |
| 9.2 | `syncrepl` einrichten | 1.5 |
| 9.3 | Stand prüfen | 1 |
| 9.4 | Referrals und Schreibpfad | 1 |
| 9.5 | Hochverfügbarkeit im Überblick | 1 |
| 9.6 | Indizes und Suchplan | 1 |
| 9.7 | Größenplanung | 1 |
| 9.8 | Fehlersuche: Replikation hängt | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Provider und Consumer:** Konfiguriere beide Server und starte sie.
2. **Replikation prüfen:** Lege einen Eintrag am Provider an und lies ihn am Consumer.
3. **Stand vergleichen:** Vergleiche `contextCSN` beider Server.
4. **Schreiben am Consumer:** Beobachte den Referral.
5. **Index:** Vergleiche den Suchplan mit und ohne Index für 20 000 Einträge.

Die ausgearbeitete Übung mit Schritten steht in `09-replikation-ha-und-performance/09.1-replikation-ha-und-performance.md`.

#### Kontrollfragen
1. Wozu dient `updateref`?
2. Was zeigt der `contextCSN`?
3. Warum schreiben Anwendungen nur am Provider?
4. Woran erkennt man in der Debug-Ausgabe, dass ein Index genutzt wird?

---

### Modul 10: Monitoring, Logging und Audit
* **Priorität:** 1
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: das Protokoll von `slapd` aktivieren und auswerten.
  * Nach Abschluss dieses Moduls kann der Lernende: den Überwachungsbaum `cn=Monitor` abfragen.
  * Nach Abschluss dieses Moduls kann der Lernende: fehlgeschlagene Anmeldungen zählen und eine Warnung auslösen.
  * Nach Abschluss dieses Moduls kann der Lernende: änderungen mit dem Overlay `auditlog` mitschreiben.
* **Voraussetzungen:** Modul 05 und 09.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 10.1 | Protokollstufen | 1 |
| 10.2 | Protokoll lesen | 1.5 |
| 10.3 | `cn=Monitor` | 1 |
| 10.4 | Auswertung per Skript | 1.5 |
| 10.5 | Auditprotokoll | 1 |
| 10.6 | Alarmierung | 1 |
| 10.7 | Aufbewahrung und Datenschutz | 1 |
| 10.8 | Fehlersuche: lange Antwortzeiten | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Server mit Protokoll:** Starte `slapd` im Vordergrund mit Protokoll in eine Datei und lade Daten.
2. **Anmeldeversuche:** Erzeuge Fehlversuche und lies sie im Protokoll.
3. **Zähler:** Frage `cn=Monitor` ab.
4. **Warnung:** Zähle Fehlversuche je Benutzer und warne bei mehr als drei.
5. **Audit:** Schreibe Änderungen mit `auditlog` mit.

Die ausgearbeitete Übung mit Schritten steht in `10-monitoring-logging-und-audit/10.1-monitoring-logging-und-audit.md`.

#### Kontrollfragen
1. Woran erkennt man im Protokoll einen falschen Passwortversuch?
2. Was liefert `cn=Monitor`?
3. Wozu dient das Overlay `auditlog`?
4. Welche Datenschutzfragen wirft das Protokoll auf?

---

### Modul 11: Migration, Synchronisation und Identity-Integration
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: daten aus einer CSV-Quelle prüfen und nach LDIF umwandeln.
  * Nach Abschluss dieses Moduls kann der Lernende: eine wiederholbare Synchronisation mit Trockenlauf schreiben.
  * Nach Abschluss dieses Moduls kann der Lernende: duplikate und fehlende Pflichtfelder erkennen.
  * Nach Abschluss dieses Moduls kann der Lernende: die Rolle des Verzeichnisses in der Identitätsverwaltung beschreiben.
* **Voraussetzungen:** Modul 03 und 04.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 11.1 | Quellen und führende Systeme | 1 |
| 11.2 | Datenqualität prüfen | 1.5 |
| 11.3 | Abbildung auf das Schema | 1 |
| 11.4 | Delta und Trockenlauf | 1.5 |
| 11.5 | Idempotenz | 1 |
| 11.6 | Löschungen und Aufbewahrung | 1 |
| 11.7 | Identity-Integration im Überblick | 1 |
| 11.8 | Fehlersuche: Importfehler | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Quelle und Server:** Lege die CSV-Datei an und starte einen leeren Server.
2. **Prüfen:** Finde Duplikate und fehlende Felder.
3. **Trockenlauf und Lauf:** Erzeuge das Delta und wende es an.
4. **Zweiter Lauf:** Prüfe die Wiederholbarkeit.
5. **Änderung in der Quelle:** Ändere die Quelle und synchronisiere erneut.

Die ausgearbeitete Übung mit Schritten steht in `11-migration-synchronisation-und-identity-integration/11.1-migration-synchronisation-und-identity-integration.md`.

#### Kontrollfragen
1. Was heißt idempotent?
2. Warum gibt es einen Trockenlauf?
3. Warum löscht das Skript nichts?
4. Wie behandelt man doppelte Schlüssel in der Quelle?

---

### Modul 12: Governance, Kosten, BCDR und Roadmap
* **Priorität:** 2
* **Zeitaufwand:** 9 UE
* **Überprüfbare Lernziele:**
  * Nach Abschluss dieses Moduls kann der Lernende: verantwortlichkeiten für das Verzeichnis festlegen.
  * Nach Abschluss dieses Moduls kann der Lernende: betriebskosten und Wiederherstellungsziele (RPO, RTO) modellieren.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Wiederherstellung durchführen und messen.
  * Nach Abschluss dieses Moduls kann der Lernende: eine Roadmap für 90 Tage skizzieren.
* **Voraussetzungen:** Modul 01 bis 11.

#### Tabelle „Lerneinheiten laut Lehrplan“
| Einheit | Inhalt | Stunden (UE) |
| :--- | :--- | :--- |
| 12.1 | Rollen und Verantwortung | 1 |
| 12.2 | Betriebshandbuch | 1 |
| 12.3 | Kostenmodell | 1 |
| 12.4 | RPO, RTO und Sicherungskonzept | 1.5 |
| 12.5 | Wiederherstellung üben | 1.5 |
| 12.6 | Lebenszyklus und Support | 1 |
| 12.7 | Datenschutz und Löschung | 1 |
| 12.8 | Roadmap | 1 |

*Summe der Einheiten: 9 UE.*

#### Praxisaufgaben (Hands-on Lab)

1. **Verzeichnis mit Daten:** Starte einen Server mit 20 000 Einträgen.
2. **Sicherung:** Sichere und messe Größe und Dauer.
3. **Wiederherstellung:** Lösche die Datenbank und stelle wieder her.
4. **Kosten und Ziele:** Rechne ein Modell.
5. **RACI und Roadmap:** Lege beide Dokumente an.

Die ausgearbeitete Übung mit Schritten steht in `12-governance-kosten-bcdr-und-roadmap/12.1-governance-kosten-bcdr-und-roadmap.md`.

#### Kontrollfragen
1. Was unterscheidet RPO und RTO?
2. Warum ersetzt Replikation keine Sicherung?
3. Was belegt ein Wiederherstellungstest?
4. Wer legt fest, wann ein Konto gelöscht wird?

---
