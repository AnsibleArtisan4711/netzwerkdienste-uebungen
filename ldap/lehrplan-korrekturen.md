# Anmerkungen zum Lehrplan LDAP

Beim Ausarbeiten aufgefallene Punkte zur Excel-Vorlage „Lehrplan - LDAP.xlsx“. Die Vorlage hat **12 Module**; die Ausarbeitung nutzt wie die übrigen Kurse 108 Unterrichtseinheiten (12 mal 9).

| Nr. | Modul | Befund | Vorschlag |
|---|---|---|---|
| 1 | alle | **Umfang:** Die Vorlage nennt je Modul mehr Stunden als die Ausarbeitung bietet. | Zeiten auf neun Unterrichtseinheiten je Modul umgerechnet. |
| 2 | alle | **Prioritäten:** Module 1 bis 10 haben Priorität 1, die Module 11 und 12 Priorität 2. | übernommen. |
| 3 | 07 | **Produkte:** Die Vorlage nennt OpenLDAP, 389 Directory Server und AD LDS gleichrangig; ausgeführt wurde nur OpenLDAP. | 389 DS und AD LDS sind nur beschrieben. |
| 4 | 09 | **Index und Performance:** Ein Antwortzeitgewinn durch den Index war bei 20 000 Einträgen nicht messbar; belegt ist nur der Suchplan. | Messung mit größeren Daten als offener Punkt. |
| 5 | 12 | **Standardgrenzen:** Die Standardgröße der `mdb`-Datenbank (10 MiB) und die Treffergrenze (500) führten beim Laden großer Mengen zu Fehlern. | In den Übungen mit `maxsize` und `sizelimit` behandelt. |
| 6 | alle | **Fachliche Durchsicht:** Die Texte wurden nicht von einer Fachperson durchgesehen; die RFCs 4510 bis 4519 und die OpenLDAP-Dokumentation wurden nicht gelesen. | Durchsicht durch eine Fachperson. |
