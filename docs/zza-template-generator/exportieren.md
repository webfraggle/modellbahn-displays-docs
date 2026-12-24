---
title: Exportieren und auf den Anzeiger bringen
layout: anleitung
parent: ZZA Template Generator
nav_order: 11
---

# Exportieren und auf den Anzeiger bringen

Dein Template ist fertig. Damit es auf dem Zugzielanzeiger erscheint, exportierst du es als Paket und spielst dieses über die Weboberfläche auf den Controller. Diese Seite zeigt, wie du vorher prüfst, ob der Anzeiger das Template zeichnen kann, und was zu tun ist, wenn der Export „nicht ZZA-kompatibel“ meldet.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Vorher prüfen: die ZZA-Ansicht

Der Anzeiger zeichnet das Template selbst. Seine Bilder können in Kleinigkeiten von der normalen Vorschau abweichen, etwa an Schriftkanten. Mit der **ZZA-Ansicht** siehst du vorher genau, was der Anzeiger zeichnen wird:

1. Klicke auf **Speichern**. Die ZZA-Ansicht zeigt immer den gespeicherten Stand
2. Setze über der Leinwand den Haken bei **ZZA-Ansicht**

Unter dem Bild steht dann „ZZA-Ansicht: zeigt den gespeicherten Stand, ohne Auswahl. Zum Bearbeiten ausschalten.“ Zum Weiterarbeiten nimmst du den Haken wieder heraus.

![Der Editor mit eingeschalteter ZZA-Ansicht: das Template mein-anzeiger so, wie es der Anzeiger zeichnet, darunter der Hinweis, dass die Ansicht den gespeicherten Stand zeigt](export-zza-ansicht.png)

Auf der Vorschauseite eines Templates geht das auch: Stell oben bei **Vorschau** von **PNG/GIF** auf **ZZA** um.

---

## Das Paket exportieren

1. Speichere das Template. Exportiert wird der **gespeicherte** Stand
2. Klicke oben rechts auf **Für ZZA exportieren**. Den Knopf gibt es auch auf der Vorschauseite unter dem Bild
3. Die App fragt, wo sie die Datei speichern soll. Wähle einen Ordner, zum Beispiel **Downloads**

Die Datei heißt wie das Template mit `-zza.zip` am Ende, zum Beispiel `mein-anzeiger-zza.zip`.

> **Hinweis:** Lass die Datei so, wie sie ist. Du brauchst sie **nicht zu entpacken**. Der Anzeiger nimmt nur die unveränderte ZIP-Datei an.

> **Hinweis:** Das Paket enthält das Template in einer Form, die nur der Anzeiger lesen kann. Zum Weitergeben an andere, die es bearbeiten möchten, nimmst du auf der Vorschauseite **Source herunterladen**.

{% comment %} OFFEN-39 (Fortsetzung): Ein exportiertes Template am Gerät installieren. Das Speichern-Fenster im App-Fenster ist laut Code der Dialog „Speichern unter“ mit dem Vorschlag <name>-zza.zip. {% endcomment %}

---

## Auf den Anzeiger spielen

Das Paket spielst du genauso auf den Anzeiger wie ein Template von gen.yuv.de: in der Weboberfläche des Anzeigers unter **Templates**, Abschnitt **Template installieren**. Danach weist du es in den Einstellungen eines Gleises zu. Die einzelnen Schritte mit Bildern stehen unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md#das-template-auf-den-anzeiger-spielen).

> **Tipp:** Hast du das Template geändert, exportiere es neu und installiere es noch einmal. Ein Template mit demselben Namen wird ersetzt, Gleise, die es zeigen, laden es von selbst neu.

---

## „nicht ZZA-kompatibel“

Nicht alles, was die Vorschau zeichnen kann, kann auch der Anzeiger. Dann exportiert die App kein Paket, sondern meldet **nicht ZZA-kompatibel** und nennt die Gründe:

- Im Editor erscheint nach **Für ZZA exportieren** ein Fenster mit der Meldung. **Schließen** schließt es
- In der **ZZA-Ansicht** steht die Meldung rot unter dem Bild
- Auf der Vorschauseite ist der Knopf **Für ZZA exportieren** grau. Fährst du mit der Maus darüber, zeigt er die Gründe

![Unter der ZZA-Ansicht steht rot: nicht ZZA-kompatibel: layers[4] (value): Zeichen U+20AC '€' in "€ &#123;&#123;zug1.abw \| trim \| round&#125;&#125;" liegt außerhalb von Latin-1](export-fehler.png)

Die Meldung ist technisch. Sie nennt die Ebene mit einer Nummer, zum Beispiel `layers[4]`, und die Eigenschaft in Klammern, hier `value`, also den Inhalt eines Textes. Häufige Gründe:

| Die Meldung enthält … | Bedeutung | Abhilfe |
|---|---|---|
| „liegt außerhalb von Latin-1“ | Ein fester Text enthält ein Zeichen, das der Anzeiger nicht kennt, zum Beispiel €, „ “, – oder … | Ersetze das Zeichen, zum Beispiel `"` statt „ “ und `-` statt – |
| „Template-Name … hat … Zeichen, das Gerät erlaubt höchstens 24 Zeichen“ | Der Name hat mehr als 24 Zeichen | Benenne das Template um, siehe [Der Editor im Detail](editor.md#das-template-umbenennen) |
| „Canvas ist … × …, das Gerät unterstützt nur 240 × 240“ | Das Template ist nicht für den 1,05"-Anzeiger gebaut | Nur Templates mit 240 × 240 Bildpunkten laufen auf dem Anzeiger |
| „Paket ist … Bytes groß, das Gerät fasst höchstens 3145728 Bytes“ | Das Paket ist größer als 3 MB | Verkleinere Bilder, lösche unbenutzte Dateien, verwende weniger Schriften und Schriftgrößen |
| „Bild … ist zu groß für das Gerät“ | Ein Bild hat zu viele Bildpunkte | Verkleinere das Bild in einem Bildprogramm, zum Beispiel auf 240 × 240, und lade es neu hoch |
| „Schrift … ist im Template nicht definiert“ | Ein Text verwendet eine Schrift, die nicht unter **Schriften** eingetragen ist, oft nach dem Löschen einer Schrift | Wähle beim Text eine eingetragene Schrift oder trage die Schrift wieder ein, siehe [Texte und Schriften](texte-und-schriften.md#schriften-ins-template-holen) |
| Muster (Regex) | Ein Muster im Filter **Muster (Regex)** ist zu groß oder ungültig | Vereinfache das Muster oder nimm eine der Vorgaben |

Hat das Template mehrere Probleme, stehen sie untereinander, jedes in einer eigenen Zeile mit „-“ davor.

> **Hinweis:** Zeichen, die erst mit den Zugdaten kommen, zum Beispiel ein Ziel mit einem Sonderzeichen, stören den Export nicht. Der Anzeiger zeichnet sie als Fragezeichen.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Im exportierten Paket fehlt die letzte Änderung | Exportiert wird der gespeicherte Stand. Klicke auf **Speichern** und exportiere noch einmal |
| Die ZZA-Ansicht zeigt die letzte Änderung nicht | Auch sie zeigt den gespeicherten Stand. Speichere zuerst |
| Der Export meldet „nicht ZZA-kompatibel“ | Lies die Gründe und behebe sie, siehe [„nicht ZZA-kompatibel“](#nicht-zza-kompatibel) |
| Der Knopf **Für ZZA exportieren** auf der Vorschauseite ist grau | Das Template ist nicht ZZA-kompatibel. Fahr mit der Maus über den Knopf, um die Gründe zu sehen |
| Der Anzeiger lehnt die Datei ab | Die Datei muss über **Für ZZA exportieren** entstanden sein und darf nicht entpackt und neu gepackt werden |
| Auf dem Anzeiger sieht das Template anders aus als in der Vorschau | Vergleiche mit der **ZZA-Ansicht**. Kleine Abweichungen an Schriftkanten sind normal |
