# Willkommen im notenrollen-explorer Wiki!

[  1. Das Projekt ](#das-projekt) 
<br>

[  2. Der Projektaufbau ](#der-projektaufbau)
<br>
    - [2.1 Projektbeschreibung](#projektbeschreibung)
<br>
    - [2.2 Projektziel](#projektziel)
<br>
    - [2.3 Implementierung](#implementierung)
<br>
    - [2.4 Ansichten der fertigen Applikation](#ansichten-der-fertigen-applikation)
<br>

[  3. Die Daten](#die-daten)
<br>
    - [3.1 Allgemeine Auswertung](#allgemeine_auswertung)
<br>
    - [3.2 Probleme](#probleme)
<br>
![](https://user-images.githubusercontent.com/7363404/28379800-4cc392ca-6cb5-11e7-95de-36b294e3cd74.png)

## Das Projekt 

### Projektbeschreibung  

Dieses Projekt ist im Rahmen des Moduls „XML - Technologien“ an der Freien Universität Berlin im Sommer 2017 entstanden. Aufgabe war es, XML-Rohdaten zur Beschreibung kultureller Objekte einer nutzbaren Anwendung zuzuführen. Die Rohdaten sind eine Datensammlung über Notenrollen vom Deutschen Museum, welche auch für den Coding Da Vinci Kultur Hackaton verwendet wurden.
Der Datensatz des Deutschen Museums  enthält ca. 3.200 digitalisierte Daten von Notenrollen für selbstspielende Klaviere und ähnliche Instrumente im Zeitraum von 1905-1935. Er umfasst Daten zum Werk, Künstler, Hersteller und technische Details. Digitalisierte Tonaufnahmen oder eine gesamte Sammlung von komplett eingescannten Notenrollen waren im Datensatz leider nicht enthalten. 

### Projektziel

Unsere Idee war es, einen Online-Katalog zu den Daten zu erstellen. 
Auf dieser Webseite können nun die Einträge mit einer Suchfunktion durchsucht werden. Die dazu passenden Einträge werden anschließend tabellarisch ausgegeben. 
Darüber hinaus wird die Ausgabe durch Bildmaterial ergänzt. Das kann sowohl ein Bild des Komponisten sein oder Bilder der Notenrolle, welche aus der Plattform [digital.deutsches-museum.de](https://digital.deutsches-museum.de) entnommen wurden. 
Will man weitere Informationen zum Komponisten erhalten, klickt man auf seinen Namen und es werden weitere Daten zu ihm aus DBpedia entnommen und auf der Webseite angezeigt.

Um sich einen Eindruck zu machen, wie die Wiedergabe einer Notenrolle aussehen könnte, haben wir beispielhaft ein  Stück in die Webseite integriert. 

### Implementierung    

![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/architecture_notenrollenexlorer.jpg)

**Datenbeschaffung**  
Die Daten können kosten- und lizenzfrei [hier](http://136.243.4.67/index.php/s/9jj8t9uZiPqjXzd) im LIDO-Format heruntergeladen werden. 
Zusätzlich wurden gültige Links zu Bildern konstruiert und die Bilder separat, mit Hilfe eines Python Crawlers heruntergeladen.¹  Insgesamt wurden dadurch 12.760 Bilder (2-4 pro Datensatz) verfügbar. 

**Die Entwicklungsumgebung**    
Um eine einheitliche Arbeitsumgebung für die Projektbeteiligten zu gewährleisten, werden Docker Container - jeweils als Web- und Datenbankserver - verwendet.  

**Transformation und Laden der Daten**    
Nach Sichtung wurden die lido-Rohdaten mittels XSLT-Prozessor der Python lxml-Library
zu einer einzigen Datei verdichtet², diese enthält die für die Darstellung im Produkt erforderlichen Daten in deutlich vereinfachter Struktur. Das Ergebnis der Transformation wurde nach Validierung³ in die BaseX Datenbank geladen. 

**Von der Datenbank in die Website**    
Die Daten werden per XQuery-Abfragen als HTTP Request über eine REST-Schnittstelle vom Webserver aus der Datenbank geholt, erneut strukturiert (Python dictionary) und an die Website übergeben.⁴ ⁵ 
Die Darstellung wird durch übliche Technolgien, also HTML-Templates, JavaScript und CSS realisiert, sodass das Ergebnis anschaulich in gängigen Webbrowsern betrachtet werden kann. 
Zur Steuerung der Datenbankinteraktionen⁵, Verarbeitung der Daten und zum Erzeugen von Verweisen⁶ sowie Webinhalten aus den Templates⁴ wird Python bzw. dessen Webframework Django verwendet. 

**Anreicherung von Personendaten**    
Um die Informationen im Notenrollen-Explorer um sinnvolle Daten zu ergänzen, werden zum Komponisten des jeweiligen Objekts automatisiert Daten des linked data Projekts Dbpedia bezogen. 
Dies schließt Name,  Geschlecht, Geburts- und Sterbeort, Geburts- und Sterbedatum,  eine Kurzbeschreibung sowie ein Bild des Komponisten ein. 
Beim Klick auf den entsprechenden Link wird  über einen Python Wrapper⁷ die passende SPARQL-Abfrage⁸ ausgelöst und das Ergebnis nach Erhalt in der Website dargestellt. 

Source code:  
¹https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/scripts/getpics.py  
²https://github.com/notenrollenexplorer/notenrollenexplorer/blob/master/scripts/gen_production_data.xslt  
³https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/res/Schema.xsd  
⁴https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/src/notenrollen/views.py  
⁵https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/src/notenrollen/utils/database.py  
⁶https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/src/notenrollen/urls.py  
⁷https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/src/notenrollen/utils/dbpedia_request.py  
⁸https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/src/notenrollen/utils/composer_request.sparql  

### Ansichten der fertigen Applikation

**Home**  
![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/home.jpg)

**Suchansicht**  
![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/explore.jpg)

**Objektdetails**  
![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/details.jpg)

**Details zum Komponisten**  
![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/composer.jpg)

**Notenrollen-Player**  
![](https://raw.githubusercontent.com/wiki/notenrollenexplorer/notenrollen-explorer/images/player.jpg)

## Die Daten

### Allgemeine Auswertung
Das Datenformat der Rohdaten entspricht der [LIDO-Spezifikation](http://www.lido-schema.org/schema/v1.0/lido-v1.0-specification.pdf), einem XML-Schema zur umfassenden Beschreibung von Objekten.  
Der allgemeine Zweck des LIDO-Formats hat die Arbeit anfänglich durch   
- eine komplexe Struktur,  
- nicht-selbsprechende Tags und  
- wenig aussagekräftige Attribute   

etwas erschwert.

Der Datenbestand setzt sich aus 3.253 Dateien mit je einem Objekt zusammen. 77 mögliche Elemente können neben Metadaten Informationen über Name, Hersteller, technische Details, beteiligte Personen und weitere enthalten. 
Mehr Details [hier](https://github.com/notenrollenexplorer/notenrollen-explorer/blob/master/doc/notenrollen_dataset_statistics.xlsx).

Im Allgemeinen hätten wir uns sehr gewünscht, dass der Datenbestand digitalisierte Tonaufnahmen oder eine gesamte Sammlung von komplett eingescannten Notenrollen enthalten würde.

### Probleme
Bei der Auseinandersetzung mit den Daten der Notenrollensammlung des Deutschen Museums fielen einige Probleme bzw. Inkonsistenzen auf. 

**Ungültige URLs**  
In allen überprüften Datensätzen waren ungültige URLs hinterlegt, sodass diese uns zu keinen Inhalten führten. 
Das geschah z.B sowohl bei Links zu Cidoc CRM als auch beim Digitalen Deutschen Museum.

**Relative Pfade**  
Es sind in den Datensätzen nur relative Pfade vorhanden. Das bedeutet, dass der Pfad aus einem Arbeitsverzeichnis beginnt und somit nicht vollständig angezeigt werden muss. Das Problem ist jedoch, dass die Pfade nicht korrekt sind.
Besser wäre es absolute Pfade zu verwenden, welche unabhängig vom Arbeitsverzeichnis den gesamten Pfad enthalten. 

**Keine Bilder**   
Es fehlten die Verweise zu den Bildern. Über die Plattform [digital.deutsches-museum.de](https://digital.deutsches-museum.de) sind sie jedoch verfügbar.  

**Fehlende Wikipedia-Links**  
Es sind Wikipedia-Links im Datensatz verfügbar, jedoch führen sie zu keiner korrekten Webseite oder ihre Links fehlen.

**Nicht eindeutig identifizierbare Elemente**  
Verschiedene Elemente im Datensatz sind nicht eindeutig identifizierbar (z.B. mehrere \<term\> mit unterschiedlichem abgrenzbaren Inhalt) und mussten über Indizes adressiert werden. Es funktioniert nur unter der Voraussetzung, dass die Reihenfolge der Inhalte gleich bleibt.