# Die Theorie des GegenStandpunkt

Vier Dokumente beschreiben dieselbe Theorie auf verschiedene Weise. Jedes ist für sich lesbar. Wer neu einsteigt, liest die Gesamtdarstellung.

| Dokument | Was darin steht | Wann man es braucht |
|---|---|---|
| [Gesamtdarstellung](GSP-Gesamtdarstellung.md) | die Theorie im Zusammenhang, was von ihr hält, alle Einwände mit Urteil und Begründung, der Vergleich mit anderen Theorien | zum Lesen von vorn bis hinten |
| [Der feste Kern](GSP-Kern.md) | die Aussagen, gegen die kein Einwand übrig ist, mit Quellen, gescheiterten Einwänden und Reichweite; am Ende, was nicht dazugehört | um zu sehen, was hält und warum |
| [Ableitung](GSP-Ableitung.md), achtzehn Kapitel in [ableitung/](ableitung/) | die Argumente Schritt für Schritt: Frage, Voraussetzungen, Schritte, Ergebnis | um einen einzelnen Schluss zu prüfen |
| [Zitatsammlung](GSP-Theorie.md), achtzehn Kapitel in [zitate/](zitate/) | der Wortlaut des GegenStandpunkt, nach denselben Kapiteln geordnet | um eine Stelle im Original zu finden |

Zuletzt sind sie am 25. Dezember 2026 an den Originaltexten geprüft worden; was sich geändert hat und welche Texte dafür gelesen wurden, steht im [Prüfbericht](pruefungen/2026-12-25-gesamtpruefung.md). Was im Dezember neu erschienen ist, steht in der [Auswertung von Heft 4-26 und der Weltlage](../neue-texte/2026-12-23-heft-4-26-und-weltlage.md). Die Einwände sind einzeln unter [Angriffspunkte](../angriffspunkte/README.md) ausgeführt, der Streit mit anderen Positionen und die Antworten darauf unter [Debatten](../debatten/README.md), die Vergleiche mit fremden Texten unter [Extern](../extern/README.md).

## Wie die Dokumente zu lesen sind

- **Titel statt Nummern.** Verweise nennen den Titel des Abschnitts oder Artikels und führen direkt dorthin.
- **Heft 3-17** ist das dritte Heft des Jahres 2017. Der Titel davor führt zum Artikel auf der Seite des Verlags.
- **„…“** ist ein Zitat, das am Volltext geprüft ist. **»…«** ist ein Zitat aus einem fremden Text oder aus einem neuen Onlinetext, dessen Wortlaut hier nicht nachgeprüft werden konnte. **‚…‘** ist ein Titel oder eine eigene Formulierung.
- **Eigene Schlüsse** sind in der Ableitung als solche bezeichnet. Alles andere gibt wieder, was der GegenStandpunkt sagt.

Eine Regel gilt für alle: Was die Gesamtdarstellung über den GegenStandpunkt sagt, muss sich im Kern oder in der Ableitung wiederfinden, und was dort steht, in der Zitatsammlung oder in den [Volltexten](../sources/).

Zitate lassen sich so prüfen:

```sh
node scripts/check-quotes.mjs theorie/*.md theorie/ableitung/*.md theorie/zitate/*.md
```

## Was noch fehlt

- **Die Bücher des Verlags** liegen nicht vor. Deshalb sind Psychologie, die Lage der Frau und die Kritik einzelner Wissenschaften dünn belegt.
- **Einige neue Artikel** sind online noch gesperrt, darunter der über die Dollarschulden aus Heft 4-26 und der Hauptartikel zum Iran-Krieg aus Heft 2-26.
- **Mögliche weitere Themen** stehen in den [Forschungsfeldern](../angriffspunkte/forschungsfelder.md).

## Prüfberichte

Der jüngste ist die [Gesamtprüfung vom 25. Dezember 2026](pruefungen/2026-12-25-gesamtpruefung.md). Der Ordner [pruefungen/](pruefungen/) enthält außerdem die Berichte vom Oktober und November 2026. Sie sind unverändert geblieben, weil sie festhalten, was damals geprüft wurde. Sie benutzen noch die alten Nummern und Abkürzungen. Ihre Ergebnisse sind in die vier Dokumente eingearbeitet; zum Verständnis braucht man sie nicht.

| Bericht | Worum es ging | Was daraus wurde |
|---|---|---|
| [Erste Durchsicht](pruefungen/2026-10-11-review-manuel.md) | die Form der ersten Fassung und falsche Quellenangaben | zweite Fassung der Zitatsammlung |
| [Externe Kritik](pruefungen/2026-10-11-externe-kritik.md) mit [Korrekturliste](pruefungen/2026-10-11-korrekturliste.md) | verschobene und verkürzte Wiedergaben | sieben Fehler bestätigt und berichtigt; in zwei Punkten ging die Kritik zu weit |
| [Dritte Durchsicht](pruefungen/2026-10-12-review-3.md) | zu dichte Formulierungen, Lücken bei Psychologie und Frauenfrage | Text präzisiert, mehrere Angriffspunkte angelegt |
| [Prüfung der ökonomischen Kapitel](pruefungen/2026-10-12-astra-pruefung.md) | Bankgeld, Inflation, Wachstum, Profitrate, Klima, Krise, Wechselkurs | acht Angriffspunkte |
| [Gesamtkritik](pruefungen/2026-10-13-gesamtkritik.md) und ihre [Überprüfung](pruefungen/2026-10-13-gesamtkritik-pruefung.md) | alle achtzehn Kapitel der Ableitung | an rund zwanzig Stellen Einschränkungen wiederhergestellt, die der GegenStandpunkt selbst macht |
| [Vertiefung](pruefungen/2026-10-13-vertiefung.md) und ihre [Überprüfung](pruefungen/2026-10-13-vertiefung-pruefung.md) | die stärksten Einwände | zwei Einwände enger gefasst, weil sie mehr behaupteten, als die Texte hergeben |
| [Schrittprüfung](pruefungen/2026-10-13-schrittpruefung.md) und ihre [Überprüfung](pruefungen/2026-10-13-schrittpruefung-pruefung.md) | jeder der 801 Schritte der Ableitung | neun Abschnitte berichtigt, drei neue offene Fragen |
| [Nachprüfung](pruefungen/2026-10-13-nachpruefung.md) und ihre [Überprüfung](pruefungen/2026-10-13-nachpruefung-pruefung.md) | die überarbeiteten Angriffspunkte | neuer Angriffspunkt zur Wahl |
| [Liste der Schwachstellen](pruefungen/2026-10-13-schwachstellen.md) und ihre [Überprüfung](pruefungen/2026-10-13-schwachstellen-pruefung.md) | sechzehn vermutete Schwächen | sechs trafen unsere Darstellung und sind berichtigt, die Grundsatzeinwände trafen den Text nicht |
| [Kritik des ganzen Bestands](pruefungen/2026-11-10-bestandskritik.md) | alle Dokumente und Urteile | Urteile neu bewertet, sieben neue Angriffspunkte |
