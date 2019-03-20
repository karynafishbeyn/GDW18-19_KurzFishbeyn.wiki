## Methoden
* **GET**: Abrufen von Informationen (Read) 
* **POST**: Erstellen/Aktualisieren neuen Ressource/Entität (Create) 
* **PUT**: Erzeugen oder Aktualisieren von Informationen zu einer Ressource/Entität (Update) 
* **DELETE**: Entfernen einer Ressource/Entität (Delete) 

## Person

| Verb   |      URI/template      | Use  | Content-Type   |
|----------|:-------------:|------:|------:|
| POST|  /person | Erzeugen einer Person |  json |
| GET |  /person | Abfrage nach Information aller Personen |json |
| GET |    /person/{person_id}   |Abfrage nach Information einer Person |json |
| DELETE |    /person/{person_id}   |Löschen von einer Person |json |


## Einkaufsliste

| Verb   |      URI/template      | Use  |Content-Type  |
|----------|:-------------:|------:|------:|
| POST |  /items | Erzeugen einer neuen Liste | json |
| GET |    /items  |Abfrage nach Informationen der ganzen Liste | json |
| GET |    /items/{items_id}   |Abfrage nach Informationen eines bestimmten Items in der Liste | json |
| PUT |  /items/{item_id} | Aktualisieren der Liste mit neuen Informationen | json |
| DELETE |    /items/{item_id}   |Löschen von Items | json |
| DELETE |  /items/{items_id} | Löschen der Liste | json |


## Kasse

Die Kasse wurde mangels Zeit und wegen zu hoher Komplexität nicht weiter umgesetzt. 

| Verb   |      URI/template      | Use  |Content-Type  |
|----------|:-------------:|------:|------:|
| POST |  /kasse | Erzeugen einer neuen Kasse | json |
| GET |    /kasse/{person_id}   |Abfrage nach Informationen aller Personen, die Zugriff auf Kasse haben | json |
| GET |  /kasse/{kasse_id} | Abfrage nach Informationen der Kasse | json |
| PUT |    /kasse/{kasse_id}   |Aktualisieren der Kasse, Geld hinzufügen | json |





