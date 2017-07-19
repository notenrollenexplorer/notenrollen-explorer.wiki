# Willkommen zum notenrollen-explorer Wiki!

[1. Das Projekt ](#das-projekt)
<br>
[1. Der Projektaufbau ](#der-projektaufbau)
<br>
[1. Die Probleme mit dem Datensatz](#die-probleme-mit-dem-datensatz)
<br>
[1. Die Statistik zum Datensatz](#die-statistik-zum-datensatz)

![](https://user-images.githubusercontent.com/7363404/28379800-4cc392ca-6cb5-11e7-95de-36b294e3cd74.png)

## Das Projekt 

Dieses Projekt ist im Umfang des Moduls „XML - Technologien“ an der Freien Universität im Sommer 2017 entstanden. Die Rohdaten sind eine Datensammlung über Notenrollen vom Deutschen Museum, welche auch für den Coding Da Vinci Kultur Hackatom verwendet wurden.

## Der Projektaufbau

### Die Projektbeschreibung

Der Datensatz des Deutschen Museums  enthält ca. 3200 digitalisierte Daten von Notenrollen für selbstspielende Klaviere im Zeitraum von 1905-1935. Es enthält Daten zum Werk, Künstler, Hersteller und technische Details. Digitalisierte Tonaufnahmen oder eine gesamte Sammlung von komplett eingescannten Notenrollen waren im Datensatz leider nicht enthalten. 

### Das Projektziel

Unsere Idee war es ein online Katalog zum Datensatz zu erstellen. 
Auf dieser Webseite können nun die Einträge mit einer Suchfunktion durchsucht werden. Die dazu passenden Einträge werden anschließend tabellarisch ausgegeben. 
Darüber hinaus werden die Ausgabe durch Bildmaterial ergänzt. Das kann sowohl ein Bild des Komponisten sein oder Bilder der Notenrolle, welche aus der Plattform [digital.deutsches-museum.de](https://digital.deutsches-museum.de) entnommen wurden. 
Will man weitere Informationen zum Komponisten erhalten, klickt man auf seinen Namen und es werden weiter Daten zu ihm aus DBpedia entnommen und auf der Webseite angezeigt.

Genauer gesagt enthält es eine Ausgabe von:
* Name
* Geschlecht 
* Geburtstag
* Geburtsort
* Todestag 
* Sterbeort
* Beschreibung 

Um sich eine Eindruck zu machen, wie die Wiedergabe einer Notenrolle aussehen könnte, haben wir ein beispielhaftes Stück in die Webseite integriert. 

### Die verwendete Technik 
`//Das muss noch ergänzt werden`
* Verwendung einer XML Datenbank und eines XML Query (Datenbank)
* XML Daten von einem SOAP oder Rest Server 
* Daten von einem Linked Data Endjoint (z.b DBpedia)(SPARQL Anfrage an dbpedia für weitere Informationen zum Komponisten)
* Datenkonversion (XSLT)
* XML Schema 

![](https://user-images.githubusercontent.com/7363404/28379806-50012a56-6cb5-11e7-881e-8fafdc264e69.png)

## Die Probleme mit dem Datensatz

Bei der Auseinandersetzung mit den Daten der Notenrollensammlung des Deutschen Museums kamen mehrere Probleme auf. 

### Ungültige URLs
In fast allen Datensätzen waren ungültige URLs hinterlegt, sodass diese uns zu keinen Inhalten führten. 
Das geschah z.B sowohl bei Links zu Cidoc CRM als auch beim Digitalen Deutschem Museum.

### Relative Pfade
Es sind in den Datensätzen nur relative Pfade vorhanden. Das meint, dass der Pfad aus einem Arbeitsverzeichnis beginnt und somit nicht vollständig angezeigt werden muss. Das Problem ist jedoch, dass die Pfade nicht korrekt sind. Somit hatten wir ausschließlich das Rootverzeichnis zur Verfügung, welches uns nur zur Hauptseite des Deutschen Museums führte und uns damit keine konkreten Daten bietet. 
Besser wäre es absolute Pfade zu verwenden, welche unabhängig vom Arbeitsverzeichnis den gesamten Pfad enthält. 

### Keine Bilder 
Es fehlten die Verweise zu den Bildern. Über die Plattform [digital.deutsches-museum.de](https://digital.deutsches-museum.de) sind sie jedoch verfügbar.  

### Keine funktionierenden Wikipedia-Links
Es sind Wikipedia-Links im Datensatz verfügbar, jedoch führen sie zu keine korrekten Webseite oder ihre Links fehlten.

### Nicht identifizierbare Elemente
Verschiedene Elemente im Datensatz sind nicht eindeutig identifizierbar und mussten über Indizes adressiert werden. Es funktionierte nur unter der Voraussetzung, dass die Reihenfolge gleich bleibt.

## Die Statistik zum Datensatz

### Datenbank Eigenschaften
* Größe: 20506 KB
* Nodes: 83119
* Dokumente: 3253
* Binares: 0

### Basic Integrity Checks
* 0 invalid node kinds
* 0 invalid parents reference 
* 0 wrong parent relationsships
* es wurden keine Inkonsistenzen gefunden. 

### Index Informationen 

**Elemente:**
* Structure: Hash
* Distinct entries: 77

|                              |        |         |        |
|------------------------------|:------:| -------:|-------:|
|lido:term                     |53640x  |strings  |leaf    |
|lido:appellationValue         |53640x  |strings  |leaf    |
|lido:actorID                  |14381x	|strings  |leaf    |
|lido:conceptID                |14187x	|5 values |leaf    |
|lido:linkResource             |11721x	|strings  |leaf    |
|lido:resourceRepresentation   |11721x	|strings  |        |	
|lido:event                    |10934x  |strings  |	   | 
|lido:eventSet                 |10934x	|strings  |	   |
|lido:eventType                |10934x	|strings  |        |	
|lido:classification           |9376x	|strings  |	   |
|lido:object                   |9334x	|strings  |	   | 
|lido:relatedWork              |9334x   |strings  |	   |
|lido:relatedWorkSet           |9334x	|strings  | 	   |
|lido:objectNote               |9334x	|strings  |leaf    |
|lido:roleActor                |8654x	|strings  | 	   |
|lido:nameActorSet             |8654x	|strings  |	   |
|lido:eventActor               |8654x	|strings  |	   |
|lido:displayActorInRole       |8654x	|strings  |leaf    |
|lido:actorInRole              |8654x	|strings  | 	   | 
|lido:actor                    |8654x	|strings  |	   |
|lido:legalBodyWeblink         |6506x	|1 value  |leaf    |
|lido:legalBodyName            |6506x	|strings  |	   |
|lido:legalBodyID              |6506x	|1 value  |leaf    |
|lido:termMaterialsTech        |6472x	|strings  | 	   |
|lido:descriptiveNoteValue     |6419x	|strings  |leaf    |
|lido:eventDate                |3367x	|strings  |	   |
|lido:date                     |3367x	|strings  |	   |
|lido:earliestDate             |3367x	|95 values|leaf    |
|lido:latestDate               |3367x	|81 values|leaf    |
|lido:lidoWrap                 |3253x	|strings  |	   |
|lido:lido                     |3253x	|strings  |	   | 
|lido:lidoRecID                |3253x	|strings  |leaf    |
|lido:objectPublishedID        |3253x	|strings  |leaf    |
|lido:category                 |3253x	|strings  | 	   |
|lido:descriptiveMetadata      |3253x	|strings  |	   |
|lido:objectClassificationWrap |3253x   |strings  |	   |
|lido:objectWorkTypeWrap       |3253x	|strings  |	   |
|lido:objectWorkType           |3253x	|strings  |	   |
|lido:classificationWrap       |3253x	|strings  |	   |
|lido:objectIdentificationWrap |3253x	|strings  |	   |
|lido:titleWrap                |3253x	|strings  |	   |
|lido:titleSet                 |3253x	|strings  |	   |
|lido:inscriptionsWrap         |3253x	|strings  |	   |
|lido:inscriptions             |3253x	|strings  |	   |
|lido:repositoryWrap           |3253x	|strings  |	   |
|lido:repositorySet            |3253x	|strings  |	   |
|lido:repositoryName           |3253x	|strings  |	   |
|lido:workID                   |3253x   |strings  |leaf    |
|lido:eventWrap                |3253x	|strings  |	   |
|lido:administrativeMetadata   |3253x	|strings  | 	   |
|lido:recordWrap               |3253x   |strings  |	   | 
|lido:recordID                 |3253x	|strings  |leaf    |
|lido:recordType               |3253x	|strings  | 	   |
|lido:recordSource             |3253x	|strings  |	   |
|lido:eventMaterialsTech       |3236x	|strings  |	   |
|lido:materialsTech            |3236x	|strings  |        |  	
|lido:objectDescriptionSet     |3235x	|strings  |	   |
|lido:objectDescriptionWrap    |3235x   |strings  |        |	
|lido:measurementsSet          |3233x	|strings  |        |	
|lido:objectMeasurements       |3233x	|strings  |        |	
|lido:objectMeasurementsSet   |	3233x	|strings  |          | 
|lido:objectMeasurementsWrap|  	3233x	|strings  |	|
|lido:extentMeasurements   |    3233x	|1 value  |leaf|
|lido:measurementValue  |       3233x	|numeric(256-328)|leaf|
|lido:measurementUnit     |  	3233x	|1 value|	leaf|
|lido:measurementType      |    3233x	|1 value|	leaf|
|lido:objectRelationWrap    |   3198x	|strings|	|
|lido:inscriptionDescription | 	3184x	|strings|	|
|lido:relatedWorksWrap      |  	3091x	|strings|	|
|lido:eventName             |	2486x	|strings|	|
|lido:resourceWrap           |	2374x	|strings|	|
|lido:resourceSet            | 	2374x	|strings|	|
|lido:resourceType           | 	2374x	|strings|	|
|lido:subjectWrap            | 	2166x	|strings|	|
|lido:subjectSet            | 	2166x	|strings|	|
|lido:subject                | 	2166x	|strings|	|
|lido:subjectConcept        | 	2166x	|strings|	|

**Attributes:**

* Structure: Hash
* Distinct entries: 7

|                              |        |         |        |
|------------------------------|:------:| -------:|-------:|
|lido:type          	       |99062x	|16 values|leaf    |
|lido:source         	       |41808x	|13 values|leaf    |
|lido:pref          	       |19963x	|2 values |leaf    | 
|lido:formatResource 	       |11721x	|1 values |leaf    |
|xml:lang            	       |6506x	|1 values |leaf    |
|xsi:schemaLocation	       |3253x	|1 values |leaf    |
|lido:label	               |2856x	|1 values |leaf    |