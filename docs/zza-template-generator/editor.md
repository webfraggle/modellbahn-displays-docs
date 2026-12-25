---
title: Der Editor im Detail
layout: anleitung
parent: ZZA Template Generator
nav_order: 3
---

# Der Editor im Detail

Diese Seite erklärt alle Bereiche des Editors und die Handgriffe, die überall gleich sind: Ebenen auswählen, verschieben und ordnen, die Einstellungen des Templates, Speichern und Rückgängig. Wenn du [dein erstes Template](erstes-template.md) gebaut hast, kennst du das Wichtigste schon. Hier steht der Rest zum Nachschlagen.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Den Editor öffnen

- **Neues Template:** In der Galerie auf **+ Neues Template** klicken, einen Namen eingeben, unter **Beginnen mit** wählen und **Anlegen** klicken. Der Editor öffnet sich sofort, siehe [Ein neues Template anlegen](#ein-neues-template-anlegen)
- **Vorhandenes Template:** In der Galerie auf das Template klicken. Auf der Vorschauseite unter dem Bild auf **Bearbeiten** klicken

Zurück zur Vorschauseite kommst du oben links über **← Vorschau**.

---

## Ein neues Template anlegen

Im Fenster von **+ Neues Template** gibst du den Namen ein: Kleinbuchstaben, Ziffern und Bindestriche, höchstens 24 Zeichen. Unter dem Feld zählt die App mit. Darunter wählst du bei **Beginnen mit**, womit das Template anfängt:

- **Beispiel** (vorausgewählt): eine Kopie des mitgelieferten Templates **ZZA Standard hell 1.05"** mit allen Ebenen, den beiden Roboto-Schriften und dem Warnzeichen. Als Titel steht der Name des neuen Templates darin. Das ist der schnellste Weg, wenn du ein fertiges Layout abwandeln möchtest
- **Leer**: keine Ebenen und keine Schriften, nur Testdaten mit drei Zügen. Damit baust du von Grund auf, wie in [Dein erstes Template](erstes-template.md)

![Das Fenster Name des neuen Templates mit dem Namen mein-anzeiger, darunter Beginnen mit und den Möglichkeiten Beispiel und Leer, jeweils mit einer kurzen Erklärung; Leer ist ausgewählt](erstes-template-neues-template.png){: style="max-width: 60%;" }

---

## Die Bereiche

![Der Editor mit dem Template ZZA Standard hell 1.05": oben die Leiste mit Vorschau, Editor, dem Namen des Templates, Umbenennen, den Reitern Ebenen und YAML sowie Für ZZA exportieren und Speichern; links die Liste der Ebenen, in der Mitte die Leinwand mit beiden Displays, rechts die Einstellungen des Templates](editor-bereiche.png)

**Oben** in der Leiste stehen:

- **← Vorschau**: zurück zur Vorschauseite des Templates
- der Name des Templates und daneben **Umbenennen**
- die Reiter **Ebenen** und **YAML**: die Ansicht mit der Maus oder als Text. Du arbeitest fast immer in **Ebenen**
- **Für ZZA exportieren**: das Paket für den Anzeiger, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md)
- **Speichern**

**Links** stehen zwei Reiter:

- **Ebenen**: die Liste aller Teile deines Bildes. Darüber die Knöpfe **+ Ebene** und **Template** sowie zwei Symbole zum Duplizieren und Löschen der ausgewählten Ebene
- **Dateien**: alle Dateien im Ordner des Templates, siehe [Der Reiter Dateien](#der-reiter-dateien)

**In der Mitte** liegt die **Leinwand**. Sie zeigt das Bild so, wie es später auf dem Anzeiger aussieht, oben das eine Display, unten das andere. Darüber stehen:

- **1×** bis **4×**: die Vergrößerung
- **Raster**: ein Gitter aus einzelnen Bildpunkten. Es ist erst ab **3×** zu sehen
- **ZZA-Ansicht**: zeigt das Bild so, wie es der Anzeiger selbst zeichnet, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md)

Ganz rechts über der Leinwand steht, wo die ausgewählte Ebene liegt und wie groß sie ist, zum Beispiel `52, 36 · 211 × 28`. Die ersten beiden Zahlen sind der Abstand von links und von oben, die beiden anderen Breite und Höhe, alles in Bildpunkten.

**Rechts** stehen zwei Reiter:

- **Eigenschaften**: die Einstellungen der ausgewählten Ebene. Ist keine Ebene ausgewählt, stehen hier die Einstellungen des ganzen Templates
- **Testdaten**: die Beispielzüge, mit denen die Leinwand zeichnet, siehe [Testdaten](#testdaten)

> **Tipp:** Die linke und die rechte Spalte lassen sich verbreitern. Ziehe dazu die Trennlinie zur Leinwand mit der Maus. Ein Doppelklick auf die Trennlinie stellt die übliche Breite wieder her.

---

## Was eine Ebene ist

Dein Bild besteht aus Ebenen, die übereinanderliegen wie Folien. Jede Ebene ist ein Teil des Bildes. Über **+ Ebene** fügst du hinzu:

| Eintrag | Wofür |
|---|---|
| **Text** | Fester Text oder Daten vom Zug, zum Beispiel das Ziel |
| **Bild** | Ein PNG- oder JPG-Bild aus dem Ordner des Templates, zum Beispiel ein Logo |
| **Rechteck** | Eine Farbfläche, ein Balken oder eine Linie |
| **Bedingung** | Eine Klammer für Ebenen, die nur manchmal erscheinen, siehe [Bedingungen](bedingungen.md) |
| **Wiederholung** | Ebenen, die für jeden Eintrag einer Liste gezeichnet werden, zum Beispiel die Halte untereinander, siehe [Wiederholung](wiederholung.md) |
| **Spiegeln / Kopieren** | Setzt einen Teil des Bildes an eine andere Stelle, zum Beispiel die obere Hälfte nach unten, siehe [Bilder, Formen und Drehung](bilder-formen-drehung.md) |

![Das geöffnete Menü von + Ebene mit den Einträgen Text, Bild, Rechteck, Bedingung, Wiederholung und Spiegeln / Kopieren, jeweils mit einer kurzen Erklärung](editor-plus-ebene.png){: style="max-width: 50%;" }

Die neue Ebene landet in der Liste über der Ebene, die gerade ausgewählt ist. Ist eine Ebene in einer Bedingung ausgewählt, kommt die neue mit in dieselbe Bedingung. Ist gar nichts ausgewählt (Klick auf die graue Fläche neben dem Bild), kommt sie ganz nach oben.

---

## Ebenen auswählen, verschieben und ändern

- **Auswählen:** Klicke die Ebene in der Liste oder auf der Leinwand an. Sie bekommt einen orangefarbenen Rahmen. Liegen mehrere Ebenen übereinander, wählt ein weiterer Klick an derselben Stelle die Ebene darunter
- **Auswahl aufheben:** Drücke **Esc** oder klicke auf die graue Fläche neben dem Bild
- **Verschieben:** Ziehe die Ebene auf der Leinwand mit gedrückter Maustaste. Am Rand und in der Mitte der Leinwand rastet sie ein. Hältst du dabei die **Umschalttaste**, bleibt die Richtung gerade. Die **Alt-Taste** schaltet das Einrasten ab
- **Bildpunktgenau verschieben:** Die **Pfeiltasten** verschieben die ausgewählte Ebene um einen Bildpunkt, mit **Umschalttaste** um zehn
- **Größe ändern:** Ziehe an den kleinen Quadraten am Rahmen. Das geht bei Rechtecken, Bildern und bei Texten mit Textbox
- **Genaue Werte:** Rechts unter **Eigenschaften** tippst du Zahlen direkt ein, zum Beispiel bei **Position** in die Felder **X** (Abstand von links) und **Y** (Abstand von oben). Mit **Enter** übernimmst du den Wert

> **Hinweis:** Neben manchen Zahlenfeldern steht **fx**. Damit lässt sich ein Wert berechnen statt fest eintragen, zum Beispiel „rechts neben der Zugnummer“. Eine Ebene mit berechneter Position trägt in der Liste ein **fx** und am Rahmen ein Schloss. In dieser Richtung lässt sie sich nicht ziehen. Für den Anfang brauchst du **fx** nicht. Wichtig wird es bei einer [Wiederholung](wiederholung.md).

### Umbenennen, duplizieren, löschen

Klicke mit der **rechten Maustaste** auf eine Ebene in der Liste. Das Menü bietet:

- **In Bedingung setzen** und **Aus Bedingung lösen**, siehe [Bedingungen](bedingungen.md)
- **Umbenennen**: gibt der Ebene einen Namen, der in der Liste steht. Das geht auch mit einem Doppelklick auf die Zeile oder mit **F2**, wenn die Zeile in der Liste ausgewählt ist (am Mac je nach Tastatur **fn+F2**)
- **Duplizieren**: legt eine Kopie an
- **Löschen**

![Das Menü der rechten Maustaste auf einer Ebene: In Bedingung setzen, das ausgegraute Aus Bedingung lösen, Umbenennen mit F2, Duplizieren mit ⌘D und in Rot Löschen mit Entf](editor-kontextmenue.png){: style="max-width: 50%;" }

> **Tipp:** Gib Ebenen sprechende Namen wie „Gleisnummer“ oder „Hinweis: Text“. Das mitgelieferte Template **ZZA Standard hell 1.05"** zeigt, wie übersichtlich die Liste damit wird.

### Die Reihenfolge der Ebenen

Für die Liste gilt: **Was oben steht, liegt im Bild vorn.** Um eine Ebene nach vorn oder hinten zu bringen, ziehe ihre Zeile in der Liste nach oben oder unten. Eine Linie zeigt, wo sie landet.

Die Ebenen für die untere Hälfte stehen ganz oben in der Liste, denn sie kopieren alles, was darunter liegt. Neue Ebenen sortiert der Editor deshalb unter ihnen ein.

Blasse Zeilen mit einem durchgestrichenen Auge werden mit den aktuellen [Testdaten](#testdaten) nicht gezeichnet, meistens weil ihre Bedingung gerade nicht zutrifft.

---

## Die Einstellungen des Templates

Klicke über der Liste auf **Template** oder auf die graue Fläche neben dem Bild. Rechts stehen dann die Einstellungen des ganzen Templates:

- **Name**: der Titel in der Galerie, zum Beispiel „Mein Anzeiger“. Er darf Leerzeichen und Großbuchstaben enthalten. Der Ordnername ändert sich dadurch nicht
- **Beschreibung**: ein kurzer Text für die Galerie
- **Autor**: dein Name, wenn du magst
- **Anleitung**: ein Hinweis, der auf der Vorschauseite steht, zum Beispiel welche Angaben das Template erwartet
- **Leinwand**: die Bildgröße, immer 240 × 240 Bildpunkte für den 1,05"-Anzeiger
- **Zeitzone**: für Uhrzeit und Datum, siehe [Uhrzeit und Datum](uhrzeit-und-datum.md)
- **Animation**: ob und wie sich das Bild bewegt, siehe [Animation](animation.md)
- **Schriften**: die Schriften des Templates, siehe [Texte und Schriften](texte-und-schriften.md)

![Rechts die Einstellungen des Templates: Name, Beschreibung, Autor, Anleitung, Leinwand 240 × 240 px (fest), Zeitzone, darunter die Abschnitte Animation mit den Möglichkeiten Keine, Uhr, Blinken, Seitenwechsel, Laufschrift und Eigene sowie Schriften mit zwei Schriften](editor-template.png){: style="max-width: 50%;" }

---

## Testdaten

Die Leinwand zeichnet dein Template mit Beispielzügen. Diese stehen rechts im Reiter **Testdaten**. Ein neues Template bringt sie mit: mit **Leer** drei Züge ab Fulda, mit **Beispiel** die Züge des mitgelieferten Templates. Dort kannst du sie ändern, um auszuprobieren, wie das Template mit anderen Zügen aussieht, zum Beispiel mit einem sehr langen Ziel oder ohne Hinweis. Wie das geht, zeigt [Dein erstes Template](erstes-template.md#ausprobieren).

Die Testdaten sind in **JSON** geschrieben, einer Schreibweise für Daten: Jede Zeile hat einen Namen in Anführungszeichen, einen Doppelpunkt und den Wert. Ändere nur, was **zwischen** den Anführungszeichen des Wertes steht.

> **Hinweis:** Änderungen an den Testdaten gelten nur, bis du die Seite neu lädst oder den Editor verlässt. Dauerhaft stehen die Beispieldaten in der Datei `default.json` im Ordner des Templates.

---

## Der Reiter Dateien

Links im Reiter **Dateien** stehen alle Dateien im Ordner des Templates: Bilder, Schriften, `template.yaml` und `default.json`.

- **Hochladen …** legt eine PNG-, JPG-, TTF- oder OTF-Datei von deinem Computer in den Ordner
- Das **×** hinter einer Datei löscht sie nach einer Rückfrage. `template.yaml` und `default.json` lassen sich hier nicht löschen

![Der Reiter Dateien des Templates ZZA Standard hell 1.05" mit dem Knopf Hochladen und den Dateien Roboto-Bold.ttf, RobotoCondensed-Regular.ttf, achtung.png, default.json und template.yaml; hinter den Schriften und dem Bild steht jeweils ein Kreuz](editor-dateien.png){: style="max-width: 40%;" }

> **Tipp:** Lösche Bilder und Schriften, die das Template nicht mehr braucht. Das Paket für den Anzeiger bleibt dann klein.

> **Wichtig:** Der Editor prüft beim Löschen nicht, ob eine Ebene die Datei noch benutzt. Löschst du ein Bild oder eine Schrift, die noch gebraucht wird, lässt sich das Template nicht mehr zeichnen. Lade die Datei dann unter demselben Namen wieder hoch, oder entferne zuerst die Ebenen, die sie benutzen.

---

## Speichern, Rückgängig und Verlassen

- Alles, was du änderst, gilt zuerst nur im Editor. Erst **Speichern** schreibt es in den Ordner des Templates. Ein Punkt am Knopf **Speichern** zeigt, dass es ungespeicherte Änderungen gibt
- **Strg+Z** (am Mac **⌘Z**) nimmt den letzten Schritt zurück. Ein Zieh-Vorgang zählt als ein Schritt
- **Strg+Y** (am Mac **⌘⇧Z**) stellt ihn wieder her
- Verlässt du den Editor mit ungespeicherten Änderungen, fragt er nach: **Speichern und weiter**, **Verwerfen** oder **Abbrechen**

> **Wichtig:** Die **ZZA-Ansicht** und **Für ZZA exportieren** arbeiten mit dem **gespeicherten** Stand. Speichere also vorher.

---

## Das Template umbenennen

Der Name des Templates ist zugleich der Name seines Ordners und der Name auf dem Anzeiger. Ändern kannst du ihn über **Umbenennen** oben im Editor oder auf der Vorschauseite unter **Für Entwickler**:

1. Klicke auf **Umbenennen**
2. Gib im Fenster **Neuer Name des Templates** den neuen Namen ein: Kleinbuchstaben, Ziffern und Bindestriche, höchstens 24 Zeichen
3. Klicke auf **Umbenennen**

![Das Fenster Neuer Name des Templates mit dem Eingabefeld, dem Zähler der Zeichen, einem Hinweis zu den erlaubten Zeichen und den Knöpfen Umbenennen und Abbrechen](editor-umbenennen.png){: style="max-width: 60%;" }

Der Titel unter **Name** in den Einstellungen des Templates bleibt dabei, wie er ist.

> **Hinweis:** Hast du noch nicht gespeichert, warnt der Editor beim ersten Klick auf **Umbenennen**, dass ungespeicherte Änderungen verloren gehen. Speichere zuerst. Ein zweiter Klick öffnet das Fenster trotzdem.

> **Hinweis:** Ein Template, das schon auf dem Anzeiger installiert ist, behält dort seinen alten Namen. Nach dem Umbenennen exportierst und installierst du es neu und wählst es beim Gleis wieder aus.

---

## Der Reiter YAML

Das Template steht im Ordner in der Datei `template.yaml`. **YAML** ist eine Schreibweise für solche Baupläne. Der Reiter **YAML** zeigt diese Datei als Text, links die Dateien des Templates, rechts eine Vorschau. Beide Reiter arbeiten immer am selben Stand: Was du in **Ebenen** änderst, steht sofort im YAML, und umgekehrt.

![Der Reiter YAML: links die Dateien des Templates, in der Mitte der Text der Datei template.yaml mit Zeilennummern, rechts die Vorschau](editor-yaml.png)

Für fast alles brauchst du diesen Reiter nicht. Er ist für Fortgeschrittene, die gern Text bearbeiten, und für die wenigen Dinge, die der Editor nicht mit der Maus kann.

> **Hinweis:** Ist das YAML nach einer Änderung von Hand nicht mehr lesbar, zeigt der Reiter **Ebenen** die Fehlermeldung mit der Zeilennummer und sperrt die Bearbeitung, bis der Fehler behoben ist. **Strg+Z** (am Mac **⌘Z**) nimmt die Änderung zurück.

{% comment %} OFFEN-41: Soll die Doku auf die Beschreibung des Template-Formats (docs/yaml-template-spec.md im Generator-Repo) verlinken? Das Repo ist privat; gibt es eine öffentliche Adresse? {% endcomment %}

---

## Tastenkürzel

| Taste | Wirkung |
|---|---|
| **Strg+S** (Mac **⌘S**) | Speichern |
| **Strg+Z** (Mac **⌘Z**) | Rückgängig |
| **Strg+Y** (Mac **⌘⇧Z**) | Wiederherstellen |
| **Strg+D** (Mac **⌘D**) | Ausgewählte Ebene duplizieren |
| **Entf** oder **Rücktaste** (Mac: Löschtaste) | Ausgewählte Ebene löschen |
| **F2** (Mac je nach Tastatur **fn+F2**) | Ebene umbenennen, wenn ihre Zeile in der Liste ausgewählt ist |
| **Pfeiltasten** | Ausgewählte Ebene um einen Bildpunkt verschieben |
| **Umschalttaste + Pfeiltasten** | Um zehn Bildpunkte verschieben |
| **Esc** | Auswahl aufheben |

Die Tasten wirken nicht, solange du in einem Eingabefeld schreibst.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Eine Ebene lässt sich auf der Leinwand nicht ziehen | Ihre Position wird berechnet (Schloss am Rahmen, **fx** in der Liste). Ändere sie rechts in den Feldern **X** und **Y** |
| Die Pfeiltasten verschieben nichts | Der Cursor steht noch in einem Eingabefeld. Klicke einmal auf die Ebene in der Liste |
| Neben der Leinwand klicken wählt eine Ebene aus | Du hast das Bild getroffen. Klicke weiter außen auf die graue Fläche oder drücke **Esc** |
| Die Bearbeitung ist gesperrt und über der Liste steht „Das YAML ist gerade nicht lesbar“ | Im Reiter **YAML** steht ein Fehler. Nimm die letzte Änderung mit **Strg+Z** (am Mac **⌘Z**) zurück oder korrigiere die genannte Zeile |
| Die untere Hälfte lässt sich nicht bearbeiten | Sie ist eine Kopie der oberen Hälfte. Ändere die Ebenen oben, die untere Hälfte folgt von selbst |
| Nach dem Löschen einer Datei zeichnet das Template nicht mehr | Eine Ebene braucht die gelöschte Datei noch. Lade sie im Reiter **Dateien** unter demselben Namen wieder hoch |
