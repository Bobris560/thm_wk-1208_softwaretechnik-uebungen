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

 `usecase.puml`:** …

Meine Korrektur in `usecase.puml`:** Ich habe im Use-Case "Zeitfenster buchen"
den Erweiterungspunkt "Sprechstunde ausgebucht" ergänzt. Ohne ihn ist nicht
erkennbar, an welcher Stelle der Use-Case durch die Warteliste erweitert wird.
## Aufgabe 2 — Aktivitätsdiagramm

- Verzweigungen: Jede Verzweigung wird wieder zusammengeführt. Die Anmeldung
  ("Noch nicht angemeldet?") läuft in einer Raute zusammen. Bei "Zeitfenster
  inzwischen vergeben?" ist es eine Schleife, der andere Zweig geht weiter.
- Rückweg: Bei "inzwischen vergeben" führt der Pfeil zurück zu einer Raute vor
  "Zeigt die freien Zeitfenster der Sprechstunde". Das ist die richtige Stelle,
  denn die Beschreibung sagt, dass der Terminplaner die freien Zeitfenster
  erneut zeigt.
- "Zugleich": Die drei Aktionen nach der Buchung (Bestätigung mit iCal,
  Lehrperson benachrichtigen, Zeitfenster vermerken) sind mit einer Gabelung
  und einer Vereinigung gezeichnet. Danach folgt der Endknoten.
- Unterschiede zu meiner Zeichnung: Ich hatte keine Bahnen "Studentin" und
  "Terminplaner". Bei der Anmeldung hatte ich keine Verzweigung, sondern bin
  immer durch "Hochschulkonto anmelden" gegangen, und zwar vor der Auswahl der
  Sprechstunde. Die Beschreibung sagt aber, dass die Anmeldung nur nötig ist,
  wenn die Studentin noch nicht angemeldet ist, und erst nach der Auswahl
  kommt. Außerdem hatte ich eine zusätzliche Aktion "Buchung abschließen", die
  in der Beschreibung nicht vorkommt. Vor "Zeitfenster anzeigen" fehlte mir die
  Zusammenführung für den Rückweg.
- Was am Diagramm des Agenten nicht stimmte: Fachlich habe ich nichts
  Falsches gefunden. Die Verzweigung "inzwischen vergeben?" hat nur "ja" und
  "nein" statt Wächtern wie [vergeben] und [frei]. Das ist weniger
  aussagekräftig.


**Die Änderung um die Warteliste:** Der Agent hat nur ergänzt, was verlangt
war: `git diff` zeigt 9 neue Zeilen und keine entfernten. Die neue Verzweigung
"Ist ein freies Zeitfenster vorhanden?" steht in der Schleife direkt nach
"Zeigt die freien Zeitfenster", das ist die richtige Stelle. Bei "nein" bietet
der Terminplaner die Warteliste an, die Studentin entscheidet, und bei Annahme
trägt der Terminplaner sie ein. Der Zweig endet in einem Endknoten (`stop`).
Auffällig: Das `stop` steht hinter dem inneren `endif`, der Ablauf endet also
auch, wenn die Studentin die Warteliste ablehnt. Das hat der Agent von sich aus
so entschieden, der Auftrag nannte nur den Fall der Annahme. Ich halte es für
vertretbar, es ist aber eine Annahme, die man mit dem Auftraggeber klären
müsste.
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
