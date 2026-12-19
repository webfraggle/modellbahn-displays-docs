---
title: Texte und Schriften
layout: anleitung
parent: ZZA Template Generator
nav_order: 4
---

# Texte und Schriften

Texte sind das Wichtigste auf einem Zugzielanzeiger: Uhrzeit, Ziel, Zugnummer, Hinweis. Diese Seite zeigt, wie du Schriften ins Template holst und alle Einstellungen einer Text-Ebene nutzt, bis hin zu langen Zielen, die nicht in eine Zeile passen.

> **Vorabversion:** Der ZZA Template Generator ist noch nicht veröffentlicht. Beschriftungen und Abläufe können sich bis dahin noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Schriften ins Template holen

Jede Text-Ebene braucht eine Schrift. Eine Schrift ist eine Datei mit der Endung `.ttf` oder `.otf`. Damit ein Template sie benutzen kann, sind zwei Schritte nötig:

1. Die Schriftdatei muss im Ordner des Templates liegen (**hochladen**)
2. Sie muss in den Einstellungen des Templates unter **Schriften** eingetragen sein (**hinzufügen**). Dabei bekommt sie einen kurzen Namen, unter dem sie in der Auswahlliste **Schrift** erscheint

Beides erledigst du in einem Zug:

1. Wähle eine Text-Ebene aus und öffne rechts die Auswahlliste **Schrift**
2. Wähle den letzten Eintrag **+ Schrift hinzufügen …**. Rechts erscheinen die Einstellungen des Templates mit dem Abschnitt **Schriften**
3. Klicke neben **Datei** auf **Hochladen …** und wähle die Schriftdatei auf deinem Computer aus. Liegt sie schon im Ordner des Templates, wählst du sie stattdessen in der Auswahlliste **Datei**
4. Im Feld **Name** schlägt der Editor einen Namen vor, zum Beispiel `roboto_bold`. Du kannst ihn ändern: Klickst du in das Feld, ist der Vorschlag markiert, und was du tippst, ersetzt ihn. Erlaubt sind Buchstaben, Ziffern, `_` und `-`, vorn ein Buchstabe
5. Klicke auf **Hinzufügen**

![Rechts die Einstellungen des Templates, unten der Abschnitt Schriften: die vorhandenen Schriften bold und cond, darunter das Formular mit der Auswahl Datei, dem Link Hochladen, dem Feld Name und den Knöpfen Hinzufügen und Abbrechen](texte-schrift-hinzufuegen.png){: style="max-width: 50%;" }

Danach steht die Schrift bei jeder Text-Ebene in der Auswahlliste **Schrift**. Denselben Abschnitt erreichst du auch über **Template** über der Liste der Ebenen. Dort heißt der Knopf **+ Schrift**.

> **Wichtig:** Eine Schrift, die du nur im Reiter **Dateien** hochgeladen hast, erscheint **nicht** in der Auswahlliste **Schrift**. Sie muss erst unter **Schriften** hinzugefügt werden, wie oben beschrieben.

> **Tipp:** Für fett und normal brauchst du zwei Schriftdateien, zum Beispiel `Roboto-Bold.ttf` und `Roboto-Regular.ttf`. Füge beide hinzu und gib ihnen Namen wie `fett` und `normal`.

> **Hinweis:** Achte auf die Lizenz der Schrift. Schriften von [Google Fonts](https://fonts.google.com) darfst du frei verwenden. Das Template wandert mit der Schrift auf den Anzeiger und, wenn du es weitergibst, zu anderen.

### Eine Schrift wieder entfernen

In der Liste unter **Schriften** steht hinter jeder Schrift ein Papierkorb. Er lässt sich nur anklicken, wenn keine Text-Ebene die Schrift benutzt. Danach liegt die Datei noch im Ordner. Löschen kannst du sie im Reiter **Dateien**.

---

## Die Eigenschaften einer Text-Ebene

Wähle eine Text-Ebene aus. Rechts stehen ihre Eigenschaften:

![Rechts die Eigenschaften eines Textes: Inhalt mit dem Platzhalter Zug 1 › Ziel und dem Ergebnis München Hbf, Schrift bold mit Größe 20, Farbe #1e1e1e, Farbe, Position X und Y, Ausrichtung, darunter die Abschnitte Textbox, Animation und Erweitert](texte-eigenschaften.png){: style="max-width: 50%;" }

- **Inhalt**: der Text. Du kannst festen Text tippen und über **+ Platzhalter** Angaben des Zuges einsetzen. Darunter steht neben **ergibt**, was mit den Testdaten herauskommt. Mehr dazu unter [Platzhalter und Textumformungen](platzhalter.md)
- **Schrift**: links die Schrift, rechts neben dem Zeichen **⌀** die Größe. Kommazahlen sind erlaubt, zum Beispiel `13.5`
- **Farbe**: Klick auf das Farbfeld öffnet die Farbauswahl. Du kannst auch einen Farbwert wie `FFCC00` eintippen und **Enter** drücken. Das Zeichen `#` davor ist erlaubt, aber nicht nötig. Unter der Auswahl stehen die Farben, die das Template schon benutzt
- **Position**: **X** ist der Abstand von links, **Y** der Abstand von oben, in Bildpunkten
- **Ausrichtung**: linksbündig, zentriert oder rechtsbündig

Ohne Textbox gilt für die Ausrichtung: Bei **links** ist **X** der linke Rand des Textes, bei **zentriert** seine Mitte, bei **rechts** sein rechter Rand. Ein rechtsbündiger Text wächst also nach links, wenn er länger wird. Das ist praktisch für Uhrzeiten am rechten Rand.

### Was ein neuer Text mitbringt

Ein neuer Text (**+ Ebene**, **Text**) heißt zunächst „Text“ und bringt diese Einstellungen mit:

- **Schrift**: die erste Schrift aus den Einstellungen des Templates, Größe `20`
- **Farbe**: die Farbe des Textes, den du zuletzt ausgewählt oder geändert hast. Gab es noch keinen, wählt der Editor Schwarz, oder Weiß, wenn der Text auf einer dunklen Fläche landet
- **Text sitzt**: **Grundlinie**, siehe [Die Textbox](#die-textbox)

> **Tipp:** Weil ein neuer Text die Farbe des zuletzt gewählten übernimmt, ist er manchmal kaum zu sehen, zum Beispiel weiß auf der weißen Tafel. Stell dann einfach die Farbe ein. Oder wähle vorher einen Text in der passenden Farbe aus oder nimm **Duplizieren**.

> **Hinweis:** Feste Texte dürfen nur Zeichen enthalten, die der Anzeiger kennt: Buchstaben mit Umlauten, Ziffern und die üblichen Satzzeichen. Typografische Anführungszeichen „ “, der lange Gedankenstrich – und das Euro-Zeichen € gehören **nicht** dazu. Nimm stattdessen `"` und `-`. Sonst lässt sich das Template nicht für den Anzeiger exportieren, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md#nicht-zza-kompatibel).

---

## Die Textbox

Im Abschnitt **Textbox** gibst du dem Text einen festen Rahmen. Das brauchst du für Ausrichtung in einem Feld, für mehrere Zeilen und für die Laufschrift.

- **Größe**: **B** ist die Breite, **H** die Höhe der Box. Leer lassen heißt: keine Box, der Text ist so groß wie sein Inhalt. Mit Box lässt sich der Text auf der Leinwand an den Griffen größer und kleiner ziehen
- **Text sitzt**: **oben**, **mittig** oder **unten** in der Box. **mittig** und **unten** brauchen eine Höhe. **Grundlinie** bedeutet: **Y** ist die Linie, auf der die Buchstaben stehen. So stehen Texte in verschiedenen Größen sauber auf einer Linie
- **Zeilenabstand**: der Abstand der Zeilen, als Vielfaches. `1` ist normal, `1.2` etwas weiter
- **Umbruch bei**: ab welcher Breite der Text in die nächste Zeile umbricht. Leer heißt: an der Breite der Box

Mit einer Box richtet **Ausrichtung** den Text innerhalb der Box aus. So steht ein Gleis zum Beispiel immer genau in der Mitte seines Feldes, ob es „6“ oder „12“ heißt.

![Das Ziel München Hbf in einer Textbox von 100 × 50 Bildpunkten, umgebrochen in die Zeilen München und Hbf; der orangefarbene Rahmen zeigt die Box, rechts im Abschnitt Textbox die Größe B 100 und H 50 und Text sitzt mittig](texte-textbox.png)

Der Umbruch geschieht zuerst an Leerzeichen, dann nach einem Bindestrich. So wird aus „München Hbf“ in einer Box von 100 Bildpunkten „München“ und „Hbf“, und aus „Hamburg-Altona“ in einer schmalen Box „Hamburg-“ und „Altona“. Passt ein einzelnes Wort gar nicht in die Box, bricht der Editor es mitten im Wort um.

---

## Wenn ein Text zu lang ist

Ziele wie „Frankfurt(M) Flughafen Fernbahnhof“ sind länger als der Platz auf dem Display. Prüfe deshalb immer mit dem längsten Ziel deiner Züge: Trag es in den [Testdaten](editor.md#testdaten) ein und schau, was passiert. Es gibt mehrere Wege:

- **Kleinere Schrift**: Stell im Feld **⌀** eine kleinere Größe ein
- **Schmaler machen**: Im Abschnitt **Erweitert** stauchst du die Schrift bei **Stauchen**. Das linke Feld (**↔**) macht die Buchstaben schmaler, zum Beispiel `0.8`, das rechte (**↕**) höher oder flacher. `1` bedeutet unverändert
- **Zwei Zeilen**: Gib dem Text eine Textbox mit Breite und Höhe für zwei Zeilen
- **Laufschrift**: Der Text läuft durch das Feld, siehe [Animation](animation.md#laufschrift)
- **Abdecken**: Ein Text ohne Box läuft über sein Feld hinaus, zum Beispiel über den Rand oder in das Gleis-Feld. Lege ein Rechteck in der Hintergrundfarbe **über** den Text, also in der Liste darüber, dort wo er nicht hin soll. Das mitgelieferte Template **ZZA Standard hell 1.05"** macht das mit der Ebene **Rand rechts**: Alles, was rechts über den Rand ragt, verschwindet darunter

> **Tipp:** Was in der Liste oben steht, liegt im Bild vorn. Ein Abdeck-Rechteck muss deshalb **über** dem Text stehen, den es abschneiden soll.

---

## Erweitert: Verkettung und Elemente einpassen

Der Abschnitt **Erweitert** enthält neben **Stauchen** zwei Dinge für Fortgeschrittene.

### Verkettung

Manchmal soll ein Text direkt hinter einem anderen beginnen, egal wie lang der erste ist, zum Beispiel die Zugnummer gleich hinter der Uhrzeit.

1. Gib dem ersten Text unter **Name** einen Namen, zum Beispiel `zeit`. Das geht nur bei linksbündigem Text ohne Laufschrift
2. Unter **Abstand danach** stellst du ein, wie viele Bildpunkte Platz bleiben sollen
3. Klicke beim zweiten Text neben **X** auf **fx** und wähle `zeit.end`. Das ist die rechte Kante des ersten Textes plus Abstand

Der zweite Text rückt jetzt mit, wenn der erste länger oder kürzer wird. In der Liste trägt er ein **fx**, auf der Leinwand ein Schloss, denn seine Position wird berechnet.

### Elemente einpassen

Für Listen wie die Via-Stationen „Würzburg Hbf - Nürnberg Hbf“: Schalte **Elemente einpassen** ein und trag bei **Trennen bei** das Zeichen ein, das die Stationen trennt, hier `-`. Der Text wird dort geteilt und in einer Zeile nebeneinander gesetzt, mit **Abstand** Bildpunkten dazwischen. Hast du unter **Umbruch bei** eine Breite eingetragen, fallen die Stationen weg, die nicht mehr hineinpassen, statt abgeschnitten zu werden.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Ein neuer Text ist nicht zu sehen | Er hat die Farbe des zuletzt gewählten Textes übernommen, zum Beispiel Weiß auf weißem Grund. Stell rechts bei **Farbe** eine andere ein |
| Die Schrift ist hochgeladen, steht aber nicht in der Liste **Schrift** | Hochladen allein genügt nicht. Wähle in der Liste **Schrift** den Eintrag **+ Schrift hinzufügen …**, wähle bei **Datei** deine Schriftdatei und klicke auf **Hinzufügen** |
| **+ Ebene** → **Text** legt keinen Text an | Das Template hat noch keine Schrift. Füge rechts unter **Schriften** eine hinzu und versuch es noch einmal |
| Der Papierkorb hinter einer Schrift ist grau | Eine Text-Ebene benutzt die Schrift noch. Stell dort zuerst eine andere Schrift ein |
| **Hinzufügen** meldet „Diesen Namen gibt es schon“ | Jede Schrift braucht einen eigenen Namen. Ändere das Feld **Name** |
| **mittig** oder **unten** bei **Text sitzt** wirken nicht | Die Textbox hat keine Höhe. Trag unter **Größe** bei **H** eine Höhe ein |
| Ein Text ragt in ein anderes Feld | Mach ihn kleiner oder schmaler, gib ihm eine Textbox oder decke den Überstand mit einem Rechteck ab, siehe [Wenn ein Text zu lang ist](#wenn-ein-text-zu-lang-ist) |
| **Name** für Verkettung meldet „Geht nur bei Ausrichtung links“ | Stell den Text auf linksbündig |
