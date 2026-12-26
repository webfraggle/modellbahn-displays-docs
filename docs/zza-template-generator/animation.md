---
title: Animation
layout: anleitung
parent: ZZA Template Generator
nav_order: 10
---

# Animation

Ein Template muss kein Standbild sein. Es kann blinken, zwischen zwei Seiten wechseln, einen langen Hinweis als Laufschrift zeigen oder eine Uhr mit laufendem Sekundenzeiger. Diese Seite zeigt, wie Animationen im ZZA Template Generator funktionieren und wie du die häufigsten baust.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## So funktioniert eine Animation

Eine Animation besteht aus mehreren Bildern hintereinander, wie ein Daumenkino. Jedes dieser Bilder heißt **Frame**. Der Anzeiger zeigt einen Frame nach dem anderen und fängt danach wieder von vorn an.

Zwei Zahlen bestimmen eine Animation:

- **Frames**: wie viele Bilder es gibt, 2 bis 500
- **Dauer je Frame**: wie lange jedes Bild steht, 0,02 bis 10 Sekunden

Ein Durchlauf darf höchstens 120 Sekunden dauern. Ein Template hat immer nur **eine** Animation mit einem Takt. Was sich bewegt, bestimmst du an den Ebenen: Sie erscheinen nur in bestimmten Frames, laufen als Laufschrift durch oder drehen sich mit der Uhr.

---

## Die Animation einschalten

1. Klicke über der Liste auf **Template**
2. Wähle rechts im Abschnitt **Animation** eine Vorgabe:

| Vorgabe | Frames | Dauer je Frame | Wofür |
|---|---|---|---|
| **Keine** | | | ein Standbild |
| **Uhr** | 60 | 1 s | laufende Uhrzeiger und Sekunden |
| **Blinken** | 6 | 0,5 s | etwas blinkt |
| **Seitenwechsel** | 2 | 4 s | zwei Seiten im Wechsel |
| **Laufschrift** | 125 | 0,08 s | ein Text läuft durch |
| **Eigene** | | | eigene Werte |

Darunter stehen die Felder **Frames**, **Dauer je Frame** und **Endlosschleife**. Bei **Endlosschleife** wählst du, ob die Animation **von vorn** beginnt oder am Ende **stehen bleiben** soll. Rechts neben der Überschrift **Animation** steht, wie lange ein Durchlauf dauert.

![Rechts im Abschnitt Animation ist Blinken gewählt, darunter Frames 6, Dauer je Frame 0,5 s und Endlosschleife von vorn; unter der Leinwand die Zeitleiste mit den Knöpfen zurück, Abspielen und vor, der Anzeige Frame 1 / 6 · je 0,5 s und sechs Kästchen](animation-einstellungen.png)

---

## Die Zeitleiste

Bei eingeschalteter Animation erscheint unter der Leinwand die **Zeitleiste**:

- Die Kästchen **1**, **2**, **3** … sind die Frames. Ein Klick zeigt diesen Frame auf der Leinwand
- Mit den Pfeilen links gehst du einen Frame zurück oder vor
- Der Knopf mit dem Dreieck (**Abspielen**) lässt die Animation laufen, ein zweiter Klick hält sie an
- Daneben steht, welcher Frame gerade zu sehen ist, zum Beispiel „Frame 1 / 6 · je 0,5 s“

Ist eine Ebene ausgewählt, die nur in bestimmten Frames erscheint, markiert die Zeitleiste diese Frames.

---

## Blinken

Beispiel: Das Warnzeichen soll blinken.

1. Schalte die Animation **Blinken** ein (6 Frames, je 0,5 s)
2. Setze das Warnzeichen in eine eigene Bedingung: rechte Maustaste auf die Ebene, **In Bedingung setzen**. Das geht auch, wenn es schon in einer Bedingung liegt. Dann steckt die neue Bedingung in der alten
3. Klicke in der Liste auf die Kopfzeile **Wenn** der Bedingung
4. Klicke rechts auf **+ In Frames**. Es erscheint eine Reihe mit den Kästchen **1** bis **6**
5. Zuerst ist nur Kästchen **1** blau. Klicke die weiteren Frames an, in denen das Warnzeichen zu sehen sein soll, hier **3** und **5**. Ein blaues Kästchen bedeutet sichtbar, ein zweiter Klick nimmt es wieder heraus. Darunter steht dann „Sichtbar in 3 von 6 Frames“

![Rechts die Regeln einer Bedingung: die Regel Zug 1 › Hinweis ist nicht leer und darunter die Regel In Frames mit sechs Kästchen, von denen 1, 3 und 5 blau sind, darunter Sichtbar in 3 von 6 Frames](animation-in-frames.png){: style="max-width: 50%;" }

Oben steht jetzt **Wenn alle Regeln zutreffen**: Das Warnzeichen erscheint nur noch, wenn ein Hinweis da ist **und** einer der gewählten Frames läuft: eine halbe Sekunde an, eine halbe Sekunde aus. Mit **Abspielen** in der Zeitleiste siehst du es blinken.

> **Wichtig:** Nimm für das Blinken keine Bedingung, die einen Fall **Sonst** hat, so wie die Bedingung für den Hinweis in [Dein erstes Template](erstes-template.md). In den Frames, in denen der Fall **Wenn** nicht gilt, wird dann der Fall **Sonst** gezeichnet. Statt zu blinken, wechseln Warnzeichen und Hinweis dann mit dem ab, was unter **Sonst** steht, zum Beispiel mit der Uhrzeit. Eine eigene Bedingung nur für das Warnzeichen hat keinen Fall **Sonst**.

> **Hinweis:** **+ In Frames** gibt es nur, wenn das Template eine Animation mit höchstens 24 Frames hat. Bei der Laufschrift (125 Frames) fehlt es.

---

## Seitenwechsel

Beispiel: Abwechselnd vier Sekunden das Ziel und vier Sekunden der Hinweis an derselben Stelle.

1. Schalte die Animation **Seitenwechsel** ein (2 Frames, je 4 s)
2. Lege mit **+ Ebene** und **Bedingung** eine leere Klammer an
3. Klicke auf ihre Kopfzeile **Wenn** und dann rechts auf **+ In Frames**. Lass nur Kästchen **1** blau. Entferne die vorgeschlagene Regel „Zug 1 › Hinweis ist nicht leer“ mit dem **×** daneben
4. Klicke mit der rechten Maustaste auf die Kopfzeile und wähle **„Sonst“ hinzufügen**
5. Ziehe die Ebenen der ersten Seite (hier den Text mit dem Ziel) in den Fall **Wenn**, die der zweiten Seite (den Text mit dem Hinweis) in den Fall **Sonst**

In Frame 1 erscheint jetzt das Ziel, in Frame 2 der Hinweis. Auf jeder Seite können beliebig viele Ebenen liegen.

---

## Laufschrift

Ein langer Hinweis oder die Via-Stationen passen selten in eine Zeile. Als Laufschrift läuft der Text von rechts nach links durch sein Feld.

1. Wähle die Text-Ebene aus
2. Gib ihr im Abschnitt **Textbox** eine Breite bei **B**. Das ist das Fenster, durch das der Text läuft
3. Klappe den Abschnitt **Animation** auf und schalte **Laufschrift** ein
4. Fehlt dem Template noch die Animation, zeigt der Editor eine Warnung mit dem Knopf **Animation einschalten**. Klicke darauf. Ist die Animation zu langsam für eine flüssige Laufschrift, bietet er **Takt auf 0,08 s stellen** an

![Rechts der Abschnitt Animation eines Textes: Laufschrift an, darunter die Felder Tempo, Trenner und Abstand, die Warnung, dass eine Laufschrift eine Animation braucht, mit dem Knopf Animation einschalten, und der Hinweis, dass der Text nur läuft, wenn er breiter ist als die Textbox](animation-laufschrift.png){: style="max-width: 50%;" }

Darunter stellst du ein:

- **Tempo**: wie schnell der Text läuft, in Bildpunkten je Sekunde
- **Trenner**: was zwischen dem Ende und dem neuen Anfang des Textes steht, zum Beispiel ` +++ `
- **Abstand**: zusätzlicher Platz in Bildpunkten zwischen Ende und Anfang

> **Hinweis:** Der Text läuft nur, wenn er breiter ist als die Textbox. Ein kurzer Hinweis, der hineinpasst, steht still. So läuft bei echten Anzeigern auch nur, was zu lang ist.

> **Hinweis:** Die Laufschrift braucht auf dem Anzeiger die Firmware **3.3.21-beta** oder neuer. Ältere Firmware zeigt den Text stehend. Wie du den Controller aktualisierst, steht unter [Controller aktualisieren](../allgemein/controller-aktualisieren-wlan.md).

---

## Laufende Uhr

Uhrzeit und Uhrzeiger laufen in einer Animation von selbst mit: In jedem Frame ist die Zeit um die **Dauer je Frame** weiter. Mit der Animation **Uhr** (60 Frames, je 1 s) läuft ein Sekundenzeiger einmal im Kreis, danach beginnt die Animation von vorn, ohne zu springen. Wie du Zeiger einsetzt, steht unter [Bilder, Formen und Drehung](bilder-formen-drehung.md#uhrzeiger).

---

## Langsames und Schnelles mischen

Ein Template hat nur einen Takt. Soll etwas schnell laufen (Laufschrift) und etwas anderes langsam wechseln (Seitenwechsel), wählst du den schnellen Takt. Das langsame Wechseln geht dann nicht mehr mit **+ In Frames**, sondern nur mit einer Formel. Das ist etwas für Fortgeschrittene: Der Bauplan zählt die Frames im Platzhalter **Frame-Nummer (ab 0)** der Gruppe **Animation**, und eine Bedingung wie „Frame-Nummer geteilt durch 6, gerundet, Rest 2 ist gleich 0“ schaltet etwa alle halbe Sekunde um.

> **Tipp:** Die Templates **Demo Laufschrift DB** und **Weihnachts-Countdown 1.05"** auf [gen.yuv.de](https://gen.yuv.de) zeigen, wie schnelle und langsame Bewegungen zusammengehen.

---

## Was du auf dem Anzeiger beachten musst

- Zeigen beide Gleise eines Anzeigers gleichzeitig eine Animation, spielt der Anzeiger sie langsamer ab als die Vorschau
- Bei einer langen Laufschrift zeigt der Anzeiger beim Zugwechsel mit älterer Firmware bis zu 25 Sekunden lang noch das alte Bild. Ab Firmware **3.3.23-beta** erscheint das neue Bild sofort
- Faltblatt-Templates, bei denen die Klappen durchblättern, laufen anders: Sie klappen einmal auf das neue Ziel und bleiben stehen. Sie lassen sich im Editor ansehen, die Animation selbst siehst du auf der Vorschauseite als GIF

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Unter der Leinwand fehlt die Zeitleiste | Das Template hat keine Animation. Wähle unter **Template** → **Animation** eine Vorgabe |
| **+ In Frames** fehlt | Das Template hat keine Animation oder mehr als 24 Frames |
| Die Laufschrift steht still | Der Text ist schmaler als seine Textbox, die Textbox hat keine Breite, oder dem Template fehlt die Animation |
| Die Laufschrift läuft in der Vorschau, steht aber auf dem Anzeiger still | Die Firmware ist älter als **3.3.21-beta**, oder das Paket ist älter. Aktualisiere den Controller, exportiere das Template neu und installiere es noch einmal |
| Die Laufschrift ruckelt | Der Takt ist zu langsam. Klicke auf **Takt auf 0,08 s stellen** |
| Eine Ebene blinkt nicht | Prüfe in der Bedingung, ob nicht alle Kästchen bei **In Frames** blau sind, und ob die übrige Regel mit den Testdaten zutrifft |
| **Dauer je Frame** meldet „Ein Durchlauf darf höchstens 120 s dauern“ | Verringere **Frames** oder **Dauer je Frame** |
