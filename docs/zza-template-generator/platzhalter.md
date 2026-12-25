---
title: Platzhalter und Textumformungen
layout: anleitung
parent: ZZA Template Generator
nav_order: 5
---

# Platzhalter und Textumformungen

Ein Template zeigt keine festen Züge, sondern das, was dein Anzeiger gerade schickt. Dafür setzt du **Platzhalter** in deine Texte, zum Beispiel für das Ziel oder die Abfahrtszeit. Mit **Filtern** formst du die Angaben um: in Großbuchstaben, ohne ein Sternchen am Anfang oder mit einem Pluszeichen vor der Verspätung.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Welche Angaben es gibt

Der Anzeiger schickt dem Template für jedes Gleis die Angaben von bis zu drei Zügen: dem nächsten Zug (Zug 1) und zwei Folgezügen (Zug 2 und Zug 3). Das sind genau die Angaben, die du in der Weboberfläche des Anzeigers bei einem Zug einträgst, siehe [Züge anlegen und anzeigen](../zugzielanzeiger/zuege-verwalten.md).

| Platzhalter | Bedeutung | Beispiel |
|---|---|---|
| **Zeit** | Abfahrtszeit | `10:46` |
| **Ziel** | Ziel oder Herkunft | `München Hbf` |
| **Nummer** | Zugnummer oder Linie | `ICE 583` |
| **Via** | Unterwegshalte | `Würzburg Hbf - Nürnberg Hbf` |
| **Verspätung** | Verspätung in Minuten | `5` |
| **Hinweis** | Hinweistext | `Ohne Bordrestaurant` |
| **Reihung** | Wagenreihung, meist leer, siehe [Wiederholung](wiederholung.md#zeichenweise-jedes-zeichen-einzeln) | |
| **Gleis** | Gleisnummer, einmal je Gleis | `6` |

Dazu kommen die Gruppen **Uhr/Datum** (siehe [Uhrzeit und Datum](uhrzeit-und-datum.md)) und **Animation** (siehe [Animation](animation.md)).

Ist eine Angabe leer, zum Beispiel weil der Zug keinen Hinweis hat, bleibt der Platzhalter einfach leer. Es gibt keine Fehlermeldung. Soll dann etwas anderes erscheinen, nimm eine [Bedingung](bedingungen.md).

---

## Einen Platzhalter einsetzen

1. Wähle die Text-Ebene aus
2. Klicke rechts im Feld **Inhalt** an die Stelle, an die der Platzhalter soll
3. Klicke auf **+ Platzhalter**
4. Wähle oben den Zug (**Zug 1**, **Zug 2** oder **Zug 3**) und dann die Angabe. Rechts neben jedem Eintrag steht, was er mit den Testdaten gerade enthält

![Die geöffnete Liste der Platzhalter: oben die Reiter Zug 1, Zug 2 und Zug 3 mit Zeit, Ziel, Nummer, Via, Verspätung, Hinweis und Reihung, darunter die Gruppen Gleis, Uhr/Datum und Animation, jeweils mit dem aktuellen Wert](platzhalter-menue.png){: style="max-width: 50%;" }

Der Platzhalter erscheint im Feld als farbiges Kästchen, zum Beispiel **Zug 1 › Ziel**. Unter dem Feld steht neben **ergibt**, was mit den Testdaten herauskommt.

Du kannst Platzhalter und festen Text mischen. Tippe zum Beispiel `Gleis ` und setze dahinter den Platzhalter **Gleis**. Auf dem Anzeiger steht dann „Gleis 6“.

Ganz unten in der Liste stehen:

- **Aus den Testdaten**: weitere Angaben, die in den [Testdaten](editor.md#testdaten) vorkommen, zum Beispiel `abschnitt`
- **Anderes Feld**: hier tippst du den Namen einer Angabe selbst ein

> **Tipp:** Über **Rohtext** rechts über dem Feld siehst du den Inhalt so, wie er im Bauplan des Templates steht, zum Beispiel <code>&#123;&#123;zug1.vonnach&#125;&#125;</code>. Die doppelten geschweiften Klammern markieren einen Platzhalter. Ein zweiter Klick schaltet zurück.

---

## Filter: Angaben umformen

Ein **Filter** verändert den Wert eines Platzhalters, bevor er angezeigt wird. So fügst du einen hinzu:

1. Klicke im Feld **Inhalt** auf das Kästchen des Platzhalters. Es öffnet sich ein kleines Fenster
2. Klicke auf **+ Filter** und wähle einen Filter aus der Liste
3. Braucht der Filter eine Angabe, zum Beispiel welches Zeichen er entfernen soll, trägst du sie im Fenster ein

![Das Fenster eines Platzhalters: oben Zug 1 › Ziel mit dem Link Feld ändern, darunter Wert München Hbf, der Filter 1 Großbuchstaben und ergibt MÜNCHEN HBF, unten der Link + Filter](platzhalter-filter.png){: style="max-width: 50%;" }

Das Fenster zeigt jeden Schritt: oben den **Wert**, wie er vom Anzeiger kommt, darunter die Filter mit einer Nummer und ganz unten bei **ergibt** das Ergebnis. Im Kästchen des Platzhalters steht danach ein Kurzwort des Filters, zum Beispiel **groß**.

- Mehrere Filter arbeiten der Reihe nach, von oben nach unten
- Das **×** hinter einem Filter entfernt ihn wieder
- **Feld ändern** tauscht die Angabe aus, die Filter bleiben

### Die Filter im Überblick

Die Liste der Filter ist in vier Gruppen geteilt.

**Text**

| Filter | Wirkung | Beispiel |
|---|---|---|
| **Großbuchstaben** | Alles groß | `München Hbf` → `MÜNCHEN HBF` |
| **Kleinbuchstaben** | Alles klein | `ICE 583` → `ice 583` |
| **Leerzeichen außen entfernen** | Entfernt Leerzeichen am Anfang und am Ende | `␣6␣` → `6` |
| **Ersetzen** | Ersetzt einen Text überall durch einen anderen | `Hbf` → `Hauptbahnhof` |
| **Text davor** | Nur der Teil vor einem Trennzeichen | `13:30` mit `:` → `13` |
| **Text danach** | Nur der Teil nach einem Trennzeichen | `13:30` mit `:` → `30` |
| **Zeichen am Anfang entfernen** | Entfernt ein Zeichen am Anfang | `*Hält nicht` mit `*` → `Hält nicht` |
| **Zeichen überall entfernen** | Entfernt ein Zeichen überall | `S-1` mit `-` → `S1` |
| **Bereich entfernen** | Entfernt alles zwischen zwei Zeichen, die Zeichen mit | `Halt {110}` mit `{` und `}` → `Halt ` |
| **voranstellen** | Setzt einen Text davor | `5` mit `+` → `+5` |
| **anhängen** | Hängt einen Text an | `5` mit ` min` → `5 min` |
| **Zeichen an Stelle** | Nur ein einzelnes Zeichen. Gezählt wird ab 0, das erste Zeichen hat also die Stelle 0 | `ICE 583` mit `4` → `5` |
| **Anzahl Zeichen** | Zählt die Zeichen, Leerzeichen mit | `ICE 583` → `7` |

> **Hinweis:** **Zeichen an Stelle** und **Anzahl Zeichen** gibt es ab Version **v1.0.48-beta** der App. Auf dem Anzeiger brauchen sie die Firmware **3.3.23-beta** oder neuer.

Hat der Text an der gewählten Stelle kein Zeichen mehr, bleibt der Platzhalter leer. In einer [Wiederholung](wiederholung.md) kannst du als Stelle auch den Zähler `i` eintragen.

**Muster**

**Muster (Regex)** schneidet einen Teil heraus. Fertige Vorgaben sind:

- **erste Zahl**: aus „IC 23“ wird „23“
- **Buchstaben am Anfang**: aus „IC 23“ wird „IC“
- **erste N Zeichen**: die ersten Zeichen, ihre Anzahl stellst du ein
- **Uhrzeit**: eine Uhrzeit wie „10:15“ aus einem längeren Text
- **eigenes Muster**: für Kenner von regulären Ausdrücken

Passt das Muster nicht, steht im Fenster „kein Treffer“ und der Platzhalter bleibt leer.

**Rechnen**

**plus**, **minus**, **mal**, **geteilt**, **Rest** und **runden** rechnen mit Zahlen, zum Beispiel mit der Verspätung. Ist der Wert keine Zahl, bleibt er unverändert. Rechnen brauchst du vor allem für Uhrzeiger und Animationen.

**Zeit**

| Filter | Wirkung | Beispiel |
|---|---|---|
| **Uhrzeit → Minuten** | Uhrzeit in Minuten seit Mitternacht | `10:15` → `615` |
| **Minuten → Uhrzeit** | Umgekehrt | `615` → `10:15` |
| **Datum/Zeit formatieren** | Uhrzeit und Datum in eine Form bringen | siehe [Uhrzeit und Datum](uhrzeit-und-datum.md) |

---

## Beispiele aus der Praxis

**Die Zugnummer in Großbuchstaben:** Platzhalter **Zug 1 › Nummer**, Filter **Großbuchstaben**.

**Verspätung als „+5“:** Platzhalter **Zug 1 › Verspätung**, Filter **voranstellen** mit `+`. Damit „+0“ nicht erscheint, wenn der Zug pünktlich ist, setzt du die Ebene in eine [Bedingung](bedingungen.md): **Zug 1 › Verspätung** **ist größer als** `0`.

**Hinweis ohne Sternchen:** Manche Hinweise beginnen mit `*`. Filter **Zeichen am Anfang entfernen** mit `*`.

**Nur die Stunde der Abfahrt:** Platzhalter **Zug 1 › Zeit**, Filter **Text davor** mit `:`.

> **Tipp:** Probiere jeden Filter mit den [Testdaten](editor.md#testdaten) aus. Trag dort zum Beispiel einen Hinweis mit Sternchen ein und schau im Fenster des Platzhalters nach, was jeder Schritt ergibt.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Der Text zeigt nichts an, obwohl ein Platzhalter darin steht | Die Angabe ist in den Testdaten leer. Schau rechts neben **ergibt** oder im Reiter **Testdaten** nach |
| Ein Filter verändert nichts | Prüfe im Fenster des Platzhalters jeden Schritt. Häufig passt das Zeichen nicht, zum Beispiel ein Leerzeichen zu viel |
| **Muster (Regex)** ergibt „kein Treffer“ | Das Muster passt nicht zum Wert. Nimm eine der Vorgaben oder prüfe das eigene Muster |
