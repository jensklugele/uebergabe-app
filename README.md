<div align="center">

<img src="bilder/uebergabekontor.png" alt="Übergaben einfach gemacht: Tablet mit Abnahmeprotokoll, erkannter Anschrift, Raumzustand und zwei Unterschriften" width="100%">

# Übergabekontor

**Übergaben einfach gemacht.**

<sub>Alle Bilder sind Schaubilder oder Ansichten mit erfundenen Daten. Früherer Name: Übergabe-App.</sub>

</div>

---

Jede Wohnungsübergabe kennt diesen Moment: Das Klemmbrett liegt auf der Fensterbank, der Kuli streikt, jemand sucht die Zählernummer, und abends tippt einer alles noch einmal ab.

Mit dem Übergabekontor entsteht das Protokoll, während die Übergabe läuft. Du betrittst die Wohnung, die App schlägt anhand des Standorts die Anschrift vor. Du gehst durch die Räume und sagst, was du siehst. Die App schreibt mit. Am Ende unterschreiben alle auf dem Display, und das Protokoll ist fertig.

<img src="bilder/ablauf.png" alt="Ablauf in fünf Schritten: Ankommen, Aufsprechen, Fotografieren, Unterschreiben, Fertig" width="100%">

## So sieht es aus

| Startseite | Vorschau vor dem Festschreiben |
|---|---|
| <img src="bilder/app-start.png" alt="Startseite mit Wohnungsübergabe, Wohnungsabnahme und Zimmerübergaben"> | <img src="bilder/app-vorschau.png" alt="Vorschau eines Abnahmeprotokolls mit erfundenen Daten und dem Knopf Unveränderlich festschreiben"> |

## Von der Steckdose bis zur Abzugshaube

Das Protokoll führt Raum für Raum durch die Wohnung. Jeder Punkt lässt sich als in Ordnung, mangelhaft, fehlend oder nicht vorhanden festhalten, mit Fotos und mit Text. Den Text kannst du tippen oder sprechen.

| | |
|---|---|
| **Räume** | Wände, Decken, Fußböden und Parkett, Fenster, Türen, Balkon |
| **Technik** | Steckdosen, Leuchten, Heizkörper, Herd, Dunstabzug, Rauchwarnmelder |
| **Zähler** | Strom, Gas, Wasser und Heizung mit Nummer, Stand und Foto |
| **Schlüssel** | Haustür, Wohnung, Zimmer, Briefkasten und Keller mit Anzahl |
| **Zustand** | Malerzustand, Sauberkeit, zum Beispiel besenrein, und offene Vereinbarungen |

## Fotos, die für sich sprechen

Fotografiert wird mitten in der Übergabe, genau dort, wo etwas auffällt. Du stehst vor dem Kratzer im Parkett, tippst auf den Punkt und machst das Bild. Es gehört damit sofort zum richtigen Raum und zur richtigen Stelle, und niemand muss abends überlegen, welches Foto zu welcher Wohnung gehört.

Im fertigen Protokoll steht bei jedem Punkt, welche Fotos dazugehören. Am Ende folgt die Fotodokumentation: alle Bilder der Reihe nach, durchnummeriert und mit Raum und Gegenstand beschriftet, vom Fußboden im Flur bis zum Zählerstand. Beim Aufnehmen bekommt jedes Foto einen Stempel mit Datum, Uhrzeit, Anschrift und Protokollnummer, dazu die Koordinaten, wenn der Standort erfasst ist.

So können Eigentümer und Hausverwaltung auch Monate später nachvollziehen, in welchem Zustand die Wohnung am Tag der Übergabe oder Abnahme war, ohne selbst dabei gewesen zu sein.

## Ein Protokoll für beide Seiten

Mieter und Verwaltung bekommen dasselbe Dokument. Es hält fest, was beide gesehen und unterschrieben haben. Nach dem Abschluss wird es festgeschrieben und lässt sich nicht mehr still und leise ändern.

Will jemand nicht unterschreiben oder ist nicht da, bleibt die Übergabe trotzdem nicht hängen. Die App hält den Grund fest, und das Protokoll lässt sich abschließen.

Datenschutz gehört zum Ablauf: Die Hinweise nach DSGVO werden vor der Unterschrift gezeigt und bestätigt. Die Protokolle liegen in einer Datenbank in Frankfurt.

## Übergabe fertig, Rechnungsentwurf auch

Der Schlüssel ist übergeben, und die Rechnung ist schon vorbereitet. Wer mit [Kontor](https://github.com/jensklugele/kontor-frei) arbeitet, findet dort jede abgeschlossene Übergabe mit Datum, Objekt und Protokollnummer. Ein Haken genügt, und daraus wird ein Rechnungsentwurf an den Eigentümer oder die Hausverwaltung. Auch mehrere Übergaben passen auf eine Rechnung.

Du prüfst den Entwurf und schreibst ihn fest. Erst dann vergibt Kontor die Rechnungsnummer. Danach ist die Rechnung gegen Änderungen gesperrt, jeder Schritt steht im Protokoll, und eine Korrektur geht nur über ein Storno. Die Protokollnummer steht in der Rechnung, so sieht der Auftraggeber sofort, wofür er bezahlt. Die Übergabe ist als berechnet vermerkt, damit nichts doppelt in Rechnung geht.

<img src="bilder/kontor-rechnung.png" alt="Bereich Übergabekontor im Rechnungsprogramm Kontor mit offenen und abgerechneten Übergaben" width="100%">

## Stand

```
C:\UEBERGABE> STATUS.EXE

  Klemmbrett ............... nicht gefunden
  Kugelschreiber ........... wird nicht mehr benoetigt
  Protokoll auf dem Tablet . im taeglichen Einsatz
  Neue Fassung 2.1 ......... online, Server in Berlin
  Kein Netz im Keller ...... kein Problem
  Rechnungsentwurf Kontor .. Testversion
  Programm Mac / Windows ... Testversion

  Bereit._
```

## Auch ohne Netz

Im Keller, im Neubau oder hinter dicken Wänden gibt es oft keinen Empfang. Die Fassung 2.1 läuft deshalb komplett auf dem Gerät: Protokoll anlegen, Fotos, Unterschriften, Festschreiben und PDF gehen ohne Internet. Steht das Tablet an einem bekannten Haus, erkennt es die Anschrift am Standort. Bei fremden Häusern merkt es sich den Standort und trägt die Anschrift später nach. Sobald wieder Verbindung da ist, wird alles übertragen.

Das Adressbuch kommt aus Kontor. Gehört das Haus eindeutig zu einem Kunden, stehen Name und Mailadresse gleich mit im Protokoll.

**Gut zu wissen:** Die Anschriften zum Standort kommen von OpenStreetMap. Das Mitschreiben nutzt die Spracherkennung des Browsers. Je nach Gerät braucht sie Internet und läuft über den Anbieter des Browsers. Die App ersetzt keine Rechtsberatung. Wer sie im eigenen Betrieb einsetzt, sollte Vertragstexte und Datenschutzhinweise prüfen lassen.

## Woher das kommt

Das Übergabekontor kommt aus einem Leipziger Hausmeisterbetrieb und wird dort im Alltag benutzt. Die Ideen stammen von der Baustelle, aus dem Treppenhaus und aus leeren Wohnungen. Entwickelt wird es im Gespräch mit Claude. Dazu kommen Supabase für die Datenbank, IONOS für den Mailversand und OpenStreetMap für die Anschriften.

Der Programmcode wird hier schrittweise veröffentlicht. Ideen und Erfahrungen aus der Praxis sind willkommen, am einfachsten als **Issue**.

Verwandte Projekte: [Kontor](https://github.com/jensklugele/kontor-frei) (Rechnungen) · [Postkontor](https://github.com/jensklugele/postkontor) (E-Mail) · [Hausmeister Hero](https://github.com/jensklugele/hausmeister-hero) (Spiel)

## Lizenz

Apache-2.0, siehe [LICENSE](LICENSE).

<p align="center"><sub>JK Soft · Jens Kutzscher · Leipzig</sub></p>
