---
title: Dein erstes Template
layout: anleitung
parent: ZZA Template Generator
nav_order: 2
---

# Dein erstes Template

Auf dieser Seite erstellst du dein erstes Template neu, von einer leeren Leinwand bis zum Paket für den Anzeiger, ganz ohne Programmieren. Am Ende zeigt es links die Gleisnummer in einem grauen Feld und rechts auf einer weißen Tafel den nächsten Zug mit Zeit, Ziel, Zugnummer und Unterwegshalten. Eine Verspätung erscheint rot, aber nur, wenn es eine gibt. Oben steht der Hinweis mit Warnzeichen oder, ohne Hinweis, die Uhrzeit. Unten folgen die beiden nächsten Züge.

![Das fertige Template: oben und unten je ein Display mit der Gleisnummer 6 im dunkelgrauen Feld, daneben auf Weiß das Warnzeichen mit Ohne Bordrestaurant, die Zugnummer ICE 583, die Zeit 10:46 mit +5 in Rot, das Ziel München Hbf, die Unterwegshalte Würzburg Hbf - Nürnberg Hbf und darunter die Folgezüge 10:58 Hamburg-Altona und 11:04 Frankfurt(M) Hbf](erstes-template-ergebnis.png){: style="max-width: 40%;" }

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Was du brauchst

- einen Zugzielanzeiger mit **1,05"-Displays** und Firmware ab **3.3.x**. Mehr dazu unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md)
- die App **ZZA Template Generator** auf deinem Computer. Wo es sie gibt und wie du sie startest, steht unter [Einstieg: die App herunterladen und starten](einstieg.md)
- zwei **Schriftdateien** und ein **Warnzeichen**. Alles liegt im Ordner des mitgelieferten Templates, also in `templates/zza-default-105-v1` neben der App:
  - `Roboto-Bold.ttf`, eine fette Schrift für die großen Texte
  - `RobotoCondensed-Regular.ttf`, eine schmale Schrift für die kleinen Texte
  - `achtung.png`, das gelbe Warnzeichen

> **Tipp:** Andere Schriften gibt es zum Beispiel kostenlos bei [Google Fonts](https://fonts.google.com). Sie brauchen die Endung `.ttf` oder `.otf`.

> **Hinweis:** Das Bild eines Templates ist 240 × 240 Bildpunkte groß. Die obere Hälfte (240 × 120) ist das eine Display deines Anzeigers, die untere Hälfte das andere. Du baust nur die obere Hälfte, die untere entsteht am Schluss mit einem Handgriff.

Für jede Ebene trägst du in dieser Anleitung genaue Zahlen für Position und Größe ein. So sieht dein Template am Ende genau so aus wie im Bild. Du kannst Ebenen auf der Leinwand auch mit der Maus ziehen, die Zahlen rechts ändern sich dann mit.

---

## Ein leeres Template anlegen

1. Starte die App. Sie zeigt die Galerie mit allen vorhandenen Templates
2. Klicke oben rechts auf **+ Neues Template**
3. Gib einen Namen ein, zum Beispiel `mein-anzeiger`. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche, höchstens 24 Zeichen. Unter diesem Namen erscheint das Template später auf dem Anzeiger
4. Wähle unter **Beginnen mit** den Eintrag **Leer**
5. Klicke auf **Anlegen**

![Das Fenster Name des neuen Templates: im Eingabefeld steht mein-anzeiger, darunter Beginnen mit und die beiden Möglichkeiten Beispiel und Leer, Leer ist ausgewählt; unten die Knöpfe Anlegen und Abbrechen](erstes-template-neues-template.png){: style="max-width: 70%;" }

> **Hinweis:** **Beispiel** ist vorausgewählt. Damit beginnt dein Template als Kopie des mitgelieferten Templates **ZZA Standard hell 1.05"**, mit allen Ebenen und Schriften. Das ist praktisch, wenn du nur etwas abwandeln möchtest. Für diese Anleitung nimmst du **Leer**, damit du jeden Schritt selbst machst.

Der Editor öffnet sich. Die Leinwand in der Mitte ist schwarz, links steht „Noch keine Ebene“. Den Ordner `mein-anzeiger` hat die App im Ordner `templates` angelegt.

---

## Der Editor im Überblick

![Der Editor mit dem leeren Template: links die leere Liste der Ebenen mit dem Hinweis Noch keine Ebene, in der Mitte die schwarze Leinwand, rechts die Einstellungen des Templates mit dem Abschnitt Schriften](erstes-template-leer.png)

Der Editor hat drei Bereiche:

- **Links** steht die Liste der **Ebenen**. Eine Ebene ist ein Teil deines Bildes: eine Farbfläche, ein Text oder ein Bild. Darüber stehen die Knöpfe **+ Ebene** und **Template**
- **In der Mitte** liegt die **Leinwand**. Sie zeigt dein Bild so, wie es später auf dem Anzeiger aussieht. Mit **1×** bis **4×** darüber stellst du die Vergrößerung ein
- **Rechts** stehen die **Eigenschaften** der Ebene, die du gerade ausgewählt hast, zum Beispiel Farbe, Position und Größe. Ist keine Ebene ausgewählt, stehen dort die Einstellungen des ganzen Templates, wie im Bild

Die Leinwand zeichnet dein Template mit Beispielzügen, den **Testdaten**. Das neue Template bringt drei Züge mit: ICE 583 nach München Hbf um 10:46 mit 5 Minuten Verspätung und dem Hinweis „Ohne Bordrestaurant“, danach ICE 578 nach Hamburg-Altona und RE 50 nach Frankfurt(M) Hbf.

> **Tipp:** Geht etwas daneben, nimmt **Strg+Z** (am Mac **⌘Z**) den letzten Schritt zurück. Eine Ebene löschst du, indem du sie in der Liste anklickst und **Entf** drückst (am Mac die Löschtaste).

---

## Gleis-Feld und Tafel

Zuerst kommen zwei Farbflächen: links das dunkelgraue Feld für das Gleis, rechts die weiße Tafel für die Züge.

1. Klicke auf **+ Ebene** und dann auf **Rechteck**. Auf der Leinwand erscheint ein weißes Rechteck
2. Rechts bei **Farbe** steht `#FFFFFF`, das ist Weiß. Klicke in dieses Feld, lösche den Inhalt, tippe `3c3c3c` ein und drücke **Enter**. Das Rechteck wird dunkelgrau
3. Trag darunter bei **Position** ein: **X** `0` und **Y** `0`. Drücke nach jeder Zahl **Enter**
4. Trag bei **Größe** ein: **B** (Breite) `46` und **H** (Höhe) `120`

Jetzt die Tafel:

1. Klicke noch einmal auf **+ Ebene** und **Rechteck**. Weiß ist schon eingestellt
2. Trag ein: **X** `46`, **Y** `0`, **B** `194`, **H** `120`

![Links in der Liste zwei Ebenen Rechteck; auf der Leinwand oben links das dunkelgraue Feld und daneben die weiße Tafel, die untere Hälfte ist noch schwarz; rechts die Eigenschaften des ausgewählten Rechtecks mit Farbe, Position und Größe](erstes-template-rechtecke.png)

> **Hinweis:** **X** ist der Abstand von links, **Y** der Abstand von oben, beides in Bildpunkten. Ein Farbwert besteht aus sechs Zeichen, zum Beispiel `3c3c3c` für Dunkelgrau. Das Zeichen `#` davor kannst du weglassen, der Editor ergänzt es.

---

## Die Schriften hinzufügen

Ohne Schrift kann der Editor keinen Text zeichnen. Eine Schrift kommt in zwei Schritten ins Template: Du lädst die Datei hoch und trägst sie dann unter einem kurzen Namen ein.

**Hochladen:**

1. Klicke links oben auf den Reiter **Dateien**
2. Klicke auf **Hochladen …** und wähle `Roboto-Bold.ttf` aus dem Ordner `templates/zza-default-105-v1`
3. Klicke noch einmal auf **Hochladen …** und wähle `RobotoCondensed-Regular.ttf`
4. Klicke auf den Reiter **Ebenen**, um zur Liste zurückzukehren

> **Tipp:** Später geht es auch ohne den Umweg über den Reiter **Dateien**: Im Abschnitt **Schriften** steht neben **Datei** der Link **Hochladen …**.

**Eintragen:**

1. Klicke über der Liste auf **Template**. Rechts erscheint unten der Abschnitt **Schriften**. Bei **Datei** steht schon `Roboto-Bold.ttf`
2. Klicke in das Feld **Name**. Der Vorschlag `roboto_bold` ist dann markiert. Tippe einfach `bold`, das ersetzt den Vorschlag
3. Klicke auf **Hinzufügen**
4. Klicke auf **+ Schrift**, wähle bei **Datei** die Datei `RobotoCondensed-Regular.ttf`, klicke in **Name** und tippe `cond`
5. Klicke auf **Hinzufügen**

![Rechts der Abschnitt Schriften: oben die eingetragene Schrift bold mit der Datei Roboto-Bold.ttf, darunter das Formular mit Datei RobotoCondensed-Regular.ttf, Name cond und den Knöpfen Hinzufügen und Abbrechen](erstes-template-schriften.png)

Unter diesen Namen, `bold` und `cond`, stehen die Schriften jetzt bei jedem Text zur Auswahl.

---

## Die Gleisnummer

1. Klicke auf **+ Ebene** und dann auf **Text**. Auf der Leinwand erscheint das Wort „Text“
2. Klicke rechts in das Feld **Inhalt** hinter das Wort „Text“ und lösche es mit der Rücktaste
3. Klicke darunter auf **+ Platzhalter** und wähle **Gleis**. Rechts neben **ergibt** steht jetzt `6`
4. Stell die Größe ein: In der Zeile **Schrift** steht neben dem Zeichen **⌀** ein Zahlenfeld. Tippe `34` ein und drücke **Enter**
5. Tippe bei **Farbe** `FFFFFF` ein (Weiß) und drücke **Enter**
6. Trag die Position ein: **X** `23`, **Y** `72`
7. Klicke bei **Ausrichtung** auf das mittlere Symbol (zentriert)

![Die weiße Gleisnummer 6 steht mitten im dunkelgrauen Feld; rechts die Eigenschaften des Textes mit dem Platzhalter Gleis, Schrift bold, Größe 34, Farbe FFFFFF, Position 23 und 72, Ausrichtung zentriert und bei Text sitzt Grundlinie](erstes-template-gleis.png)

Ein **Platzhalter** steht für eine Angabe deines Zuges. Auf dem Anzeiger setzt das Template an seiner Stelle die Gleisnummer ein, die du für das Gleis eingestellt hast.

Weiter unten steht bei **Text sitzt** schon **Grundlinie**. Das heißt: **Y** ist die Linie, auf der die Ziffern stehen. Bei zentrierter Ausrichtung ist **X** die Mitte des Textes. So bleibt die Gleisnummer mittig, egal ob sie „6“ oder „12“ heißt.

---

## Zeit, Ziel, Zugnummer und Via

### Die Abfahrtszeit

1. Klicke auf **+ Ebene** und **Text** und lösche wieder das Wort „Text“ im Feld **Inhalt**
2. Klicke auf **+ Platzhalter**. Oben stehen die Reiter **Zug 1**, **Zug 2** und **Zug 3**. Wähle bei **Zug 1** den Eintrag **Zeit**

![Die geöffnete Liste der Platzhalter: oben die Reiter Zug 1, Zug 2 und Zug 3, darunter Zeit, Ziel, Nummer, Via, Verspätung, Hinweis und Reihung mit den Werten der Testdaten, darunter die Gruppen Gleis und Uhr/Datum](erstes-template-platzhalter.png)

3. Stell die Größe auf `16`
4. Tippe bei **Farbe** `1e1e1e` ein, ein sehr dunkles Grau
5. Trag die Position ein: **X** `51`, **Y** `57`

> **Hinweis:** Ein neuer Text übernimmt die Farbe des Textes, den du zuletzt ausgewählt hattest, hier also das Weiß der Gleisnummer. Auf der weißen Tafel wäre er unsichtbar. Deshalb stellst du die Farbe ein.

### Duplizieren: das Ziel

Für die nächsten Texte gibt es einen Trick: **Duplizieren**. Die Kopie behält Schrift, Größe, Farbe und Position. Du änderst nur, was anders ist.

1. Die Zeit ist noch ausgewählt. Klicke über der Liste auf das Symbol **Duplizieren** (zwei übereinanderliegende Rechtecke) oder drücke **Strg+D** (am Mac **⌘D**)
2. Klicke rechts im Feld **Inhalt** auf das Kästchen **Zug 1 › Zeit**. Es öffnet sich ein kleines Fenster
3. Klicke auf **Feld ändern** und wähle **Ziel**
4. Stell die Größe auf `20` und **X** auf `98`

Das Ziel „München Hbf“ steht jetzt neben der Zeit, auf derselben Linie.

### Zugnummer und Via

1. Klicke noch einmal auf **Duplizieren**. Ändere das Feld auf **Nummer**
2. Wähle bei **Schrift** die schmale Schrift `cond`, stell die Größe auf `13`, die **Farbe** auf `5a5a5a` (ein mittleres Grau) und **Y** auf `37`. Die Zugnummer steht jetzt über dem Ziel
3. Klicke wieder auf **Duplizieren** und ändere das Feld auf **Via**
4. Stell die Größe auf `14` und **Y** auf `74`

![Auf der Tafel stehen ICE 583, darunter 10:46 und groß München Hbf, darunter in Grau Würzburg Hbf - Nürnberg Hbf; in der Liste links die Ebenen Zug 1 › Via, Zug 1 › Nr, Zug 1 › Ziel, Zug 1 › Zeit, Gleis und zwei Rechtecke](erstes-template-zug1.png)

> **Tipp:** Was in der Liste oben steht, liegt im Bild vorn. Neue Ebenen landen über der Ebene, die gerade ausgewählt ist.

---

## Die Verspätung, nur wenn es eine gibt

Die Verspätung soll rot unter der Zeit stehen, zum Beispiel „+5“. Ist der Zug pünktlich, soll dort nichts stehen.

### Den Text anlegen

1. Klicke in der Liste auf **Zug 1 › Zeit** und dann auf **Duplizieren**
2. Klicke auf das Kästchen im Feld **Inhalt**, dann auf **Feld ändern**, und wähle **Verspätung**
3. Klicke im Feld **Inhalt** ganz nach vorn, vor das Kästchen, und tippe ein Pluszeichen `+`. Neben **ergibt** steht jetzt `+5`
4. Stell die **Farbe** auf `d40000` (Rot), die Größe auf `14` und **Y** auf `74`

### Die Bedingung

1. Klicke in der Liste mit der **rechten Maustaste** auf die neue Ebene und wähle **In Bedingung setzen**. Die Ebene steht jetzt in einer Klammer, die mit **Wenn** beginnt. Rechts siehst du die Regel dazu. Der Editor schlägt „Zug 1 › Hinweis ist nicht leer“ vor
2. Klicke rechts auf das Kästchen **Zug 1 › Hinweis**, dann auf **Feld ändern**, und wähle **Verspätung**
3. Wähle in der Auswahlliste darunter den Vergleich **ist größer als**. Im Feld daneben steht schon `0`

In der Liste heißt die Klammer jetzt **Wenn Zug 1 › Verspätung ist größer als 0**. Rechts steht **Trifft mit den Testdaten zu**, denn der Beispielzug hat 5 Minuten Verspätung.

![Rechts die Regel der Bedingung: Feld Zug 1 › Verspätung, Vergleich ist größer als, Wert 0, darunter Trifft mit den Testdaten zu; links umschließt die Klammer Wenn Zug 1 › Verspätung ist größer als 0 den Text mit der Verspätung, auf der Leinwand steht +5 in Rot unter 10:46](erstes-template-verspaetung.png)

### Ausprobieren

1. Klicke auf die graue Fläche neben dem Bild, damit keine Ebene mehr ausgewählt ist
2. Klicke rechts oben auf **Testdaten**
3. Suche die Zeile `"abw": 5,` und ersetze die `5` durch `0`

Das rote „+5“ verschwindet. In der Liste ist die Ebene blass und trägt ein durchgestrichenes Auge: Sie wird mit diesen Testdaten nicht gezeichnet. Trag wieder `5` ein, dann ist die Verspätung zurück.

![Rechts die Testdaten mit der Zeile abw 0; auf der Leinwand fehlt die rote Verspätung, in der Liste links sind die Klammer und die Ebene der Verspätung blass und tragen ein durchgestrichenes Auge](erstes-template-testdaten.png)

> **Wichtig:** Ändere in den Testdaten nur den Wert. Anführungszeichen, Doppelpunkte und Kommas müssen stehen bleiben, sonst kann der Editor die Daten nicht lesen.

> **Hinweis:** Die Testdaten gelten nur zum Ausprobieren im Editor. Auf dem Anzeiger zeigt das Template deine eigenen Züge. Änderungen an den Testdaten gelten, bis du den Editor verlässt.

Solange du eine Klammer oder eine Ebene darin ausgewählt hast, zeichnet die Leinwand sie trotzdem, damit du sie bearbeiten kannst. Über der Leinwand steht dann ein Hinweis mit dem Knopf **Echte Ansicht**. Deshalb der Klick neben das Bild im ersten Schritt.

---

## Hinweis mit Warnzeichen, sonst die Uhrzeit

Ganz oben auf der Tafel soll der Hinweis des Zuges mit einem Warnzeichen stehen. Gibt es keinen Hinweis, steht dort rechts die Uhrzeit.

### Das Warnzeichen

1. Klicke rechts oben auf **Eigenschaften**, um von den Testdaten zurückzuwechseln
2. Klicke auf **+ Ebene** und dann auf **Bild**. Es öffnet sich das kleine Fenster **Bild wählen**
3. Klicke darin auf **Hochladen …** und wähle `achtung.png` aus dem Ordner `templates/zza-default-105-v1`. Die App legt eine Kopie davon im Ordner deines Templates ab. Bilder, die du schon hochgeladen hast, stehen im Fenster **Bild wählen** später zur Auswahl
4. Trag die Position ein: **X** `51`, **Y** `2`
5. Klicke in der Liste mit der rechten Maustaste auf **achtung.png** und wähle **In Bedingung setzen**. Die vorgeschlagene Regel „Zug 1 › Hinweis ist nicht leer“ passt hier genau

### Der Hinweistext

1. Klicke in der Liste auf **achtung.png**, dann auf **+ Ebene** und **Text**. Der neue Text kommt mit in die Klammer
2. Lösche das Wort „Text“ und setze den Platzhalter **Hinweis** von **Zug 1** ein
3. Wähle die Schrift `cond`, Größe `15`, **Farbe** `1e1e1e`, **X** `98`, **Y** `16`

> **Tipp:** Unter dem Farbfeld stehen kleine Kästchen mit den Farben, die dein Template schon benutzt. Ein Klick darauf ist schneller als Tippen.

### Sonst: die Uhrzeit

1. Klicke in der Liste auf die Kopfzeile **Wenn Zug 1 › Hinweis ist nicht leer**
2. Klicke am Fuß der Klammer auf **+ Fall** und wähle **Sonst**. In der Klammer erscheint ein zweiter, leerer Fall **Sonst**. Er gilt, wenn kein Hinweis da ist
3. Der Fall **Sonst** ist ausgewählt. Klicke auf **+ Ebene** und **Text**. Der Text landet im Fall **Sonst**
4. Lösche das Wort „Text“, klicke auf **+ Platzhalter** und wähle in der Gruppe **Uhr/Datum** den Eintrag **Uhrzeit HH:mm**
5. Lass die Schrift auf `bold`. Stell die Größe auf `16`, die **Farbe** auf `1e1e1e`, **X** auf `51` und **Y** auf `16`
6. Klicke bei **Ausrichtung** auf das rechte Symbol (rechtsbündig)
7. Trag im Abschnitt **Textbox** bei **B** die Breite `184` ein

Die Textbox ist ein Rahmen von 184 Bildpunkten Breite. Rechtsbündig steht die Uhrzeit an seinem rechten Rand, kurz vor dem rechten Rand der Tafel.

![Links die Klammer mit Wenn Zug 1 › Hinweis ist nicht leer und den blassen Ebenen Zug 1 › Hinweis und achtung.png, darunter Sonst mit der ausgewählten Uhrzeit; über der Leinwand der Hinweis Zeigt Fall Sonst mit dem Knopf Echte Ansicht, auf der Leinwand steht oben rechts 10:09](erstes-template-hinweis.png)

Solange die Uhrzeit ausgewählt ist, zeigt die Leinwand den Fall **Sonst**, obwohl der Beispielzug einen Hinweis hat. So kannst du die Uhrzeit bearbeiten. Über der Leinwand steht dazu ein Hinweis mit dem Knopf **Echte Ansicht**.

### Ausprobieren

Klicke neben das Bild und dann auf **Testdaten**. Lösche in der ersten Zeile `"hinweis"` den Text `Ohne Bordrestaurant` zwischen den Anführungszeichen. Warnzeichen und Hinweis verschwinden, rechts oben steht die Uhrzeit.

![Ohne Hinweis steht oben rechts auf der Tafel die Uhrzeit 10:09; in der Liste sind das Warnzeichen und der Hinweistext blass, die Uhrzeit nicht](erstes-template-uhrzeit.png)

Trag den Hinweis wieder ein, dann sind Warnzeichen und Text zurück. Klicke danach auf **Eigenschaften**.

---

## Die Folgezüge

Unten auf der Tafel stehen die beiden nächsten Züge mit Zeit und Ziel.

1. Klicke neben das Bild, damit keine Ebene ausgewählt ist
2. Klicke auf **+ Ebene** und **Text**, lösche „Text“ und setze den Platzhalter **Zeit** ein, diesmal im Reiter **Zug 2**
3. Wähle die Schrift `cond`, Größe `15`, **Farbe** `1e1e1e`, **X** `51`, **Y** `97`
4. **Duplizieren**, Feld ändern auf **Zug 2** › **Ziel**, **X** `98`
5. **Duplizieren**, Feld ändern auf **Zug 3** › **Ziel**, **Y** `114`
6. **Duplizieren**, Feld ändern auf **Zug 3** › **Zeit**, **X** `51`

![Unten auf der Tafel stehen 10:58 Hamburg-Altona und 11:04 Frankfurt(M) Hbf; in der Liste oben die vier neuen Ebenen Zug 3 › Zeit, Zug 3 › Ziel, Zug 2 › Ziel und Zug 2 › Zeit](erstes-template-folgezuege.png)

---

## Rand und Linien

Ein sehr langes Ziel würde rechts über die Tafel hinaus bis an den Bildrand laufen. Ein schmales weißes Rechteck am rechten Rand schneidet es sauber ab. Dazu kommen drei dünne graue Linien.

1. Klicke neben das Bild. Neue Ebenen kommen dann ganz nach oben in die Liste und liegen damit über allen Texten
2. **+ Ebene**, **Rechteck**: **X** `235`, **Y** `0`, **B** `5`, **H** `120`. Weiß bleibt
3. **+ Ebene**, **Rechteck**: **Farbe** `c8c8c8` (hellgrau), **X** `51`, **Y** `22`, **B** `184`, **H** `1`. Das ist die Linie unter dem Hinweis
4. **Duplizieren**, **Y** `81`: die Linie über den Folgezügen
5. **Duplizieren**, **X** `94`, **Y** `85`, **B** `1`, **H** `32`: der senkrechte Strich zwischen Zeiten und Zielen

![Die obere Hälfte ist fertig: Gleisnummer, Hinweis mit Warnzeichen, Zug 1 mit Verspätung, zwei graue Linien, der senkrechte Strich und die Folgezüge; die untere Hälfte ist noch schwarz](erstes-template-linien.png)

> **Tipp:** Ein Rechteck mit der Höhe `1` ist eine waagrechte Linie, eines mit der Breite `1` eine senkrechte.

---

## Die untere Hälfte

Die untere Hälfte ist das zweite Display. Es soll dasselbe zeigen wie das obere.

1. Klicke neben das Bild
2. Klicke auf **+ Ebene** und **Spiegeln / Kopieren**

Die neue Ebene heißt **Obere Hälfte nach unten** und steht ganz oben in der Liste. Sie kopiert alles, was in der Liste darunter liegt, in die untere Hälfte. Änderst du später etwas oben, folgt die untere Hälfte von selbst.

![Beide Hälften sind gleich; in der Liste steht ganz oben die Ebene Obere Hälfte nach unten, rechts ihre Eigenschaften mit Quelle und Ziel](erstes-template-kopie.png)

---

## Speichern und auf den Anzeiger bringen

Klicke oben rechts auf **Speichern**. Ein Punkt am Knopf zeigt, dass es ungespeicherte Änderungen gibt. Nach dem Speichern verschwindet er, und neben dem Knopf steht kurz **Gespeichert ✓**.

Setze dann über der Leinwand den Haken bei **ZZA-Ansicht**. Die Leinwand zeigt jetzt, wie dein Zugzielanzeiger das Bild selbst zeichnet. Zum Weiterarbeiten nimmst du den Haken wieder heraus.

Für den Anzeiger klickst du auf **Für ZZA exportieren**. Die App fragt, wo sie die Datei speichern soll. Wähle einen Ordner, zum Beispiel **Downloads**, und merke dir, wo die Datei liegt. Sie heißt `mein-anzeiger-zza.zip`. Wie du sie auf den Controller spielst und einem Gleis zuweist, steht unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md#das-template-auf-den-anzeiger-spielen). Mehr zum Export steht unter [Exportieren und auf den Anzeiger bringen](exportieren.md).

> **Hinweis:** Exportiert wird der **gespeicherte** Stand. Speichere also zuerst.

> **Hinweis:** Lass die Datei so, wie sie ist. Du brauchst sie **nicht zu entpacken**.

{% comment %} OFFEN-39: Installation des exportierten Templates am Gerät noch nicht gegengeprüft (nur der Export selbst). Im App-Fenster öffnet der Export den Dialog „Speichern unter“ mit dem Vorschlag <name>-zza.zip (laut Code, internal/desktop/save.go). {% endcomment %}

---

## Wie es weitergeht

Du kennst jetzt die wichtigsten Handgriffe. In den weiteren Kapiteln steht mehr zu jedem Thema, zum Beispiel weitere [Platzhalter und Textumformungen](platzhalter.md), [Bedingungen](bedingungen.md) mit mehreren Fällen oder eine [Animation](animation.md), damit der Hinweis blinkt.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| **+ Ebene** → **Text** legt keinen Text an | Dem Template fehlt noch eine Schrift. Füge sie wie unter [Die Schriften hinzufügen](#die-schriften-hinzufügen) hinzu und klicke dann noch einmal auf **+ Ebene** und **Text** |
| Die Schrift ist hochgeladen, steht aber nicht in der Liste **Schrift** | Hochladen allein genügt nicht, die Schrift muss auch eingetragen werden. Wähle in der Liste **Schrift** den Eintrag **+ Schrift hinzufügen …**, wähle bei **Datei** deine Schriftdatei und klicke auf **Hinzufügen** |
| Ein neuer Text ist nicht zu sehen | Er hat die Farbe des zuletzt gewählten Textes übernommen, zum Beispiel Weiß auf der weißen Tafel. Stell rechts bei **Farbe** eine andere Farbe ein |
| Ein Text ist hinter einer Fläche verschwunden | Ziehe seine Zeile in der Liste über die Zeile des Rechtecks |
| Die Farbe ändert sich nicht | Drücke nach dem Eintippen **Enter**. Ein Farbwert hat sechs Zeichen aus `0` bis `9` und `a` bis `f`, zum Beispiel `1e1e1e` |
| Die Verspätung bleibt sichtbar, obwohl sie `0` ist | Die Klammer oder die Ebene darin ist noch ausgewählt. Klicke auf **Echte Ansicht** über der Leinwand oder neben das Bild |
| Unter den **Testdaten** steht „Das JSON ist gerade nicht lesbar“ | Vermutlich fehlt ein Anführungszeichen oder ein Komma. Nimm die Änderung mit **Strg+Z** (am Mac **⌘Z**) zurück |
| Die Uhrzeit landet nicht im Fall **Sonst** | Wähle vorher in der Liste die Kopfzeile **Sonst** aus, dann **+ Ebene**. Steht der Text schon woanders, ziehe ihn in der Liste in den Fall **Sonst** |
| Etwas fehlt in der unteren Hälfte | Die Ebene steht in der Liste über **Obere Hälfte nach unten**. Ziehe sie darunter |
| Eine Ebene ist verrutscht oder gelöscht | **Strg+Z** (am Mac **⌘Z**) nimmt den letzten Schritt zurück |
