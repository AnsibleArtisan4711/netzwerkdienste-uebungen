# Befehle und Aussagen, die nicht bestätigt sind

Prüfliste für den ersten Durchlauf in einer eigenen Umgebung: Befund und Datum eintragen, danach den Hinweis in der Übung entfernen. Legende: **L** = im Labor (Cloud-Container) ausgeführt; **–** = nicht ausgeführt.

| Modul | Befehl oder Aussage | Status | Nächster Schritt |
|---|---|---|---|
| alle | Betrieb mit echten Anwendungen und echten Daten | – | in einem Test-Verzeichnis wiederholen |
| 01 bis 12 | OpenLDAP-Befehle und Konfigurationsdirektiven | L | mit einer anderen OpenLDAP-Version wiederholen |
| 06 | Zertifikate einer vertrauten CA, Erneuerung | – (selbst signiert) | mit der eigenen CA prüfen |
| 07 | 389 Directory Server, AD LDS | – (nur Beschreibung) | in einer Testumgebung aufbauen |
| 08 | `sssd`/`nslcd`-Anbindung, Windows-Domänenbeitritt | – (nur Konfigurationsbeispiel) | mit einem Test-Client ausführen |
| 09 | Lastverteiler, Multi-Provider, Verhalten bei Ausfall | – | in einer Testumgebung ausführen |
| 09 | Antwortzeitunterschied durch Index | – (hier nicht messbar) | mit größeren Datenmengen auf echter Hardware messen |
| 10 | Prometheus, `syslog`, `logrotate` | – (Skript im Labor) | mit der Überwachung der Organisation prüfen |
| 11 | Anbindung an Personalsystem, Entra ID, Active Directory | – | in einer Testumgebung ausführen |
| 12 | Kosten, Stundensätze, Fristen | – (erfunden) | durch eigene Zahlen ersetzen |
