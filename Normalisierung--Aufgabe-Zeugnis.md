Bringe das Zeugnis schrittweise nach 3NF: 


![image](https://github.com/user-attachments/assets/23a04dbc-aa30-4169-ad88-c5e9968bbf65)


Vorgehen: Alle Attribute werden gesammelt: 

### Bringe die Tabelle nach 1NF

```
1NF_Zeugnis(_Nachname_, _Vorname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse,  Fehlstunden,
Unentschuldigt, _Fächer_ , Noten , Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung , Bemerkung , Ausstellungsort, Lernbereich) 

```


### Bringe die Tabelle nach 2NF



```
1NF_Zeugnis(_Nachname_, _Vorname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse,  Fehlstunden,
Unentschuldigt, _Fächer_ , Noten , Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung , Bemerkung , Ausstellungsort, Lernbereich) 

Student (_Nachname_, _Vorname_, Geburtsort, _Geburtsdatum_)


```

