# Anmerkungen zum Lehrplan DNS Security (DNSSEC)

Beim Ausarbeiten aufgefallene Punkte zur Excel-Vorlage „Lehrplan - DNS Security (DNSSEC).xlsx“. Die Vorlage hat **12 Module mit 113 Stunden** (entspricht etwa 150 Unterrichtseinheiten zu 45 Minuten); die Ausarbeitung nutzt wie die übrigen Kurse 108 Unterrichtseinheiten (12 mal 9).

| Nr. | Modul | Befund | Vorschlag |
|---|---|---|---|
| 1 | alle | **Umfang:** Die Vorlage nennt 8 bis 10 Stunden je Modul; ausgearbeitet wurden je Modul neun Unterrichtseinheiten (6,75 Stunden). | Zeiten in `lehrplan.md` auf neun Einheiten umgerechnet. |
| 2 | alle | **Prioritäten:** Module 1 bis 9 haben Priorität 1, die Module 10 bis 12 Priorität 2. | übernommen. |
| 3 | alle | **Detailtexte:** Die Details der Vorlage sind allgemein formuliert und je Modul ähnlich. | Inhalte aus den Modultiteln und dem Stand von BIND 9.18 abgeleitet. |
| 4 | 05 | **Rollover:** Ein KSK-Rollover braucht einen Elternbetreiber; im Labor nur ZSK-Rollover ausgeführt. | KSK-Rollover als offener Punkt. |
| 5 | 08 | **DNS-Sicherheit jenseits von DNSSEC:** Die Vorlage nennt viele Maßnahmen (Filter, Privatsphäre); manche ließen sich nicht im Container ausführen (DoT/DoH). | TSIG, Zugriffslisten und Syntaxprüfung ausgeführt, DoT nicht. |
| 6 | alle | **Fachliche Durchsicht:** Die Texte wurden nicht von einer Fachperson durchgesehen; RFC 4033 bis 4035, 5155, 6781 und die BIND-Dokumentation wurden nicht gelesen. | Durchsicht durch eine Fachperson. |
