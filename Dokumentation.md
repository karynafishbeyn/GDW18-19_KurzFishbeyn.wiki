## Dokumentation GDW WS 2018/2019

## Ein Projekt im Rahmen der Veranstaltung Grundlagen der Web

Gruppe: Karina Fishbeyn, Theresa Kurz

Betreuer: Prof. Dr. Kristian Fischer, Markus Alterauge, Sascha Lemke


## Problemszenario:
Bei Tim und seinen drei Mitbewohnern fallen oftmals Dinge an, an denen sie alle gemeinsam beteiligt sind, welche für die WG besorgt werden müssen. Hierbei verlieren sie aber oft den Überblick, wer welche Sachen bezahlt hat. Des Weiteren kommt es öfters vor, dass sie noch für jemanden etwas mitbringen sollen, wenn sie gerade in einem Supermarkt sind oder nachfragen wollen, ob jemand etwas braucht. Am Ende des Monats rechnen sie dann ab, wer welche Dinge besorgt hat und noch Geld nachzahlen muss.

## Lösungsansatz:
Tim und seine Mitbewohner können nun alle auf eine Einkaufsliste zugreifen, in der jeder Einträge vornehmen kann. Außerdem können sie angeben, welche Lebensmittel sie noch zu Hause haben und die Anwendung filtert Rezepte, in denen diese Lebensmittel enthalten sind.

## Projektdefinition:
Die Anwendung ermöglicht es WG-Mitgliedern eine gemeinsame Einkaufsliste zu erstellen, auf die jedes Mitglied zugreifen kann. Zudem kann jedes Mitglied weitere Items eintragen und die Liste wird bei allen Mitgliedern aktualisiert. Zudem können die Nutzer Lebensmittel angeben und die Anwendung filtert daraufhin Rezepte, in denen diese Lebensmittel enthalten sind und gibt diese aus.

## Vorgehensweise und Schwierigkeiten:
Im Folgenden soll der Arbeitsprozess im Verlauf des Projektes beschreiben und aufgetretene Schwierigkeiten aufgezeigt werden. Das Vorgehen orientierte sich größtenteils an den Meilensteinen des Workshops. Aufgaben die während der Workshop-Termine nicht erledigt werden konnten, wurden außerhalb der Termine erarbeitet. Innerhalb der Gruppe gab es Schwierigkeiten, da ein Kommilitone entschied aus der Gruppe auszutreten. Hinzu kam der Aspekt, dass dieses Mitglied die Kommunikation verweigerte. So entschieden wir uns, unserer Konzept umzudenken und viele der Aspekte zu ändern, die wir anfänglich für gut befunden hatten. 
Aus diesem Grund haben wir den Code sowie die Projektidee noch einmal überarbeitet. Da unsere anfängliche Idee mit einer Kasse, für uns schwierig umsetzbar war, haben wir uns für eine neue API entschieden. Abgesehen von diesem Punkt war unsere Gruppendynamik sehr gut und wir haben gut zusammen harmoniert.

## Ideenfindung:
Die Idee für die Anwendung entstand sehr schnell, da das Problem viele Studenten beschäftigt. Im Laufe der Projektarbeit wurden jedoch immer wieder Ideen verworfen und neue Ideen eingebracht, da ein paar der anfänglichen Ideen schwierig realisierbar waren.

## Domänenmodell:
Anfangs war das Domänenmodell zu klein gehalten und enthielt nicht alle wichtigen Aspekte der kompletten Domäne. Nach einer Überarbeitung enthält das Domänenmodell alle Aspekte der Domäne, auch wenn nicht alle Aspekte für die Anwendung benötigt werden. So erhält man einen besseren Überblick über die Domäne und es erleichtert die späteren Arbeitsschritte. 

## Rest-Konformität:
Als Orientierung wurden die REST-Prinzipien genutzt, da diese als Vorgabe für die Realisierung galten. 

## Implementierung:
Die Implementierung der Kasse wurde nicht weiter verfolgt, da dies mangels Zeit und zu hoher Komplexität nicht umsetzbar war. Wir entschieden uns für die Implementierung einer anderen API als zuerst geplant.

## Dienstgeber:
Der Dienstgeber stellt im Backend Funktionen bereit, die in der REST Modellierung angesprochen wurden. Er ist zuständig für die Inhalte der Daten und prüft daraufhin auf falsche, abgespeicherte Daten. 

## Dienstnutzer:
Der Dienstnutzer übergibt größtenteils Daten an den Dienstgeber. Hierbei spielen die externe API, sowie die Topic Modellierung eine wichtige Rolle auf das System.
Der Dienstnutzer nutzt den Port 3000 und ist somit unter der URL http://localhost:3000 erreichbar.
## Fazit:
Im Folgenden soll das Projekt kritisch reflektiert werden. Dabei ist zu sagen, dass das Projekt zum derzeitigen Zeitpunkt noch nicht abgeschlossen ist. Es werden nachträglich noch Funktionen implementiert und die Dokumentation weitergeführt, sowie vervollständigt. Wie bereits oben unter dem Unterpunkt Vorgehensweise und Schwierigkeiten erwähnt, hat sich die Implementierung der Kasse und die konkrete Einbindung der API leicht verzögert. Dies war hauptsächlich auf die Unerfahrenheit der Teammitglieder und die Komplexität zurückzuführen.