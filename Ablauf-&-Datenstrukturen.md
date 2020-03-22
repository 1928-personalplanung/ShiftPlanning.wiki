### Ablauf
Grundsätzlich Bedarf die Anwendung natürlich mehrere Views, um z. B. Stationen und Mitarbeiter zu Verwalten. Oder auch Mitarbeiter Gruppen, Urlaubszeiten und Berechtigungssysteme zu steuern.

All dies hoffen wir in naher Zukunft umsetzen zu können aber für den #WirVsVirus Hackathon lag unsere Hauptaugen in der Darstellung der Hauptansicht - die Ansicht, die uns im Falle eines Corona-Vorfalls unterstützt, Infektionsgefahren aufdeckt, Stations-Planungen übernimmt und Auslastung darstellt.

### Initialisierung
Bei der Initialisierung der Hauptansichten werden aus der Datenbank die Stationabhägigen Informationen für Mitarbeitern geladen, die im Verlauf noch detaillierter beschrieben werden. Die Informationen werden Zielgerichtet für den Zeitraum geladen, den der Benutzer im Kopf der Anwendung auswählen kann. Selbstverständlich ist jeder Zeit der Wechsel der Station möglich, ferner der Anwender die benötigten Rechte besetzt.

### Stationen
Stationen bilden im Moment nur die Basis um eine große Gruppe von Mitarbeitern auf zu Planen. Pro Station gibt es einen Dienstplan der mit den Mitarbeitern dieser Station gefüllt werden kann. Als aussicht sollten einzelne Stationen vielleicht noch eine Flag bekommen das die Mitarbeiter als Springer kennzeichnet. Im Falle einer Infektion müssten diese Stations-unabhängig betrachtet werden.

### Mitarbeiter
Ein Mitarbeiter ist eine Arbeitskraft die einer Station, einer Disziplin und einem Arbeitsmodell zugeordnet ist. Er wird mehreren Schichten zugeordnet und besitzt für jeden Krankheits- oder Urlaubsfall einen Mitarbeiter-Details Eintrag.

### Mitarbeiter-Details (TAG)
Ein Mitarbeiter-Details Eintrag ist ein Krankheits- oder Urlaubsfall der einem Mitarbeiter zugeordnet wird. Er enthält Datumsinformationen und eine TypeID mit der unterschiedliche Fälle und besonderheiten (Ansteckungsgefahr) unterschieden werden können. 

### Schicht Typ
Der Schichttype enthält alle Informationen um wirklich stattfindene Schichten zu erzeugen. Anders als ein Kalender, in dem man alle stattfindenden Tage “berechnen” kann, müssen bei einem Schichtplan für jede Schicht Einträge in der Datenbank angelegt werden. Mit den Template Informationen eines Schicht Typs kann man die kompletten Schichten für einen Tag erstellen. So lassen sich verschiedene Schichtsysteme (2-, 3-Schicht, Kernzeit) realisieren.

### Schicht
Eine einzelne Schicht weiß wann sie stattfindet und enthalt Bedingungen die erfüllt sein müssen damit sie als valide gilt. Außerdem werden in einer Hilfstabelle die arbeitenden Mitarbeiter mit einer Schicht verknüpft.

### Arbeitsmodell (WorkMode)
Ein Arbeitsmodell enthält aktuell nur die Informationen wieviele Stunden pro Monat gearbeitet werden. So können z.B. Halb- und Teilzeitstellen umgesetzt werden.

### Disziplin
Eine Disziplin sind die unterschiedlichen Arbeitsbereiche der Mitarbeiter (Pfleger/Therapeut usw.). Dieses Merkmal ist für die Bedingungen einer Schicht wichtig (z.B. soll pro Schicht 3 Pfleger und ein 1 Therapeut anwesend sein).

## Alarm
Wir helfen schon bevor es zu Spät ist: Unsere Anwendung berechnet im Backend den sogenannten Corona-Score. Auf dessen Basis wird ein Nennwert erfasst, der eine Pflegekraft bezugnehmend auf bisheriger Kontakte und Stationen ein Corona-Risiko zuschreibt. Bei der Planung der Schichten kann somit darauf geachtet werden, das die richtigen Pfleger zusammengestellt werden.

### Corona-Fall
Wenn einem Mitarbeiter ein Mitarbeiter-Detail mit dem Merkmal Corona hinzugefügt wird, wird einem als nächster Schritt automatisch eine Liste mit Mitarbeitern angezeigt die in den letzten Tagen gemeinsame Schichten mit dem Betroffenen hatten. Wenn es gewünscht ist können diese Mitarbeiter dann direkt auch als krank markiert werden und werden aus dem Arbeitsplan der nächsten zwei Wochen entfernt.
