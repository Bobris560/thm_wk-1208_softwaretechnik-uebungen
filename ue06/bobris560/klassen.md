# Klassendiagramm — Terminplaner

Modelliert nach Beschreibung 3 in `ue06/fall.md`.

```mermaid
classDiagram
    class Person {
        <<abstract>>
    }

    class Hochschulkonto {
        +kennung : Kennung
        +name : Name
    }

    class Lehrperson {
        +titel : Titel
    }

    class Studierende {
        +studiengang : Studiengang
    }

    class Sprechstunde {
        +datum : Datum
        +beginn : Uhrzeit
        +ende : Uhrzeit
        +ort : Ort
    }

    class Zeitfenster

    class Buchung {
        +zeitpunkt : Zeitpunkt
        +anliegen : Anliegen
    }

    class Sekretariat {
        +bezeichnung : Bezeichnung
        +raum : Raum
    }

    Person <|-- Lehrperson
    Person <|-- Studierende

    Person "1" -- "1" Hochschulkonto : hat
    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
```

## Annahmen

- `Lehrperson` steht für die „Lehrenden“ der Beschreibung.
- `Hochschulkonto` ist als eigene Klasse modelliert, weil die Beschreibung es
  ausdrücklich als Bestandteil jeder Person nennt.
- `Zeitfenster` hat keine Attribute, weil Beschreibung 3 keine nennt.
- `Sekretariat` ist als Organisationseinheit modelliert, nicht als Person;
  deshalb hängt es nicht an der Vererbung von `Person`.
- Die Multiplizität `0..*` auf der Seite der Lehrpersonen liest „mehrere“ als
  „beliebig viele“; eine Untergrenze nennt die Beschreibung nicht.
