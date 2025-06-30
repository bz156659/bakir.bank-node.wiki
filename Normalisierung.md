# Normalisierung 

**These:** 20% der Daten in Unternehmen werden in Exel verwaltet 

## Was ist der Vorteil einer relationalen Datenbank gegenüber Exel? 
* Mit Lese - und schreibbrechten kann der Zugriff in Datenbanken gesteuert werden.
* Datenbanken können viel größere Datenmenge effizienter verwalten. Exel ist begrenzt und wird ggfs.langsamer 
* Bei gleichzeitiger Bearbeitung sind in Exel ggf. Sperrungen der Datei möglich. 
* In Exel sind die Daten u.U redundant. Datenbank vermeiden Redundanz. Redundanz bedeutet , dass Daten mehrfach gespeichert werden und sich dadurch evt. widersprechen. 


Beispiel zur Redundanz in Exel: 


| Vorname | Nachname |   PLZ    |   Ort    | 
| Pit     | Kiff     |  46325   |  Borken  | 
| Till    | Muster   |  46325   | Borken   | 


In der Beispieltabelle widersprechen sich die Postleitzahlen. Es ist unklar , welche PLZ richtig ist. In Datenbanken werden Daten widerspruchsfrei
gespeichert. 

## Wie speichern wir Daten in einer Datenbank so ab, dass die Fehler oben vermieden werden? 

### Beispiel: CD- Sammlung 

![image](https://github.com/user-attachments/assets/170f7352-e7ed-4d38-8f72-a1ad2215d9b9)


## Die Daten werden nun schrittweise für die Datenbank aufbereitet.

1. Die Daten werden in die erste Normalform (1NF) gebracht 
2. Die Daten werden in die zweite Normalform (2NF) gebracht 
3. Die Daten werden in die dritte Normalform (3NF) gebracht. 

Es gilt: 
Eine Tabelle ist in 3NF , wenn Sie die Forderungen der 3NF erfüllt und bereits in 2NF ist. 
Eine Tabelle ist in 2NF , wenn Sie die Forderungen der 2NF erfüllt und bereits in 1NF ist. 

## Forderungen der 1NF nach Codd

*  Jede Spalte muss einen eindeutigen Namen tragen Das geschieht durch einen Primärschlüssel ( primary key; PK ) 
*  Werte in Zellen müssen atomar sein. D.h nicht weiter teilbar.
*  Keine Listen oder Tabellen oder Aufzählungen in einer Zeile. Keine mehrfach vorkommenden Spalten. 


### Wir bringen die CD-Sammlung in Schritt 1 nach 1NF 

Problem #1 :  Die Liednamen werden hier aufgezählt 
Problem #2 :  Zeilen müssen eindeutig identifizierbar sein


Lösung : Die Aufzählung wird aufgelöst , indem für jedes Lied eine weitere Zeile hinzugefügt wird. 
Lösung : Künstlername + Liedname + CDTitel werden zum zusammengesetzten PK. 

```
| **Künstlernamen** | Geburtsdatum | **CDTitel** | Label |Landkürzel |   Land    | **Liedname**       | Spieldauer | 
| Santana           | 20.07.47     | Best of     | TCM   | Bra       | Brasilien |  Black Magic Women |  56:32     |
| Santana           | 20.07.47     | Best of     | TCM   | Bra       | Brasilien |  Europa            |  56:32     |
| Santana           | 20.07.47     | Best of     | TCM   | Bra       | Brasilien |  Aqua Marine       |  56:32     |
usw. 
```

```
CD-Sammlung  ( Künstlername , Geburtsdatum , CDTitel, Label, Landküzel, Land , Liedname, Spieldauer) 
```

## Forderungen der 2NF nach Codd

* Tabelle muss bereits in 1NF sein
* alle Nichtschlüssel - Atribute müssen vollständig 

```
### Wir bringen die CD-Sammlung in Schritt 2 nach 2NF 
```

## Forderungen der 3NF nach Codd

* Tabelle muss bereits in 2NF sein.
* Es darf keine Abhängigkeiten zwischen Nichtschlüsselattributen geben.


Für jedes Nichtschlüsselattribut ist die Frage zu stellen: " Können Sie mit den Wert nennen, wenn ich den Wert 
eines anderen Nichtschlüsselattributs gebe?" 

Konkret : " Können Sie mir das Land nennen, wenn ich Ihnen "DE" gebe?" 

```
3NF_CD-Sammlung ( Künstlername_, CD-Titel_ _Liedname_)

3NF_Künstler ( _Künstlername_, Geburtsdatum) 

3NF_KünstlerCD (_Künstler_, CDTitel_, Label, Landkürzel,  Spieldauer ) 

3NF_Land (_Landkürzel_, Land) 


3NF_Label (_Label_, Landkürzel) 

```

Die Tabelle CD-Sammlung hat keine NS-Attribute . Also ist die Tabelle automatisch in 3NF , sobald sie in 2NF ist. 
Die Tabelle Künstler hat nur ein NS-Attribut . Also ist die Tabelle automatisch in 3NF , sobald sie in 2NF ist. 
Das Land ist Abhängig vom Landkürzel.

Konkret: " Wenn ich "DE" gebe , dann ist die Antwort eindeutig "Deutschland" 

Das abhängige Attribut wird nun ausgeschnitten und in eine neue Tabelle eingefügt. 
Das jenige Attribut, von dem das abhängige abhängt , wird zum Schlüssel in der neuen Tabelle. 