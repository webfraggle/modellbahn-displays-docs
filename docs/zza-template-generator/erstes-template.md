---
title: Dein erstes Template
layout: anleitung
parent: ZZA Template Generator
nav_order: 2
---

# Dein erstes Template

Mit dem Editor des ZZA Template Generators baust du dein eigenes Template für den Zugzielanzeiger, ganz ohne Programmieren. Du legst Bilder und Texte mit der Maus auf eine Vorschau und bestimmst, wann welches Teil erscheint. Ein Template ist ein Layout für die beiden Displays eines Gleises. Fertige Templates findest du unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md). Diese Seite führt dich Schritt für Schritt durch ein erstes Template: ein Gleis-Schild, das Ziel des Zuges, ein Logo nur für IC-Züge und ein Hinweis mit Warnzeichen.

![Das fertige Beispiel: oben und unten je eine blaue Anzeige mit Gleis-Schild 6, rotem IC-Logo, dem Ziel Sennhof-Kyburg und darunter einem gelben Warnzeichen mit dem Hinweis Abweichende Wagenreihung](ebenen-editor-ergebnis.png){: style="max-width: 40%;" }

> **Vorabversion:** Der ZZA Template Generator ist noch nicht veröffentlicht. Beschriftungen und Abläufe können sich bis dahin noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Was du brauchst

- einen Zugzielanzeiger mit **1,05"-Displays** und Firmware ab **3.3.x**. Mehr dazu unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md)
- die App **ZZA Template Generator** auf deinem Computer. Wo es sie gibt und wie du sie startest, steht unter [Einstieg: die App herunterladen und starten](einstieg.md)
- deine **Bilder** als PNG- oder JPG-Datei, zum Beispiel ein Logo
- eine **Schriftdatei** mit der Endung `.ttf` oder `.otf`. Ohne Schrift kann der Editor keinen Text zeichnen

> **Tipp:** Freie Schriften gibt es zum Beispiel bei [Google Fonts](https://fonts.google.com). Das Beispiel benutzt die Schrift Roboto in fetter Ausführung.

> **Hinweis:** Das Bild eines Templates ist 240 × 240 Bildpunkte groß. Die obere Hälfte ist das eine Display deines Anzeigers, die untere Hälfte das andere. Ein Logo ist darin nur wenige Bildpunkte hoch, im Beispiel 14. Bereite deine Bilder am besten schon in dieser Größe vor.

---

## Ein neues Template anlegen

1. Starte die App. Sie zeigt die Galerie mit allen vorhandenen Templates
2. Klicke oben rechts auf **+ Neues Template**
3. Gib einen Namen ein, zum Beispiel `mein-anzeiger`. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche, höchstens 24 Zeichen. Unter dem Feld zählt die App mit. Unter diesem Namen erscheint das Template später auf dem Anzeiger
4. Klicke auf **Anlegen**

![Die Galerie mit dem Fenster Name des neuen Templates: im Eingabefeld steht mein-anzeiger, darunter die Knöpfe Anlegen und Abbrechen](ebenen-editor-neues-template.png){: style="max-width: 80%;" }

Der Editor öffnet sich mit einem Grundgerüst: ein blauer Hintergrund und links ein weißes Feld für das Gleis. Den Ordner `mein-anzeiger` dafür legt die App im Ordner `templates` an.

---

## Der Editor im Überblick

![Der Ebenen-Editor mit dem neuen Template: links die Liste der Ebenen, in der Mitte die Leinwand mit der blauen Anzeige oben und unten, rechts die Einstellungen des Templates](ebenen-editor-ueberblick.png)

Der Editor hat drei Bereiche:

- **Links** steht die Liste der **Ebenen**. Eine Ebene ist ein Teil deines Bildes: ein Bild, ein Text oder eine farbige Fläche
- **In der Mitte** liegt die **Leinwand**. Sie zeigt dein Bild so, wie es später auf dem Anzeiger aussieht. Mit **1×** bis **4×** darüber stellst du die Vergrößerung ein
- **Rechts** stehen die **Eigenschaften** der Ebene, die du gerade ausgewählt hast, zum Beispiel Größe und Farbe. Ist keine Ebene ausgewählt, stehen dort die Einstellungen des ganzen Templates, wie im Bild

Den Schalter **YAML** und den Reiter **Dateien** brauchst du für diese Anleitung nicht. Was es damit auf sich hat, steht unter [Der Editor im Detail](editor.md).

Du baust nur die **obere Hälfte**. Die untere Hälfte ist das zweite Display. Der Editor kopiert alles von oben dorthin und setzt das Gleis-Feld dabei auf die andere Seite. Das erledigen die beiden obersten Ebenen in der Liste. Lass sie so, wie sie sind.

> **Tipp:** Geht etwas daneben, nimmt **Strg+Z** (am Mac **⌘Z**) den letzten Schritt zurück.

---

## Ein Bild einfügen

1. Klicke links auf **+ Ebene** und dann auf **Bild**
2. Es öffnet sich das kleine Fenster **Bild wählen**. Klicke darin auf **Hochladen …** und wähle dein Bild aus, im Beispiel ein blaues Schild für die Gleisnummer. Bilder, die du schon hochgeladen hast, stehen dort später zur Auswahl. Die App legt eine Kopie des Bildes im Ordner des Templates ab
3. Das Bild erscheint oben links auf der Leinwand und steht als neue Ebene in der Liste
4. Ziehe das Bild mit gedrückter Maustaste an seinen Platz, hier in das weiße Gleis-Feld

![Das Schild liegt im weißen Gleis-Feld und ist orange umrahmt; in der Liste links ist die Ebene schild.png markiert](ebenen-editor-bild.png)

> **Tipp:** Für die letzten Bildpunkte nimmst du die Pfeiltasten. Jeder Druck verschiebt die ausgewählte Ebene um einen Bildpunkt.

---

## Einen Text einfügen

### Zuerst eine Schrift hinzufügen

Beim ersten Text fehlt dem neuen Template noch die Schrift. Klickst du auf **+ Ebene** und dann auf **Text**, legt der Editor deshalb noch keinen Text an. Er meldet unten „Ein Text braucht eine Schrift“ und zeigt rechts den Abschnitt **Schriften**:

1. Klicke neben **Datei** auf **Hochladen …** und wähle deine Schriftdatei aus. Danach steht sie im Feld **Datei**, und im Feld **Name** schlägt der Editor einen kurzen Namen vor, hier `roboto_bold`
2. Klicke auf **Hinzufügen**

![Der Editor meldet unten, dass ein Text eine Schrift braucht; rechts der Abschnitt Schriften mit dem Feld Datei, dem Link Hochladen, dem Feld Name und dem Knopf Hinzufügen](ebenen-editor-schrift.png)

Das brauchst du nur einmal. Die Schrift steht danach unter ihrem Namen für alle Texte dieses Templates bereit.

> **Tipp:** Eine weitere Schrift fügst du später genauso hinzu: Wähle bei einem Text in der Auswahlliste **Schrift** den letzten Eintrag **+ Schrift hinzufügen …**. Mehr dazu unter [Texte und Schriften](texte-und-schriften.md).

### Den Text anlegen

1. Klicke noch einmal auf **+ Ebene** und dann auf **Text**. Auf der Leinwand erscheint das Wort „Text“
2. Klicke rechts in das Feld **Inhalt** und lösche das Wort „Text“
3. Klicke darunter auf **+ Platzhalter** und wähle bei **Zug 1** den Eintrag **Ziel**

Ein **Platzhalter** steht für eine Angabe deines Zuges. Auf dem Anzeiger setzt das Template an seiner Stelle das Ziel des Zuges ein, der gerade angezeigt wird. Im Editor siehst du dafür ein Beispiel, hier „Sennhof-Kyburg“. Rechts neben jedem Eintrag der Liste steht, was er gerade enthält.

![Die geöffnete Liste der Platzhalter mit den Reitern Zug 1, Zug 2 und Zug 3 und den Einträgen Zeit, Ziel, Nummer, Via, Verspätung, Hinweis und Reihung, daneben jeweils der Beispielwert](ebenen-editor-platzhalter.png)

Du kannst im Feld **Inhalt** auch festen Text eintippen oder beides mischen. Alles über Platzhalter steht unter [Platzhalter und Textumformungen](platzhalter.md).

### Platz, Größe und Farbe

1. Ziehe den Text auf der Leinwand an seinen Platz im blauen Feld. Lass darüber etwas Raum für das Logo
2. Die Größe steht rechts in der Zeile **Schrift**, im Zahlenfeld mit dem Zeichen **⌀**. Tippe dort zum Beispiel `24` ein und drücke **Enter**
3. Ein neuer Text ist weiß. Eine andere Farbe wählst du darunter bei **Farbe**

![Das Ziel Sennhof-Kyburg steht in weißer Schrift im blauen Feld; rechts die Eigenschaften des Textes mit Inhalt, Schrift, Farbe und Position](ebenen-editor-text.png)

> **Hinweis:** Das längste Ziel deiner Züge muss in das Feld passen. Unter [Mit anderen Zugdaten ausprobieren](#mit-anderen-zugdaten-ausprobieren) steht, wie du ein anderes Ziel einträgst und das prüfst.

---

## Einen Text auf ein Bild legen

Die Gleisnummer soll auf dem Schild stehen:

1. Klicke auf **+ Ebene** und dann auf **Text**
2. Lösche im Feld **Inhalt** das Wort „Text“, klicke auf **+ Platzhalter** und wähle **Gleis**
3. Ziehe die Zahl auf das Schild

![Die Gleisnummer 6 steht auf dem blauen Schild; in der Liste links steht die Ebene Gleis über der Ebene schild.png](ebenen-editor-text-auf-bild.png)

Schau in die Liste links: Der Text steht dort **über** dem Schild. Es gilt die Regel: **Was in der Liste oben steht, liegt im Bild vorn.**

> **Tipp:** Verschwindet ein Text hinter einem Bild, ziehe seine Zeile in der Liste über die Zeile des Bildes.

---

## Ein Bild nur unter einer Bedingung zeigen

Das IC-Logo soll nur erscheinen, wenn die Zugnummer mit „IC“ beginnt.

1. Füge das Logo ein wie oben: **+ Ebene**, **Bild**, **Hochladen …**. Ziehe es auf der Leinwand an seinen Platz, hier in die Zeile oberhalb des Ziels
2. Klicke mit der **rechten Maustaste** auf die Ebene des Logos und wähle **In Bedingung setzen**
3. Das Logo steht jetzt in der Liste in einer Klammer, die mit **Wenn** beginnt. Rechts siehst du die Regel dazu. Der Editor schlägt zunächst „Zug 1 › Hinweis ist nicht leer“ vor
4. Klicke auf das Kästchen **Zug 1 › Hinweis**, dann auf **Feld ändern**, und wähle **Nummer**. Im Kästchen steht danach **Zug 1 › Nr**
5. Wähle in der Auswahlliste darunter den Vergleich **beginnt mit**
6. Tippe in das Feld daneben `IC` in Großbuchstaben und drücke **Enter**. In der Liste links heißt die Klammer jetzt **Wenn Zug 1 › Nr beginnt mit „IC“**

![Rechts die Regel der Bedingung: Feld Zug 1 Nr, Vergleich beginnt mit, Wert IC, darunter in Grün Trifft mit den Testdaten zu; in der Liste links umschließt die Klammer Wenn Zug 1 Nr beginnt mit IC die Ebene ic.png](ebenen-editor-bedingung.png)

Unter der Regel steht **Trifft mit den Testdaten zu**, denn der Beispielzug hat die Nummer IC23. Das Logo bleibt also sichtbar. Weitere Möglichkeiten stehen unter [Bedingungen](bedingungen.md).

---

## Mit anderen Zugdaten ausprobieren

Die Leinwand zeichnet dein Template mit einem Beispielzug. Dessen Angaben kannst du ändern und so prüfen, ob deine Bedingung stimmt.

1. Klicke auf die graue Fläche neben der Leinwand, damit keine Ebene mehr ausgewählt ist
2. Klicke rechts oben auf **Testdaten**
3. Suche die Zeile `"nr": "IC23"`. Ersetze zwischen den Anführungszeichen `IC23` durch `S1`

![Rechts die Testdaten mit der Zeile nr S1; auf der Leinwand fehlt das IC-Logo, in der Liste links ist die Ebene ic.png blass und trägt ein durchgestrichenes Auge](ebenen-editor-testdaten.png)

Das Logo verschwindet von der Leinwand. In der Liste ist seine Ebene blass und trägt ein durchgestrichenes Auge. So erkennst du Ebenen, die mit den aktuellen Testdaten nicht gezeichnet werden. Trägst du wieder `IC23` ein, ist das Logo zurück.

> **Wichtig:** Ändere in den Testdaten nur den Text **zwischen** den Anführungszeichen. Die Anführungszeichen, Doppelpunkte und Kommas müssen stehen bleiben, sonst kann der Editor die Daten nicht lesen.

> **Hinweis:** Die Testdaten gelten nur zum Ausprobieren im Editor. Auf dem Anzeiger zeigt das Template deine eigenen Züge. Änderungen an den Testdaten gelten, bis du den Editor verlässt und das Template erneut öffnest.

Solange du die Klammer oder eine Ebene darin ausgewählt hast, zeichnet die Leinwand sie trotzdem, damit du sie bearbeiten kannst. Über der Leinwand steht dann ein Hinweis mit dem Knopf **Echte Ansicht**. Deshalb der Klick neben die Leinwand im ersten Schritt.

---

## Ein Hinweis mit Bild und Text

Zum Schluss sollen ein Warnzeichen und der Hinweis des Zuges erscheinen, aber nur, wenn es einen Hinweis gibt. Dafür kommen ein Bild und ein Text gemeinsam in eine Bedingung.

1. Füge das Warnzeichen als Bild ein und ziehe es nach unten in das blaue Feld
2. Klicke mit der rechten Maustaste auf seine Ebene und wähle **In Bedingung setzen**. Die vorgeschlagene Regel „Zug 1 › Hinweis ist nicht leer“ passt hier schon
3. Klicke in der Liste auf die Ebene des Warnzeichens, dann auf **+ Ebene** und **Text**. Der neue Text kommt mit in die Klammer
4. Lösche im Feld **Inhalt** das Wort „Text“, klicke auf **+ Platzhalter** und wähle **Hinweis**
5. Stelle die Größe auf `12` und ziehe den Text neben das Warnzeichen

![Unten im blauen Feld stehen das gelbe Warnzeichen und der Hinweis Abweichende Wagenreihung; in der Liste links umschließt die Klammer Wenn Zug 1 Hinweis ist nicht leer die beiden Ebenen](ebenen-editor-hinweis.png)

Probiere es aus wie oben: Lösche in den **Testdaten** in der Zeile `"hinweis"` den Text zwischen den Anführungszeichen. Warnzeichen und Text verschwinden gemeinsam.

---

## Speichern und auf den Anzeiger bringen

Klicke oben rechts auf **Speichern**. Ein Punkt am Knopf zeigt, dass es ungespeicherte Änderungen gibt. Nach dem Speichern verschwindet er, und neben dem Knopf steht kurz **Gespeichert ✓**.

Für den Anzeiger klickst du danach auf **Für ZZA exportieren**. Die App fragt, wo sie die Datei speichern soll. Wähle einen Ordner, zum Beispiel **Downloads**, und merke dir, wo die Datei liegt. Sie heißt im Beispiel `mein-anzeiger-zza.zip`. Wie du sie auf den Controller spielst und einem Gleis zuweist, steht unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md#das-template-auf-den-anzeiger-spielen). Mehr zum Export steht unter [Exportieren und auf den Anzeiger bringen](exportieren.md).

> **Hinweis:** Exportiert wird der **gespeicherte** Stand. Speichere also zuerst.

> **Hinweis:** Lass die Datei so, wie sie ist. Du brauchst sie **nicht zu entpacken**.

{% comment %} OFFEN-39: Export und Installation des Beispiel-Templates sind am Gerät noch nicht gegengeprüft (nur der Export selbst über `zza export`). Auch prüfen: wie das Speichern-Fenster im App-Fenster aussieht, und der Weg ← Vorschau → Im Editor öffnen nach unlesbaren Testdaten. {% endcomment %}

---

## Problembehebung

| Problem | Lösung |
|---|---|
| **+ Ebene** → **Text** legt keinen Text an | Dem Template fehlt noch eine Schrift. Füge rechts unter **Schriften** eine Schriftdatei hinzu und klicke dann noch einmal auf **+ Ebene** und **Text** |
| Die Schrift ist hochgeladen, steht aber nicht in der Liste **Schrift** | Hochladen allein genügt nicht, die Schrift muss auch hinzugefügt werden. Wähle in der Liste **Schrift** den Eintrag **+ Schrift hinzufügen …**, wähle bei **Datei** deine Schriftdatei und klicke auf **Hinzufügen** |
| Ein Text ist nicht zu sehen | Er liegt hinter einem Bild oder einer Fläche. Ziehe seine Zeile in der Liste weiter nach oben |
| Ein Text ragt über den Rand | Stelle rechts in der Zeile **Schrift** eine kleinere Größe ein |
| Die untere Hälfte lässt sich nicht bearbeiten | Sie ist eine Kopie der oberen Hälfte. Ändere die Ebenen oben, die untere Hälfte folgt von selbst |
| Das Logo bleibt sichtbar, obwohl die Bedingung nicht zutrifft | Die Klammer oder eine Ebene darin ist noch ausgewählt. Klicke auf **Echte Ansicht** über der Leinwand oder neben die Leinwand |
| Unter den **Testdaten** steht „Das JSON ist gerade nicht lesbar“ und die Leinwand zeigt keine Zugdaten mehr | JSON heißt die Schreibweise der Testdaten. Vermutlich fehlt ein Anführungszeichen oder ein Komma. Nimm die Änderung mit **Strg+Z** (am Mac **⌘Z**) zurück. Hilft das nicht, klicke oben links auf **← Vorschau**, klappe dort unten rechts **Für Entwickler** auf und klicke auf **Im Editor öffnen** |
| Eine Ebene ist verrutscht oder gelöscht | **Strg+Z** (am Mac **⌘Z**) nimmt den letzten Schritt zurück |
