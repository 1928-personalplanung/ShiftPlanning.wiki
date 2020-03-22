### Allgemein
Wir entschieden uns bewusst zum Einsatz von Web Technologien für die Frontend-Schicht, da mit dieser Sichergestellt ist, dass zum einen eine Möglichst hohe Anzahl an Nutzern Zugang zum Projekt erhalten und die Portierungsmöglichkeiten am Größten sind. Zudem ist die Nutzung der Web Technologien im Browser prädestiniert, um genutzt werden zu können, ohne das aufwändige Installationsprozesse notwendig sind. 
Frameworks unterstützen den Entwickler hierbei bei der Entwicklung. Für unser Projekte haben wir uns dafür entschlussen hier auf einen von Google bereitgestellten Technology Stack: Angular zu setzen.

### Angular CLI
Angular CLI steht für Angular Command Line Interface. Wie der Name schon sagt, handelt es sich um ein Befehlszeilenwerkzeug zum erstellen, warten und entwickeln von Angular-Anwendungen. Der Hauptvorteil von CLIs liegt darin, Projekt-Setup, Installation und Konfiguration in Form von bereitgestellten Befehlsketten zu realisieren. Alle erforderlichen Abhängigkeiten und Anbindungen zu Entwicklungsumgebung Bestandteilen wird von  CLI automatisiert bereitgestellt. Zudem unterstützt CLI bei der Einbindung von weiteren Bibliotheken und bei der Erstellung von Komponenten und Services. Abgerundet wird die Funktionsweise durch mechanismen die bei Aktualisierungen, Tests und Veröffentlichungen helfen.

### Angular
Als technologischen Kern für die Frontend-Schicht viel unsere Entscheidung auf Angular in der aktuellen Version (9). Hauptgründe hierfür sind:

* Große Community und internationaler Entwicklerpool
* Kernentwicklung unter der Schirmherrschaft von Google
* strikte Trennung von Programmierung und Styling. Hierdurch wird ein verteiltes Arbeiten von Programmierern und Entwicklern ermöglicht.
* Vielfältige Portierungsmöglichkeiten (Web, Desktop, Handheld Devices, Embedded Systems)

### Angular Material
Um den Nutzern den Einstieg in die Nutzung möglichst zu erleichtern, entschieden wir uns für den Einsatz des weit verbreiteten Material Design, einem von Google entwickelten UI Framework mit hohem Wiedererkennungswert. Durch die stringente Nutzerführung und die abgestimmte Design/Animationskomposition wird ein optimaler Joy of Use angestrebt, der dem Nutzer die Anwendung spielerisch von der Hand gehen lässt.
Material ist den Meisten Anwender von dem Google Betriebssystem Android bekannt. Auch hier werden die Konzepte genutzt, um nicht nur auf dem Desktop und Tablet perfekte Ergebnisse zu erzielen sonder auch auf dem Smartphones.

### REST
Für Die Kommunikation zwischen Backend und Frontend haben wir uns auf den REST Standard geeinigt. Diese Wahl ermöglicht uns eine schnelle und effiziente Kommunikation. Mit REST lässt sich eine unabhängige Kommunikation zwischen den Schichten ermöglichen, was den Vorteil mit sich bringt, dass Technologien austauschbar bleiben. So ist es ohne Probleme möglich, z. B. im Frontend Angular durch andere Frameworks zu ersetzen, ferner dies notwendig oder empfehlenswert wäre. Gleiches gilt in diesem Kontext selbstverständlich auch für die eingesetzten Backend-Technologien.

### json-server
Während der Entwicklung des Frontends ist es immer hilfreich, auf lokale Testsystem setzen zu können, die ohne großen Ballast eine Backend Infrastruktur simulieren. 
Für den Webserver selbst bietet hier Webpack tolle Möglichkeiten, die Huckepack mit Angular-CLI ausgeliefert werden.
Für die Simulation der Datenbank und der REST-Schnittstellen haben wir uns für JSON-Server entschlossen. Mit JSON-Server erhält man eine vollständige REST-API auf Basis einer JSON-Struktur die auf der Festplatte abgelegt wird. Dabei wird die lokale Datei als Datenbank-Ersatz benutzt, d.h. neue Datensätze oder Aktualisierungen werden unmittelbar in die JSON geschrieben und lassen sich so im Team teilen.
