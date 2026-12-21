---
title: Bedingungen
layout: anleitung
parent: ZZA Template Generator
nav_order: 6
---

# Bedingungen

Mit einer **Bedingung** erscheinen Ebenen nur, wenn etwas zutrifft: das IC-Logo nur bei IC-Zügen, das Warnzeichen nur bei einem Hinweis, die Uhrzeit nur, wenn kein Hinweis da ist. Diese Seite zeigt Bedingungen mit mehreren Regeln, mehrere Fälle hintereinander und Werte, die sich je nach Bedingung ändern, zum Beispiel eine rote Schrift bei Verspätung.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## So funktioniert eine Bedingung

Eine Bedingung umschließt in der Liste der Ebenen eine oder mehrere Ebenen wie eine Klammer. Die Klammer beginnt mit **Wenn** und einer Regel, zum Beispiel „Zug 1 › Nr beginnt mit „IC““. Trifft die Regel mit den Angaben des Zuges zu, zeichnet der Anzeiger die Ebenen in der Klammer, sonst nicht.

Eine Klammer kann mehrere **Fälle** haben: **Wenn** …, **Sonst wenn** …, **Sonst**. Gezeichnet wird immer nur der **erste** Fall, der zutrifft. Er trägt in der Liste einen Haken. **Sonst** gilt, wenn keiner der Fälle darüber zutrifft.

![Die Liste der Ebenen des Templates ZZA Standard hell 1.05": eine Klammer mit dem Fall Wenn Hinweis und den Ebenen Hinweis: Text und Hinweis: Symbol, darunter der Fall Sonst Ohne Hinweis mit der blassen Ebene Uhrzeit](bedingungen-faelle.png){: style="max-width: 50%;" }

Im Bild zeigt das mitgelieferte Template entweder den Hinweis mit Warnzeichen oder, wenn es keinen Hinweis gibt, die Uhrzeit an derselben Stelle.

---

## Eine Bedingung anlegen

Es gibt zwei Wege:

- **Für vorhandene Ebenen:** Klicke mit der rechten Maustaste auf eine Ebene und wähle **In Bedingung setzen**. Die Ebene steht danach in einer neuen Klammer
- **Leer:** Klicke auf **+ Ebene** und **Bedingung**. Die neue Klammer ist leer. Zieh Ebenen in der Liste hinein oder wähle die Klammer aus und füge über **+ Ebene** neue hinzu

Eine neue Bedingung hat zuerst die Regel „Zug 1 › Hinweis ist nicht leer“. Diese änderst du wie im nächsten Abschnitt.

> **Tipp:** Ebenen ziehst du in der Liste mit der Maus in eine Klammer hinein oder aus ihr heraus.

---

## Die Regel einstellen

Klicke in der Liste auf die Kopfzeile des Falls, also auf die Zeile mit **Wenn**. Rechts stehen dann die Regeln:

![Rechts die Regeln eines Falls: Wenn alle Regeln zutreffen, die erste Regel Zug 1 › Verspätung ist größer als 0 mit dem Vermerk ist gerade 5, darunter die zweite Regel Zug 1 › Hinweis ist nicht leer, dann + Regel, Trifft mit den Testdaten zu und darunter die Bedingung als Ausdruck](bedingungen-regel.png){: style="max-width: 50%;" }

Eine Regel hat drei Teile:

1. **Das Feld**: das Kästchen links, zum Beispiel **Zug 1 › Nr**. Ein Klick darauf öffnet ein kleines Fenster. Mit **Feld ändern** wählst du eine andere Angabe, mit **+ Filter** formst du sie vorher um, genau wie bei einem [Platzhalter](platzhalter.md#filter-angaben-umformen)
2. **Der Vergleich**: die Auswahlliste in der Mitte
3. **Der Vergleichswert**: das Feld rechts. Mit **Enter** übernimmst du ihn

Unter der Regel steht, was das Feld mit den Testdaten gerade enthält, und darunter **Trifft mit den Testdaten zu** oder **Trifft mit den Testdaten nicht zu**.

Diese Vergleiche gibt es:

| Vergleich | Trifft zu, wenn … |
|---|---|
| **ist gleich** / **ist nicht gleich** | der Wert genau so lautet (oder nicht) |
| **ist leer** / **ist nicht leer** | nichts drinsteht (oder doch). Braucht keinen Vergleichswert |
| **beginnt mit** / **beginnt nicht mit** | der Wert so anfängt (oder nicht) |
| **endet mit** / **endet nicht mit** | der Wert so aufhört (oder nicht) |
| **enthält** / **enthält nicht** | der Text irgendwo darin vorkommt (oder nicht) |
| **ist größer als** / **ist höchstens** | der Wert als Zahl größer ist (oder höchstens so groß). **ist höchstens** trifft auch zu, wenn das Feld leer ist oder keine Zahl enthält |

> **Hinweis:** Groß- und Kleinschreibung zählen: „IC“ ist nicht „ic“. Soll beides passen, setze im Feld den Filter **Großbuchstaben** und vergleiche mit `IC`.

### Mehrere Regeln

Mit **+ Regel** kommt eine weitere Regel dazu, zunächst wieder „Zug 1 › Hinweis ist nicht leer“. Oben stellst du ein, ob **alle** Regeln zutreffen müssen oder ob **mindestens eine** genügt. Beispiel: die Verspätung nur, wenn sie größer als 0 ist **und** ein Hinweis da ist. Das **×** neben einer Regel entfernt sie.

### Für Fortgeschrittene: die Bedingung als Ausdruck

Unter den Regeln steht **Als Ausdruck** die Bedingung in der Schreibweise des Bauplans, zum Beispiel `startsWith(zug1.nr, 'IC')`. Du kannst sie dort auch ändern. Bedingungen, die der Baukasten nicht darstellen kann, zum Beispiel „alle“ und „mindestens eine“ gemischt, erscheinen nur hier.

---

## Mehrere Fälle: Wenn, Sonst wenn, Sonst

Oft gibt es für einen Platz mehrere Möglichkeiten. Beispiel: ein ICE-Logo bei ICE-Zügen, ein IC-Logo bei IC-Zügen und sonst die Zugnummer als Text.

1. Setze das ICE-Logo in eine Bedingung und stell die Regel auf **Zug 1 › Nr** **beginnt mit** `ICE`
2. Klicke mit der rechten Maustaste auf die Kopfzeile **Wenn** und wähle **Fall hinzufügen**. Darunter erscheint ein Fall **Sonst wenn**
3. Stell dessen Regel auf **Zug 1 › Nr** **beginnt mit** `IC` und zieh das IC-Logo hinein
4. Klicke noch einmal mit der rechten Maustaste auf eine Kopfzeile und wähle **„Sonst“ hinzufügen**. Zieh den Text mit der Zugnummer in den Fall **Sonst**

> **Wichtig:** Die Reihenfolge zählt. „ICE 583“ beginnt auch mit „IC“. Steht der IC-Fall oben, gewinnt er, und das ICE-Logo erscheint nie. Setze deshalb den genaueren Fall nach oben. Fälle verschiebst du mit **Fall nach oben** und **Fall nach unten** im Menü der rechten Maustaste.

Im selben Menü stehen außerdem **Fall duplizieren**, **Fall löschen** (mit seinen Ebenen), **Bedingung auflösen** (die Ebenen bleiben, die Bedingung fällt weg), **Ganze Bedingung duplizieren** und **Ganze Bedingung löschen**. Ist eine Klammer ausgewählt, steht an ihrem Fuß zusätzlich der Link **+ Fall**.

Eine einzelne Ebene holst du mit der rechten Maustaste und **Aus Bedingung lösen** wieder aus einer Klammer.

---

## Einen Fall bearbeiten, der gerade nicht zutrifft

Wählst du einen Fall oder eine Ebene darin aus, der mit den Testdaten gerade nicht gezeichnet würde, zeigt die Leinwand ihn trotzdem, damit du ihn bearbeiten kannst. Über der Leinwand steht dann ein Hinweis mit dem Knopf **Echte Ansicht**. Ein Klick darauf oder **Esc** zeigt wieder, was die Testdaten wirklich ergeben.

Zum Prüfen änderst du die [Testdaten](editor.md#testdaten), zum Beispiel die Zugnummer von `ICE 583` auf `IC 2024` oder `RE 50`. In der Liste siehst du sofort, welcher Fall den Haken trägt. Wie das Schritt für Schritt geht, zeigt [Dein erstes Template](erstes-template.md#ausprobieren).

---

## Werte, die von einer Bedingung abhängen

Manchmal soll sich nur eine Eigenschaft ändern, nicht die ganze Ebene. Beispiel: Das Ziel wird rot, wenn der Zug Verspätung hat. Dafür brauchst du die Ebene nicht zu verdoppeln.

1. Wähle die Text-Ebene aus
2. Klicke rechts neben **Farbe** auf das Gabel-Symbol. Aus dem Wert wird eine kleine Liste: **Wenn** mit einer Bedingung, einem Pfeil und einem Wert, darunter **Sonst** mit dem bisherigen Wert
3. Klicke auf die Bedingung und stell die Regel ein, hier **Zug 1 › Verspätung** **ist größer als** `0`
4. Stell rechts neben dem Pfeil die Farbe Rot ein

![Rechts bei Farbe die Liste je nach Bedingung: Wenn Zug 1 › Hinweis ist nicht leer, Pfeil und ein Farbfeld mit #1e1e1e, darunter Sonst mit #1e1e1e und der Link + Fall](bedingungen-gabel.png){: style="max-width: 50%;" }

Mit **+ Fall** kommen weitere Fälle dazu, zum Beispiel Gelb ab 5 Minuten und Rot ab 15 Minuten. Auch hier gewinnt der erste Fall, der zutrifft. Ein zweiter Klick auf das Gabel-Symbol macht wieder einen festen Wert daraus. Der Wert unter **Sonst** bleibt dabei.

Das Gabel-Symbol gibt es bei **Inhalt** und **Farbe** eines Textes, bei der **Farbe** eines Rechtecks und bei der **Drehung** eines Bildes (dort heißt es **Je nach Bedingung**).

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Eine Ebene bleibt sichtbar, obwohl die Bedingung nicht zutrifft | Die Klammer oder eine Ebene darin ist ausgewählt. Klicke auf **Echte Ansicht** über der Leinwand oder drücke **Esc** |
| Der falsche Fall wird gezeichnet | Ein Fall weiter oben trifft auch zu. Setze den genaueren Fall mit **Fall nach oben** nach oben |
| Die Regel trifft nie zu | Prüfe Groß- und Kleinschreibung und Leerzeichen im Vergleichswert. Unter der Regel steht, was das Feld gerade enthält |
| **ist größer als** trifft nicht zu, obwohl die Zahl größer ist | Das Feld enthält keine reine Zahl, zum Beispiel „ca. 5“. Forme es vorher mit einem Filter um, zum Beispiel **Muster (Regex)** mit **erste Zahl** |
| Rechts steht **Eigener Ausdruck** statt der Regeln | Die Bedingung lässt sich nicht als Baukasten zeigen. Ändere sie unter **Als Ausdruck** oder lösche sie und leg sie neu an |
