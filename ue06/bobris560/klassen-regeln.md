# Klassendiagramm — Terminplaner (mit Regeln)

Modelliert nach Beschreibung 3 in `ue06/fall.md` und den Regeln aus
`ue06/bobris560/vergleich.md`.

```mermaid
classDiagram
    class Person {
        <<abstract>>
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

    Lehrperson "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
    Sekretariat "0..1" -- "0..*" Lehrperson : betreut
```

## Umsetzung der Regeln

- `kennung` und `name` stehen direkt an `Person`, weil das Hochschulkonto
  laut Beschreibung nur diese beiden Angaben hat. Dadurch haben `Lehrperson`
  und `Studierende` gemeinsame Attribute, und die Generalisierung ist
  begründet.
- Es gibt keine künstlichen Schlüssel und keine Operationen.
- Alle Attribute haben fachliche Datentypen; zusätzliche Attribute oder
  Klassen sind nicht enthalten.
- Jede Assoziation hat an beiden Enden eine Multiplizität.
- Nur `Sprechstunde`–`Zeitfenster` ist eine Komposition, weil die
  Zeitfenster laut Beschreibung mit der Sprechstunde gelöscht werden.
- `Zeitfenster` bleibt ohne Attribute, weil Beschreibung 3 keine nennt.
