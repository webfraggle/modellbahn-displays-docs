---
title: Bilder, Formen und Drehung
layout: anleitung
parent: ZZA Template Generator
nav_order: 8
---

# Bilder, Formen und Drehung

Neben Texten besteht ein Template aus Bildern und Farbflächen. Diese Seite zeigt, wie du Bilder einsetzt und in der Größe änderst, Flächen und Linien zeichnest, Bilder drehst und Uhrzeiger baust. Zum Schluss geht es um die Kopie, die aus der oberen Hälfte das zweite Display macht.

> **Vorabversion:** Der ZZA Template Generator ist noch nicht veröffentlicht. Beschriftungen und Abläufe können sich bis dahin noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Bilder

### Ein Bild einsetzen

Klicke auf **+ Ebene** und **Bild**. Im Fenster **Bild wählen** stehen alle Bilder, die schon im Ordner des Templates liegen. Klicke eines an, oder lade mit **Hochladen …** ein neues hoch. Erlaubt sind PNG- und JPG-Dateien.

Das Bild einer vorhandenen Ebene tauschst du rechts unter **Datei** aus: Klick auf ein anderes Vorschaubild oder auf **Hochladen …**.

> **Tipp:** Nimm für Logos und Symbole PNG-Dateien mit durchsichtigem Hintergrund. Dann liegt nur das Logo auf deiner Anzeige, ohne weißen Kasten drumherum.

### Die Größe eines Bildes

Ein neues Bild erscheint so groß, wie die Datei ist. Im Abschnitt **Größe** steht dann zum Beispiel „36 × 36, wie die Datei“. Ändern kannst du die Größe auf zwei Wegen:

- Ziehe auf der Leinwand an den Griffen des Rahmens. Das Seitenverhältnis bleibt dabei erhalten
- Trag unter **Größe** bei **B** eine Breite und bei **H** eine Höhe ein. Leer bedeutet: so groß wie die Datei

> **Hinweis:** Ein Display des Anzeigers ist 240 × 120 Bildpunkte groß. Ein Logo ist darauf oft nur 10 bis 20 Bildpunkte hoch. Bereite Bilder am besten schon in der richtigen Größe vor, zum Beispiel mit einem Bildbearbeitungsprogramm. Verkleinert der Editor ein großes Bild stark, wirkt es oft unscharf, und das Paket für den Anzeiger wird unnötig groß.

---

## Rechtecke: Flächen, Balken und Linien

Mit **+ Ebene** und **Rechteck** legst du eine Farbfläche an. Rechts stellst du ein:

- **Farbe**: Klick auf das Farbfeld oder einen Farbwert wie `3c3c3c` eintippen und **Enter** drücken. Das `#` davor darfst du weglassen. Ein neues Rechteck ist weiß
- **Position**: **X** und **Y** der linken oberen Ecke
- **Größe**: **B** (Breite) und **H** (Höhe)

![Rechts die Eigenschaften eines Rechtecks: Farbe, Position mit X und Y, Größe mit B und H](bilder-rechteck.png){: style="max-width: 50%;" }

Damit baust du:

- **Hintergründe** und farbige Felder, zum Beispiel das Feld für das Gleis
- **Linien**: ein Rechteck mit der Höhe `1` ist eine waagrechte Linie, eines mit der Breite `1` eine senkrechte
- **Abdeckungen** gegen zu lange Texte, siehe [Texte und Schriften](texte-und-schriften.md#wenn-ein-text-zu-lang-ist)

> **Tipp:** Ein Farbwert mit acht Stellen ist halb durchsichtig. Die letzten beiden Stellen bestimmen, wie stark die Farbe deckt: `#FF000088` ist ein halb durchsichtiges Rot.

---

## Bilder drehen

Ein Bild hat den Abschnitt **Drehung** mit diesen Möglichkeiten:

| Auswahl | Wirkung |
|---|---|
| **Keine** | Das Bild steht gerade |
| **Fester Winkel** | Das Bild ist um den Winkel gedreht, den du bei **Winkel** einträgst |
| **Stundenzeiger** | Dreht sich mit der Uhrzeit, 1 Runde in 12 Stunden |
| **Minutenzeiger** | 1 Runde je Stunde |
| **Sekundenzeiger** | 1 Runde je Minute |
| **Eigene Formel** | Für Fortgeschrittene: der Winkel wird berechnet |

![Rechts die Eigenschaften des Bildes achtung.png: Datei mit dem Vorschaubild und Hochladen, Drehpunkt mit X und Y und der Hinweis, dass die Position bei gedrehten Bildern die Bildmitte ist; im Abschnitt Drehung ist Fester Winkel gewählt, darunter das Feld Winkel](bilder-drehung.png){: style="max-width: 50%;" }

Für alle Drehungen gilt:

- 0° zeigt nach oben, gedreht wird im Uhrzeigersinn
- Ein gedrehtes Bild dreht sich um seine **Mitte**. Deshalb heißt die Position dann **Drehpunkt**: **X** und **Y** sind die Bildmitte, nicht mehr die linke obere Ecke

### Uhrzeiger

Für eine Uhr mit Zeigern brauchst du ein Bild für jeden Zeiger. Damit der Zeiger richtig dreht, muss das Bild so gezeichnet sein:

- Der Zeiger zeigt **nach oben**, wie auf 12 Uhr
- Die Drehachse liegt genau in der **Mitte** des Bildes. Das Bild ist also doppelt so hoch wie der Zeiger lang, und die untere Hälfte bleibt durchsichtig

So setzt du einen Zeiger ein:

1. Füge das Zifferblatt als Bild ein
2. Füge den Zeiger als Bild ein
3. Wähle unter **Drehung** zum Beispiel **Minutenzeiger**
4. Trag unter **Drehpunkt** bei **X** und **Y** die Mitte des Zifferblatts ein

Ohne Animation steht der Zeiger in der Vorschau still. Der Editor bietet deshalb gleich den Knopf **Animation „Uhr“ einschalten** an. Mit der Animation **Uhr** (60 Bilder, je 1 Sekunde) läuft der Zeiger, und unter der Leinwand erscheint eine Zeitleiste zum Ausprobieren, siehe [Animation](animation.md).

![Rechts im Abschnitt Drehung ist Minutenzeiger gewählt; darunter die Formel, der Hinweis, dass der Zeiger ohne Animation stillsteht, und der Knopf Animation Uhr einschalten](bilder-zeiger.png){: style="max-width: 50%;" }

> **Tipp:** Die **Bahnhofsuhr 1.05"** auf [gen.yuv.de](https://gen.yuv.de) ist ein fertiges Beispiel mit Zifferblatt und drei Zeigern.

---

## Die untere Hälfte: Spiegeln / Kopieren

Ein Template zeichnet beide Displays eines Gleises in einem Bild: oben das eine, unten das andere. Damit du nicht alles doppelt bauen musst, kopiert eine Ebene vom Typ **Spiegeln / Kopieren** einen Teil des Bildes an eine andere Stelle.

Eine neue Ebene **Spiegeln / Kopieren** (über **+ Ebene**) kopiert gleich die ganze obere Hälfte nach unten und heißt **Obere Hälfte nach unten**. Wählst du eine solche Ebene aus, zeigt die Leinwand zwei Rahmen: Der gestrichelte ist die **Quelle**, der feste das **Ziel**. Beide lassen sich auf der Leinwand ziehen. Rechts stehen:

- **Vorgabe**: der Knopf **Obere Hälfte nach unten** stellt alles für eine einfache Kopie der oberen Hälfte ein
- **Quelle**: **X**, **Y**, **B** und **H** des Bereichs, der kopiert wird
- **Ziel**: **X** und **Y**, wohin er kopiert wird

![Rechts die Eigenschaften einer Kopie: Vorgabe mit dem Knopf Obere Hälfte nach unten, Quelle mit X, Y, B und H, Ziel mit X und Y und der Hinweis, dass nur kopiert wird, was bis hierher gezeichnet ist](bilder-kopie.png){: style="max-width: 50%;" }

> **Wichtig:** Eine Kopie nimmt nur, was **unter** ihr in der Liste liegt. Ebenen, die in der Liste über der Kopie stehen, werden nicht mitkopiert. Deshalb stehen die Kopien ganz oben in der Liste.

### Beide Displays gleich oder gespiegelt

Ein Anzeiger am Bahnsteig hat zwei Seiten. Es gibt zwei übliche Aufteilungen:

- **Beide gleich:** Das untere Display zeigt genau dasselbe wie das obere. Dafür genügt eine Kopie mit der Vorgabe **Obere Hälfte nach unten**. So ist das mitgelieferte Template **ZZA Standard hell 1.05"** gebaut, die Ebene heißt dort **Untere Hälfte**
- **Gespiegelt:** Das Gleis-Feld steht auf beiden Seiten außen, oben also links und unten rechts. Dafür braucht es zwei Kopien. Bei einem Gleis-Feld von 44 Bildpunkten Breite kopiert die eine das Inhaltsfeld (**Quelle** X `44`, Y `0`, B `196`, H `120`) nach links unten (**Ziel** X `0`, Y `120`), die andere das Gleis-Feld (**Quelle** X `0`, Y `0`, B `44`, H `120`) nach rechts unten (**Ziel** X `196`, Y `120`)

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Ein Bild ist unscharf | Es wird stark verkleinert. Bereite es in der Größe vor, in der es erscheinen soll |
| Ein Logo hat einen weißen Kasten | Das Bild hat keinen durchsichtigen Hintergrund. Nimm eine PNG-Datei mit durchsichtigem Hintergrund |
| Ein gedrehtes Bild springt an eine andere Stelle | Mit Drehung sind **X** und **Y** die Bildmitte. Trag dort die Mitte ein, um die sich das Bild drehen soll |
| Ein Zeiger dreht sich um sein Ende statt um die Uhrmitte, oder er eiert | Die Drehachse liegt nicht in der Bildmitte. Zeichne das Zeigerbild doppelt so hoch und lass die untere Hälfte durchsichtig |
| Der Zeiger bewegt sich in der Vorschau nicht | Schalte die Animation **Uhr** ein |
| Etwas fehlt in der unteren Hälfte | Die Ebene steht in der Liste über der Kopie. Ziehe sie unter die Kopie-Ebenen |
