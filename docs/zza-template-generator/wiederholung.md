---
title: Wiederholung
layout: anleitung
parent: ZZA Template Generator
nav_order: 10
---

# Wiederholung: Listen auf der Anzeige

Mit einer **Wiederholung** zeichnet dein Template dieselben Ebenen mehrmals, einmal für jeden Eintrag einer Liste. So stehen zum Beispiel die Unterwegshalte untereinander, egal ob es zwei oder fünf sind. Du baust nur eine Zeile, den Rest erledigt die Wiederholung.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## So funktioniert es

Im Feld **Via** eines Zuges stehen alle Unterwegshalte in einem einzigen Text, zum Beispiel `Würzburg Hbf - Nürnberg Hbf`. Die Wiederholung zerschneidet diesen Text an jedem Bindestrich und zeichnet die Ebenen in ihr einmal für „Würzburg Hbf“ und einmal für „Nürnberg Hbf“.

In der Liste der Ebenen sieht eine Wiederholung aus wie eine Klammer, ähnlich wie eine [Bedingung](bedingungen.md). Alles, was in der Klammer liegt, wird wiederholt.

Damit nicht alle Einträge übereinanderliegen, muss jeder ein Stück weiter unten oder weiter rechts stehen. Dafür gibt es den Zähler **i**. Er ist beim ersten Eintrag `0`, beim zweiten `1`, beim dritten `2` und so weiter.

---

## Beispiel: die Halte untereinander

Am Ende stehen die Unterwegshalte des nächsten Zugs untereinander, auf beiden Displays.

### Vorbereiten

1. Lege ein neues Template an, zum Beispiel `meine-halte`, und wähle unter **Beginnen mit** den Eintrag **Leer**
2. Füge eine Schrift hinzu, zum Beispiel `Roboto-Bold.ttf`. Wie das geht, steht unter [Dein erstes Template](erstes-template.md#die-schriften-hinzufügen)

### Die Wiederholung anlegen

1. Klicke auf **+ Ebene** und dann auf **Wiederholung**. In der Liste erscheint eine leere Klammer. Rechts steht bei **Liste** schon **Zug 1 › Via**
2. Klicke in das Feld **Trennzeichen**. Darin steht ein Bindestrich. Ersetze ihn durch **Leerzeichen, Bindestrich, Leerzeichen** und drücke **Enter**
3. Trag bei **Variable** `halt` ein und drücke **Enter**. Das ist der Name, unter dem du gleich den einzelnen Halt einsetzt
4. Klappe **Erweitert** auf, trag bei **Höchstzahl** `5` ein und drücke **Enter**. Mehr Zeilen passen in diesem Beispiel nicht auf ein Display

> **Wichtig:** Die Leerzeichen um den Bindestrich sind kein Schmuck. Mit einem Bindestrich allein zerfällt auch „Kassel-Wilhelmshöhe“ in zwei Zeilen. Mit den Leerzeichen musst du die Halte im Feld **Via** deiner Züge auch so eintragen: `Kassel-Wilhelmshöhe - Göttingen`.

Die Zeile **Zerlegen** gibt es ab Version **v1.0.48-beta** der App. Lass sie hier auf **Trennzeichen** stehen. Was **Zeichenweise** bedeutet, steht [weiter unten](#zeichenweise-jedes-zeichen-einzeln).

![Die Eigenschaften der Wiederholung: Liste mit dem Kästchen Zug 1 › Via, Zerlegen auf Trennzeichen, Trennzeichen Leerzeichen Bindestrich Leerzeichen, Variable halt und unter Erweitert die Höchstzahl 5](wiederholung-eigenschaften.png){: style="max-width: 50%;" }

### Der Text für einen Halt

1. Die Wiederholung ist noch ausgewählt. Klicke auf **+ Ebene** und dann auf **Text**. Der neue Text landet in der Klammer
2. Stell bei **Farbe** `FFFFFF` ein (Weiß) und drücke **Enter**. Ohne diesen Schritt kann der Text schwarz auf schwarzem Grund stehen, dann siehst du nur seinen Rahmen
3. Lösche im Feld **Inhalt** das Wort „Text“
4. Klicke auf **+ Platzhalter** und wähle ganz oben unter **Variablen** den Eintrag **halt**

Auf der Leinwand liegen jetzt „Würzburg Hbf“ und „Nürnberg Hbf“ übereinander. Das ist an dieser Stelle richtig, denn beide haben noch dieselbe Position.

### Jeden Halt eine Zeile tiefer

1. Trag bei **Position** im Feld **X** `10` ein und drücke **Enter**
2. Klicke rechts im Feld **Y** auf das kleine **fx**. Damit rechnet der Editor die Position aus, statt eine feste Zahl zu nehmen
3. Lösche den Inhalt des Feldes, tippe `24 + i * 22` und drücke **Enter**

Die Halte stehen jetzt untereinander. Die Rechnung bedeutet: Der erste Halt sitzt bei 24 Bildpunkten, jeder weitere 22 Bildpunkte tiefer. Das Sternchen `*` heißt „mal“.

| Halt | i | Rechnung | Y |
|---|---|---|---|
| der erste | `0` | 24 + 0 × 22 | 24 |
| der zweite | `1` | 24 + 1 × 22 | 46 |
| der dritte | `2` | 24 + 2 × 22 | 68 |

### Das zweite Display

1. Klicke auf die graue Fläche neben dem Bild. Jetzt ist keine Ebene mehr ausgewählt
2. Klicke auf **+ Ebene** und dann auf **Spiegeln / Kopieren**. Die Halte erscheinen auch in der unteren Hälfte
3. Klicke auf **Speichern**

![Der Editor mit dem fertigen Beispiel: Kassel-Wilhelmshöhe, Göttingen und Hannover Hbf stehen untereinander auf beiden Displays, links liegt der Text halt in der Klammer der Wiederholung](wiederholung-halte.png)

### Ausprobieren

Ändere rechts im Reiter **Testdaten** bei `zug1` den Text hinter `"via"` auf `Kassel-Wilhelmshöhe - Göttingen - Hannover Hbf`. Es erscheinen drei Zeilen, und Kassel-Wilhelmshöhe bleibt ganz. In der Liste der Ebenen steht hinter der Wiederholung, wie oft sie gerade zeichnet, hier **3 ×**. Ist das Feld leer, zeichnet die Wiederholung nichts.

> **Tipp:** Für Halte nebeneinander rechnest du statt mit **Y** mit **X**, zum Beispiel `10 + i * 80`. Der Abstand ist dabei immer gleich, lange Namen können also in den nächsten Halt ragen.

---

## Die Einstellungen im Überblick

| Einstellung | Bedeutung |
|---|---|
| **Liste** | Der Text, der zerlegt wird, meistens ein Platzhalter wie **Zug 1 › Via** |
| **Zerlegen** | **Trennzeichen**: an jedem Trennzeichen schneiden. **Zeichenweise**: jedes Zeichen einzeln. Ab Version **v1.0.48-beta** der App |
| **Trennzeichen** | Das Zeichen oder die Zeichen zwischen zwei Einträgen |
| **Variable** | Der Name des Platzhalters für den einzelnen Eintrag. Erlaubt sind Buchstaben, Ziffern und der Unterstrich `_` |
| **Höchstzahl** (unter **Erweitert**) | So viele Einträge werden höchstens gezeichnet, der Rest entfällt. Ohne Angabe sind es 20 |

In einer Wiederholung können mehrere Ebenen liegen, zum Beispiel vor jedem Halt ein kleiner Punkt als Bild. Gib jeder davon eine Position mit **i**. Eine Wiederholung in einer anderen Wiederholung geht nicht.

### Den Zähler i auch im Text verwenden

Ab Version **v1.0.48-beta** der App gilt **i** nicht nur in Positionen, sondern auch in Texten, Farben und Bedingungen. So nummerierst du die Halte durch:

1. Wähle den Text in der Wiederholung aus und klicke im Feld **Inhalt** ganz nach vorn
2. Klicke auf **+ Platzhalter** und wähle unter **Variablen** den Eintrag **i**
3. Klicke auf das neue Kästchen **i**, dann auf **+ Filter**, und wähle **plus**. Der Wert `1` steht schon da

Vor dem ersten Halt steht jetzt eine 1, vor dem zweiten eine 2. Ohne den Filter würde die Zählung mit 0 beginnen. Tippe zwischen die beiden Kästchen noch einen Punkt und ein Leerzeichen.

> **Wichtig:** Auf dem Anzeiger braucht das die Firmware **3.3.23-beta** oder neuer.

---

## Zeichenweise: jedes Zeichen einzeln

Mit **Zeichenweise** schneidet die Wiederholung den Text nicht an einem Trennzeichen, sondern nimmt jedes Zeichen für sich, auch Leerzeichen. Das brauchst du vor allem für die **Wagenreihung**: Dort steht jeder Buchstabe für einen Wagen.

> **Wichtig:** Für **Zeichenweise** brauchst du die App ab Version **v1.0.48-beta** und auf dem Anzeiger die Firmware **3.3.23-beta** oder neuer. Ältere Firmware zeigt solche Templates falsch an.

### Wie die Wagenreihung im Template ankommt

Der Platzhalter **Zug 1 › Reihung** enthält bis zu vier Zeilen, getrennt durch einen senkrechten Strich `|`, zum Beispiel `abbbc|A B C|11111|12345`:

1. die Wagentypen, ein Buchstabe je Wagen
2. die Abschnitte
3. die Zehnerstellen der Wagennummern
4. die Einerstellen

Welcher Buchstabe welcher Wagen ist, zeigt das Bild unter [Wagenreihung darstellen](../zugzielanzeiger/wagenreihung.md#die-symbole). Die geschweiften Klammern und die `1` am Anfang, die du aus dem Feld **Hinweis** kennst, gehören hier nicht dazu.

### Die Wagen zeichnen

So entsteht eine einfache Wagenreihung, hier mit den drei Wagentypen `a`, `b` und `c`. Du brauchst für jeden Wagentyp ein kleines Bild, 16 × 16 Bildpunkte groß. Im Beispiel heißen sie `wagen-a.png`, `wagen-b.png` und `wagen-c.png`.

1. Lade die Bilder im Reiter **Dateien** hoch
2. Trag in den **Testdaten** bei `zug1` hinter `"reihung"` zum Beispiel `abbbc` ein
3. Lege mit **+ Ebene** eine **Wiederholung** an. Klicke bei **Liste** auf das Kästchen **Zug 1 › Via**, dann auf **Feld ändern**, und wähle **Reihung**
4. Klicke noch einmal auf das Kästchen, das jetzt **Zug 1 › Reihung** heißt, dann auf **+ Filter**, wähle **Text davor** und trag bei **vor** einen senkrechten Strich `|` ein. So bleibt nur die erste Zeile mit den Wagentypen übrig
5. Stell **Zerlegen** auf **Zeichenweise** und trag bei **Variable** `wagen` ein
6. Füge mit **+ Ebene** und **Bild** das Bild `wagen-b.png` ein. Klicke bei **X** auf **fx** und trag `10 + i * 16` ein. Jeder Wagen steht damit 16 Bildpunkte weiter rechts
7. Klicke mit der rechten Maustaste auf das Bild und wähle **In Bedingung setzen**. Stell die Regel auf **wagen** **ist gleich** `b`. Das Feld **wagen** findest du über **Feld ändern** ganz oben unter **Variablen**
8. Klicke mit der rechten Maustaste auf die Kopfzeile **Wenn** und wähle **Fall hinzufügen**. Stell seine Regel auf **wagen** **ist gleich** `a` und füge in diesen Fall das Bild `wagen-a.png` ein, wieder mit `10 + i * 16` bei **X**
9. Wiederhole den letzten Schritt für `c`

> **Tipp:** Die Tastenkombination für den senkrechten Strich `|` ist unter Windows **AltGr + <**, am Mac **⌥ + 7**.

> **Hinweis:** Rechts bei der Regel prüft der Editor nur das **erste** Zeichen. Dort kann also „Trifft mit den Testdaten nicht zu“ stehen, obwohl weiter hinten passende Wagen gezeichnet werden. Verlass dich hier auf die Leinwand.

![Der Editor mit der Wagenreihung: links die Wiederholung mit den drei Fällen für die Wagen b, a und c, auf der Leinwand ein Zug aus fünf Wagen, rechts ist Zeichenweise gewählt und als Variable wagen eingetragen](wiederholung-zeichenweise.png)

Für Abschnitte und Wagennummern gibt es den Filter **Zeichen an Stelle**: Mit `i` als Stelle holt er aus einer anderen Zeile genau das Zeichen, das zum gerade gezeichneten Wagen gehört. Siehe [Platzhalter und Textumformungen](platzhalter.md#die-filter-im-überblick).

### Zum Nachschauen: DB V4 5X2

Das Template **DB V4 5X2** von [gen.yuv.de](https://gen.yuv.de) zeichnet die komplette Wagenreihung mit allen Wagentypen, Abschnitten und Wagennummern. Hol es über **Source herunterladen** in die App, siehe [Weitere Templates von gen.yuv.de holen](einstieg.md#weitere-templates-von-genyuvde-holen), und öffne es mit **Bearbeiten**. In seinem Ordner liegen auch die Bilder für alle Wagentypen. Ist auf der Leinwand keine Reihung zu sehen, trag in den **Testdaten** bei `zug1` hinter `"reihung"` eine ein, zum Beispiel `abbbc|A B C`.

> **Tipp:** Möchtest du nur Farben oder Schriften ändern, wandle dieses Template ab, statt die Wagenreihung selbst nachzubauen. Oder lass sie dir von einer KI bauen, siehe [Templates mit KI bauen](ki-assistent.md#mit-der-ki-arbeiten).

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Alle Einträge liegen übereinander | Die Position enthält kein **i**. Klicke bei **Y** (oder **X**) auf **fx** und trag eine Rechnung wie `24 + i * 22` ein |
| Ein Name mit Bindestrich wird zerschnitten | Trag bei **Trennzeichen** Leerzeichen, Bindestrich, Leerzeichen ein |
| Alle Halte stehen in einer einzigen Zeile | Das Trennzeichen kommt im Text nicht vor. Vergleiche es mit dem, was im Feld **Via** steht, auch die Leerzeichen |
| Es fehlen Einträge am Ende | Die **Höchstzahl** ist zu klein. Ohne Angabe sind es 20 |
| Unter **+ Platzhalter** fehlt die Gruppe **Variablen** | Die Ebene liegt nicht in der Wiederholung. Ziehe sie in der Liste in die Klammer |
| Bei vielen Wagen steht unter der Leinwand „Das Bild lässt sich gerade nicht zeichnen“ und dahinter „total layer count exceeds maximum 256“ | Ein Bild darf höchstens 256 Ebenen zeichnen. Jeder geprüfte Fall zählt mit, und zwar für jeden Wagen. Verringere die **Höchstzahl** oder die Zahl der Fälle. **DB V4 5X2** fasst die Fälle dafür in Gruppen zusammen |
| Der Anzeiger zeigt die Wagenreihung falsch an, die Vorschau aber richtig | Die Firmware ist älter als **3.3.23-beta**. Aktualisiere den Controller, siehe [Controller aktualisieren](../allgemein/controller-aktualisieren-wlan.md) |
