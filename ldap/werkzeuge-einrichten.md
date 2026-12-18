# Werkzeuge einrichten (LDAP und Verzeichnisdienste)

*Erstellt am 18.12.2026. Die Übungen wurden im Cloud-Container ausgeführt (Ubuntu 24.04, OpenLDAP 2.6.10, OpenSSL 3.0, Python 3.13).*

## Was du brauchst

| Was | Wofür |
|---|---|
| Linux (Ubuntu 24.04 in VM oder WSL) | alle Übungen |
| `slapd`, `ldap-utils` | Server und Werkzeuge (`ldapsearch`, `ldapadd`, `slapadd`, `slapcat`, `slaptest`, `slapacl`, `slapindex`) |
| `openssl` | Modul 06 |
| Python 3 | Auswertungen und Skripte (ab Modul 04) |
| Administratorrechte | Modul 06 (`/etc/hosts`), Start von `slapd` als `root` zur Vereinfachung |

Installation unter Ubuntu: `sudo apt install slapd ldap-utils openssl python3`. Die Installation startet unter Umständen einen Systemdienst `slapd` auf Port 389; die Übungen verwenden eigene Ports (3890, 3891, 6360) und eigene Konfigurationen und beenden mit `pkill slapd` **alle** `slapd`-Prozesse, auch den Systemdienst. Auf einer Übungsmaschine arbeiten oder vorher `sudo systemctl stop slapd`.

## Regeln

Alle Daten sind erfunden. Passwörter und Schlüssel sind Wegwerf-Werte. Nur Loopback-Adressen.

## Aufräumen

Jede Übung beendet `slapd` und löscht ihren Ordner `~/ld-NN`; Modul 06 entfernt den Eintrag aus `/etc/hosts`.
