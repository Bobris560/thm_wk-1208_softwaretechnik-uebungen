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

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 | … |
| technische statt fachlicher Datentypen | 0 | … |
| Erfundenes (Attribute, Klassen, Operationen) | 0 | … |
| fehlende oder abweichende Multiplizitäten | 0 | … |
| Assoziation statt Komposition | 0 | … |
**Was die Regeln behoben haben und was nicht:** Schon das Diagramm ohne Regeln
hatte nach meiner Zählung keine Verstöße, deshalb konnten die Regeln nichts
mehr beheben. Der Agent hatte fachliche Datentypen, keine `id`-Attribute,
Multiplizitäten an beiden Enden und eine Komposition zwischen Sprechstunde und
Zeitfenster. Meine Regeln haben das bestätigt, aber nicht verbessert. Ein
möglicher Grund ist, dass opencode die Datei `AGENTS.md` im Repository
automatisch liest und dort schon ähnliche Regeln stehen könnten. Das habe ich
nicht geprüft. Meine Handzeichnung war dagegen schlechter als beide
Agenten-Versionen, ich hatte technische Typen wie `String` und `Date`.
### Meine Regeln für Datenmodelle

- Verwende als Attribute nur Angaben, die in der Beschreibung genannt werden,
  und erfinde keine zusätzlichen Attribute, Klassen oder Operationen.
- Nimm keine künstlichen Schlüssel wie `id` auf, es sei denn, die Beschreibung
  nennt sie.
- Verwende fachliche Datentypen wie Kennung, Uhrzeit, Datum oder Raum statt
  technischer Typen wie string, int oder date.
- Gib an beiden Enden jeder Assoziation eine Multiplizität an, die dem Text
  entspricht (zum Beispiel 1, 0..1, 0..* oder 1..*).
- Zeichne eine Komposition, wenn die Teile mit dem Ganzen gelöscht werden,
  sonst eine einfache Assoziation.
- Zeichne eine Generalisierung, wenn Klassen gemeinsame Attribute haben.
- Nimm keine Operationen in das Klassendiagramm auf, es ist ein Datenmodell.
## Aufgabe 4 — Zustandsdiagramm


| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| Am Dateiende fehlt die schließende Code-Fence (drei Backticks). | berechtigt | Ohne sie wird der Mermaid-Block nicht als Diagramm gerendert; ich habe sie in `zustand.md` ergänzt. |

## Ein System, vier Sichten



### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| Zeitfenster | nur im Namen des Use-Cases „Zeitfenster buchen“ | Teil von Aktionsnamen („Wählt ein freies Zeitfenster aus“), kein Objektknoten | Klasse „Zeitfenster“ (ohne Attribute) | Gegenstand der Zustände frei, gebucht, gesperrt …, aber im Diagramm nicht benannt |
| Lehrperson | Akteur „Lehrende“ | Aktion „Benachrichtigt die Lehrperson“, keine Bahn | Klasse „Lehrperson“ | – |
| Studierende | Akteur „Studierende“ | Bahn „Studentin“ | Klasse „Studierende“ | – |
| Sprechstunde | im Namen der Use-Cases „Sprechstunde anlegen“ und „absagen“ | Aktion „Wählt eine Sprechstunde aus“ | Klasse „Sprechstunde“ | Ereignis „Sprechstunde absagen“ |
| Buchung | Use-Case „Buchung stornieren“ | Aktion „Trägt die Buchung ein“ | Klasse „Buchung“ | Zustand „gebucht“, Ereignisse buchen und stornieren |
| Sekretariat | Akteur „Sekretariat“ | – | Klasse „Sekretariat“ | – |
| Anmeldung | Use-Case „Anmelden“, Akteur „Anmeldedienst“ | Aktion „Meldet sich mit dem Hochschulkonto an“ | Attribute kennung und name in Person | – |
| Warteliste | Use-Case „Auf Warteliste setzen“ («extend») | Aktionen „Bietet … die Warteliste an“, „Setzt … auf die Warteliste“ | – | – |

### Wo passt es nicht zusammen?

- Warteliste: Sie steht im Use-Case-Diagramm und (nach der Änderung) im Aktivitätsdiagramm, aber im Klassendiagramm gibt es keine Klasse dafür und im Zustandsdiagramm keinen Zustand.
- Zustand „gesperrt“: Das Zustandsdiagramm kennt sperren und freigeben, aber im Use-Case-Diagramm gibt es dafür keinen Use-Case. Im Klassendiagramm fehlt ein Ort für den Zustand, denn „Zeitfenster“ hat keine Attribute.
- „Beginn erreicht“: Das Zustandsdiagramm braucht den Beginn des Zeitfensters (auch für die Frist von zwei Stunden). Die Klasse „Zeitfenster“ hat keinen Beginn, nur „Sprechstunde“.
- iCal: Im Use-Case-Diagramm lädt die Studierende die Datei herunter, im Aktivitätsdiagramm schickt der Terminplaner sie automatisch.
- Benachrichtigen: Das Aktivitätsdiagramm hat die Aktion „Benachrichtigt die Lehrperson“, im Use-Case-Diagramm gibt es dazu keinen Use-Case, obwohl Beschreibung 1 Benachrichtigungen beim Stornieren und Absagen nennt.
- Stornierfrist: Die Frist von zwei Stunden steht nur im Zustandsdiagramm, nicht im Use-Case „Buchung stornieren“.
- Namen: „Lehrende“ und „Lehrperson“ bzw. „Studierende“ und „Studentin“ werden in verschiedenen Diagrammen gemischt.

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** 20 in 4 Dateien (`usecase.puml`, `aktivitaet.puml`, `klassen.md`, `klassen-regeln.md`). Dazu kommen die Fotos meiner Handzeichnungen, die ich neu zeichnen müsste. In `zustand.md` kommt das Wort nicht vor, obwohl das Diagramm inhaltlich betroffen ist (frei, gebucht und gesperrt sind Zustände eines Zeitfensters). Eine Textsuche allein findet also nicht alle Stellen.