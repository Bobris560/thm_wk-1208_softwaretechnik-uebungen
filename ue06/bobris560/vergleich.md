# Von Hand und mit dem Agenten — Terminplaner für die THM



## Aufgabe 1 — Use-Case-Diagramm



- Erfundenes und Fehlendes: Der Agent hat nichts erfunden, alle Akteure und
  Use-Cases stehen in Beschreibung 1. Es fehlt "Benachrichtigen", das ich als
  eigenen Use-Case gezeichnet habe. Der Agent hat es bewusst weggelassen.
- Use-Case oder Schritt: Die Use-Cases des Agenten sind abgeschlossene
  Ergebnisse (buchen, stornieren, anlegen, absagen). Beim Benachrichtigen sehe
  ich es anders als der Agent: Er hält es für einen internen Schritt. Ich habe
  es als Use-Case gezeichnet, weil es in der Beschreibung zweimal vorkommt und
  bei der Absage nur gilt, wenn ein Zeitfenster gebucht ist.
- «include» und «extend»: Der Agent wählt «include» für Anmelden bei Buchen,
  Stornieren, Anlegen und Absagen, wie ich. "Auf Warteliste setzen" ist bei
  ihm «extend» von "Zeitfenster buchen" mit der Bedingung "Sprechstunde
  ausgebucht", die Pfeile zeigen richtig. Es fehlt der Erweiterungspunkt im
  Use-Case "Zeitfenster buchen". Die «include»-Beschriftungen überlappen sich.
- Anmeldedienst: Er ist wie bei mir ein Akteur außerhalb der Systemgrenze und
  mit "Anmelden" verbunden.

**Meine Korrektur in `usecase.puml`:** …

Meine Korrektur in `usecase.puml`:** Ich habe im Use-Case "Zeitfenster buchen"
den Erweiterungspunkt "Sprechstunde ausgebucht" ergänzt. Ohne ihn ist nicht
erkennbar, an welcher Stelle der Use-Case durch die Warteliste erweitert wird.
## Aufgabe 2 — Aktivitätsdiagramm

<!-- Schritt 4: Was stimmte am Diagramm des Agenten nicht, und was haben
     Sie verbessert? -->

- …

**Die Änderung um die Warteliste:** …

<!-- Schritt 7: Hat der Agent nur ergänzt, was verlangt war? Ist die neue
     Verzweigung richtig eingefügt? -->

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | … | … |
| technische statt fachlicher Datentypen | … | … |
| Erfundenes (Attribute, Klassen, Operationen) | … | … |
| fehlende oder abweichende Multiplizitäten | … | … |
| Assoziation statt Komposition | … | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

<!-- Schritt 5: knapp und eindeutig, als Liste. Der Agent liest diesen
     Abschnitt in Schritt 6. -->

- …

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
