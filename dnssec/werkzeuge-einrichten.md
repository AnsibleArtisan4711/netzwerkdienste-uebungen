# Werkzeuge einrichten (DNS Security und DNSSEC)

*Erstellt am 18.12.2026. Die Übungen wurden im Cloud-Container ausgeführt (Ubuntu 24.04, BIND 9.18, OpenSSL 3.0, dnspython 2.6, Python 3.13).*

## Was du brauchst

| Was | Wofür |
|---|---|
| Linux (Ubuntu 24.04 in VM oder WSL) | alle Übungen |
| `bind9`, `bind9-utils`, `bind9-dnsutils` | `named`, `dnssec-*`, `dig` |
| `openssl` | Modul 03 |
| Python 3 mit `dnspython` | Auswertung signierter Zonen (Module 04 bis 12) |
| `git` | Module 11 |
| Administratorrechte | `named -u root`, `pkill named` |

Installation unter Ubuntu: `sudo apt install bind9 bind9-utils bind9-dnsutils openssl python3-dnspython git`. Ein vom System gestarteter `named`-Dienst belegt Port 53 und stört die Übungen nicht, die Ports 5353 bis 5355 verwenden; `pkill named` in den Übungen beendet **alle** `named`-Prozesse, auch den Systemdienst. Dann zuerst `sudo systemctl stop named` oder auf einer Übungsmaschine arbeiten.

## Regeln

Alle Daten sind erfunden. Schlüssel nie weitergeben. Nur Loopback-Adressen.

## Aufräumen

Jede Übung löscht ihren Ordner `~/dn-NN` und beendet `named`.
