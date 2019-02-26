# Was ist Open Food Repo (API)?
Open Food Repo API ist eine freie Datenbank für Lebensmittel. Sie besteht aus einer
Community die diese warten und vervollständigen. 
Die hauptsächliche Funktion der API ist die Sammlung und Bereitstellung der wichtigsten
Daten der Lebensmittel, wie z.B die Nährwerte und das Gewicht. Zu den Lebensmitteln werden die Bilder als Nachweis dokumentiert.

# Wie wird die API verwendet?
Zur Implementierung und Verwendung der API muss man sich auf der Website registrieren,
um ein API Key zu generieren, mithilfe dessen man auf die Datenbank zugreifen kann.
Die Daten werden im JSON Format gespeichert und ausgegeben.

# Wie sieht die Anwendung aus?
Wesentliche Anwendung bestünde darin, dass der Nutzer eine Einkaufsliste erstellen kann und diese mit Artikeln befüllen kann. Die Artikel können gesucht werden und dann der Einkaufsliste hinzugefügt werden. Mehrere Benutzer können auf die Einkaufsliste zugreifen und Elemente hinzufügen oder wieder entfernen. Die API soll dabei helfen gewisse Artikel zu suchen und der Liste hinzuzufügen um allen Nutzern der Einkaufsliste den Einkauf im späteren Verlauf zu erleichtern, und um die Kommunikation um gewisse Artikel zu erleichtern. 

## Wesentliche Funktionen
Mit GET /products/{id} kriegt man die Informationen für ein Produkt aus der Datenbank.

Mit GET /products kriegt man alle Produkte aus der Datenbank.

Mit POST /products/_search kann nach einem bestimmten Produkt gesucht werden.

## Wichtige Links
[Website](https://www.foodrepo.org/)

[API Documentation](https://www.foodrepo.org/api-docs/swaggers/v3)

[GitHub](https://github.com/salathegroup/foodrepo_api)

[Creative Common Lizenz](https://creativecommons.org/licenses/by/4.0/)
