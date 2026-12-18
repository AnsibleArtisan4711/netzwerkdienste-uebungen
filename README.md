# Netzwerkdienste – Übungsreihen

Praxisnahe Übungsreihen zu Netzwerkdiensten, jeweils mit Windows-Server und Linux, aufgebaut als Labor mit Hyper-V. Jede Reihe liegt in einem eigenen Ordner mit Modulen, Skripten und echten Beispielausgaben.

## Reihen

| Ordner | Thema | Stand |
|---|---|---|
| [`dns-grundlagen/`](dns-grundlagen/) | DNS-Grundlagen mit Windows-DNS und BIND 9 (12 Module, 112 Übungseinheiten) | fertig |
| [`dnssec/`](dnssec/) | DNS Security und DNSSEC mit BIND 9.18 (12 Module, 108 UE) | fertig |
| [`ldap/`](ldap/) | LDAP und Verzeichnisdienste mit OpenLDAP 2.6 (12 Module, 108 UE) | fertig |
| `dhcp/` | DHCP | fertig |

## Aufbau jeder Reihe

- Modulordner `NN-titel-mit-bindestrichen/` mit Übungstext (`.md`), Skripten und `beispiele/`
- eigenes `README.md` mit Laborbeschreibung und Teststatus der Reihe

## Lizenz

- Code und Skripte: MIT, siehe [`LICENSE`](LICENSE)
- Texte: CC BY 4.0, siehe [`LICENSE-DOCS.md`](LICENSE-DOCS.md)

Der Teststatus jeder Reihe steht in deren README. Er nennt, was real ausgeführt und was nur geprüft, aber nicht ausgeführt wurde.
