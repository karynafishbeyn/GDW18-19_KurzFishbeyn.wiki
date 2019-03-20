* Derjenige, der die Informationen bereitstellt, wird als Publisher (Veröffentlicher) bezeichnet.
* Der Konsument der Informationen wird als Subskribent bezeichnet. Die Subskription bestimmt, welche Veröffentlichungen weitergeleitet werden. Ein Subskribent kann mehrere Subskriptionen vornehmen und Informationen von verschiedenen Publishern erhalten. 

## Person 
### Publish
`/person/{person_id} ` publiziert alle Angaben einer Person

## Einkaufsliste
* ### Publish
 `/items/{items_id}` publiziert eine neue Liste

 `/items/{item_id}` publiziert wenn ein neues Item hinzugefügt wird

* ### Subscribe
`/items/{item_id}`  abonniert Änderungen der Liste der Items

## Kasse
* ### Publish
`/kasse/{person_id}` publiziert den Zugriff der Personen der Kasse

`/kasse{kasse_id}` publiziert eine Kasse

* ### Subscribe 
`/kasse{kasse_id}` abonniert Änderungen in der Kasse