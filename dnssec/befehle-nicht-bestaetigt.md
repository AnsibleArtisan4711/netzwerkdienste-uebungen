# Befehle und Aussagen, die nicht bestätigt sind

Prüfliste für den ersten Durchlauf in einer eigenen Umgebung: Befund und Datum eintragen, danach den Hinweis in der Übung entfernen. Legende: **L** = im Labor (Cloud-Container) ausgeführt; **–** = nicht ausgeführt.

| Modul | Befehl oder Aussage | Status | Nächster Schritt |
|---|---|---|---|
| alle | Betrieb im öffentlichen DNS, DS beim Registrar, Root-Anker | – | mit einer eigenen Test-Domain und einem Registrar prüfen |
| 01 bis 12 | BIND-Befehle (`named`, `dig`, `dnssec-*`) | L | mit einer anderen BIND-Version wiederholen |
| 03 | Aussage zur ECDSA-Rohgröße von 64 Bytes | – (Allgemeinwissen) | Messung oder RFC 6605 lesen |
| 05 | Wartezeiten nach Formel | – (Modell) | RFC 6781 und Betriebsanleitung lesen |
| 06 | DS-Hinterlegung beim Registrar | – | Registrar-Dokumentation lesen |
| 08 | DoT/DoH-Konfiguration | – (nur Beispiel) | mit Zertifikat in einem Labor einrichten |
| 08 | RRL und QNAME-Minimierung (Verhalten) | – (nur Syntax) | unter Last mit `dnsperf` prüfen |
| 10 | Compliance-Grenzwerte | – (erfunden) | mit den Vorgaben der eigenen Organisation vergleichen |
| 11 | Zeitplaner (cron, Timer), CDS/CDNSKEY-Automatik | – | mit einem unterstützenden Elternbetreiber prüfen |
| 12 | Rückweg (DS entfernen), Preise | – | mit dem Registrar abstimmen; Preise erfunden |
