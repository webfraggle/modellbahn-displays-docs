---
title: Templates mit KI bauen (Claude und ChatGPT)
layout: anleitung
parent: ZZA Template Generator
nav_order: 12
---

# Templates mit KI bauen (Claude und ChatGPT)

Statt jede Ebene selbst zu setzen, kannst du ein Template auch von einer künstlichen Intelligenz (KI) bauen lassen. Du beschreibst in ganz normalen Sätzen, wie die Anzeige aussehen soll, und die KI legt das Template in deinem Ordner `templates` an, schaut sich das Ergebnis an und bessert nach. Diese Seite zeigt, wie du die App mit **Claude** oder **ChatGPT** verbindest, am Mac und unter Windows.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## So funktioniert es

Die KI läuft im Internet, deine Templates liegen auf deinem Computer. Damit die KI trotzdem an deinen Templates arbeiten kann, startet das KI-Programm auf deinem Computer im Hintergrund eine zweite Kopie des ZZA Template Generators. Über sie kann die KI:

- die Beschreibung des Template-Formats und Tipps für gute Gestaltung lesen
- deine Templates ansehen, neue anlegen und vorhandene ändern
- Bilder und Schriften ins Template holen, auch aus einem Foto eines echten Anzeigers
- nach jeder Änderung ein Vorschaubild zeichnen und prüfen

Diese Verbindung heißt in den KI-Programmen **MCP-Server** (MCP steht für „Model Context Protocol“). Der Begriff taucht in den Einstellungen von Claude und ChatGPT auf, für die Einrichtung brauchst du ihn nicht.

> **Hinweis:** Die KI sieht alles, was du ihr gibst: deine Beschreibung, die Dateien deiner Templates und die Bilder, die du ihr nennst. Ändern kann sie über diese Verbindung nur Dateien im Ordner `templates`. Außerhalb davon liest sie nur Bilder (PNG oder JPG), deren Pfad sie kennt, normalerweise weil du ihn ihr genannt hast, und Schriften aus dem Ordner `fonts` neben dem Ordner `templates`.

Was die KI baut, ist ein ganz normales Template. Du siehst es in der Galerie der App, kannst es im Editor weiter bearbeiten und wie gewohnt [exportieren](exportieren.md).

---

## Was du brauchst

- die App des ZZA Template Generators ab Version **v1.0.53-beta**, siehe [Einstieg](einstieg.md#die-app-herunterladen-und-starten). Starte sie vorher einmal, damit dein Computer sie kennt
- eines der beiden KI-Programme **für den Computer** (nicht die Seite im Browser):
  - **Claude Desktop** von Anthropic, zu bekommen unter [claude.ai/download](https://claude.ai/download), mit einem Konto bei Claude
  - die **ChatGPT-App** von OpenAI für Mac oder Windows, mit einem Konto bei ChatGPT. Die Seite von ChatGPT im Browser kann keine Programme auf deinem Computer verwenden

---

## Schritt 1: ein fester Ordner für die App

Claude und ChatGPT merken sich, wo die App liegt. Der entpackte Ordner trägt aber die Versionsnummer im Namen, zum Beispiel `zza-windows-x64-v1.0.53-beta`, und würde sich mit jeder neuen Version ändern. Gib der App deshalb einen eigenen Ordner **ohne** Versionsnummer, falls du das nicht schon beim [Einstieg](einstieg.md#die-app-herunterladen-und-starten) gemacht hast:

1. Beende die App
2. Lege in **Dokumente** einen Ordner `zza` an
3. Verschiebe die App (`zza.app` am Mac, `zza.exe` unter Windows) in diesen Ordner
4. Verschiebe den Ordner `templates` direkt daneben
5. Starte die App dort einmal

---

## Schritt 2: mit Claude oder ChatGPT verbinden

Das Verbinden startest du in der App über das Menü **Extras**. Unter Windows steht es oben links im Fenster der App, am Mac in der Menüleiste ganz oben am Bildschirm.

![Das Menü Extras der App unter Windows ist aufgeklappt, mit den Einträgen Anleitung öffnen, Weitere Templates auf gen.yuv.de, Templates-Ordner öffnen, Mit Claude verbinden, Mit ChatGPT verbinden, Pfad für KI-Programme kopieren, Anleitung: Templates mit KI bauen und Über ZZA Template Generator](ki-extras-menue.png)

Du brauchst nur eines der beiden Programme. Möchtest du beide benutzen, verbinde sie nacheinander.

### Mit Claude verbinden

1. Wähle **Extras** → **Mit Claude verbinden …** und bestätige die Rückfrage, unter Windows mit **Ja**, am Mac mit **Verbinden**
2. Jetzt gibt es zwei Möglichkeiten:
   - **Claude öffnet sich** und zeigt die Erweiterung **ZZA Template Generator**. So ist es am Mac. Mach bei Schritt 6 weiter
   - **Der Explorer öffnet sich** mit der markierten Datei `zza-template-generator.mcpb`, dazu ein Fenster mit den nächsten Schritten. So ist es unter Windows, wenn Windows diese Art von Datei nicht kennt
3. Öffne **Claude**, klicke unten links auf deinen Namen und dann auf **Einstellungen**
4. Wähle links ganz unten **Desktop-App**, scrolle rechts ganz nach unten bis **Erweiterungen** und klicke dort auf **Verwalten**

   ![Die Einstellungen von Claude: links ist Desktop-App ausgewählt, rechts ganz unten der Eintrag Erweiterungen mit dem Knopf Verwalten](ki-claude-einstellungen.png)

5. Ziehe die Datei `zza-template-generator.mcpb` aus dem Explorer in dieses Fenster

   ![Links der Explorer mit der markierten Datei zza-template-generator.mcpb, rechts die Seite Erweiterungen in Claude; ein Pfeil zeigt von der Datei auf die Stelle Ziehe .MCPB- oder .DXT-Dateien hier her, um sie zu installieren](ki-claude-erweiterung-ziehen.png)

6. Klicke auf **Installieren** und bestätige die Rückfrage noch einmal mit **Installieren**

![Das Installationsfenster in Claude: ZZA Template Generator, Templates für den Zugzielanzeiger bauen, rechts der Knopf Installieren, darunter ein Hinweis zum Zugriff und Alle Anforderungen erfüllt](ki-claude-erweiterung-installieren.png)

![Die Rückfrage Möchtest du ZZA Template Generator installieren mit den Auswahlmöglichkeiten Installieren und Abbrechen](ki-claude-erweiterung-bestaetigen.png)

> **Hinweis:** Claude warnt dabei, dass die Erweiterung Zugriff auf alles auf deinem Computer bekommt und nicht von Anthropic geprüft wurde. Diese Warnung zeigt Claude bei Erweiterungen, die nicht aus dem eigenen Verzeichnis stammen. Was die KI über den ZZA Template Generator tatsächlich lesen und ändern kann, steht oben unter [So funktioniert es](#so-funktioniert-es).

Auf der Seite **Erweiterungen** steht der **ZZA Template Generator** danach unter **Auf deinem Computer installiert** und weiter unten mit dem grünen Hinweis **Läuft**:

![Die Seite Erweiterungen nach dem Installieren: unter Auf deinem Computer installiert steht der ZZA Template Generator, darunter bei Lokale MCP-Server der grüne Hinweis Läuft mit dem Pfad zur zza.exe](ki-claude-erweiterung-laeuft.png)

Zum Ausprobieren fragst du in einem neuen Chat: „Welche Templates gibt es im ZZA Generator?“ Claude zählt die Templates aus deinem Ordner `templates` auf und zeigt dir auf Wunsch auch eine Vorschau:

![Ein Chat in Claude: auf die Frage Welche Templates gibt es im zza generator antwortet Claude mit einer Tabelle der beiden Templates zza-default-105-v1 und zza-dark-105-v1; auf die Bitte um einen Screenshot vom dunklen folgt das Vorschaubild](ki-claude-vorschau.png)

### Mit ChatGPT verbinden

1. Wähle **Extras** → **Mit ChatGPT verbinden …** und bestätige die Rückfrage, unter Windows mit **Ja**, am Mac mit **Verbinden**
2. Die **ChatGPT-App** öffnet sich und zeigt das Plugin **ZZA Template Generator**. Klicke oben rechts auf **Verbinden**

   ![Die Seite des Plugins ZZA Template Generator in der ChatGPT-App, oben rechts der Knopf Verbinden](ki-chatgpt-plugin-verbinden.png)

3. Achte darauf, dass oben links **Codex** steht, und klicke auf **Neuer Chat**

> **Hinweis:** Codex ist ein Teil der ChatGPT-App, gedacht für Arbeiten, bei denen ChatGPT Programme auf deinem Computer benutzt. Im normalen Chat-Bereich stehen die Werkzeuge des ZZA Template Generators nach Berichten anderer Nutzer nicht zuverlässig zur Verfügung. Bleib deshalb für Templates im Bereich **Codex**.

> **Tipp:** Ob die Verbindung steht, siehst du am schnellsten mit der Frage „Welche Templates gibt es im ZZA Generator?“. Zählt ChatGPT die Templates aus deinem Ordner `templates` auf, kann es losgehen.

![Ein Chat in der ChatGPT-App im Bereich Codex: auf die Frage nach den Templates nennt ChatGPT ZZA Standard hell 1.05 und ZZA Standard dunkel 1.05](ki-chatgpt-test.png)

### Gut zu wissen

Beim Verbinden legt die App etwas in ihren eigenen Ordner: für Claude die Datei `zza-template-generator.mcpb`, für ChatGPT den Ordner `chatgpt-plugin`. Lass beides dort liegen.

**Neue Version der App:** Beende Claude und ChatGPT ganz, unter Windows über den Infobereich unten rechts in der Taskleiste (siehe [Claude und ChatGPT ganz beenden](einstieg.md#claude-und-chatgpt-ganz-beenden)). Ersetze dann nur die App in deinem Ordner `zza` und starte das KI-Programm wieder. Neu verbinden musst du nicht. Am Mac startest du die neue App vorher einmal selbst, weil der Mac bei jeder neu heruntergeladenen Version wieder nachfragt.

**App an einen anderen Ort verschoben:** Dann stimmt der gemerkte Ort nicht mehr.

- **Claude:** Verbinde die App über **Extras** noch einmal
- **ChatGPT:** Entferne zuerst das Plugin, wie im nächsten Abschnitt beschrieben, und verbinde danach neu

### Verbindung wieder entfernen

**Claude:** Öffne **Einstellungen** → **Desktop-App** → **Erweiterungen** → **Verwalten**. Beim **ZZA Template Generator** findest du die Möglichkeit zum Entfernen über den Knopf mit den drei Punkten.

**ChatGPT:** Das Plugin taucht in den Einstellungen von ChatGPT in der Liste der Plugins nicht auf. Du kommst nur über den ZZA Template Generator dorthin:

1. Wähle in der App **Extras** → **Mit ChatGPT verbinden …** und bestätige die Rückfrage
2. ChatGPT zeigt wieder die Seite des Plugins. Klicke oben rechts auf **Einstellungen**

   ![Die Seite des verbundenen Plugins in der ChatGPT-App, oben rechts die Knöpfe Einstellungen und Jetzt ausprobieren](ki-chatgpt-plugin-einstellungen.png)

3. Klicke auf **Deinstallieren**

![Die Einstellungen des Plugins ZZA Template Generator in der ChatGPT-App, oben rechts der rote Knopf Deinstallieren](ki-chatgpt-plugin-deinstallieren.png)

{% comment %} OFFEN-47: Welche Abos brauchen Claude Desktop und die ChatGPT-App dafür? (Getestet unter Windows mit Claude Pro.) OFFEN-51: Beschriftung zum Entfernen hinter den drei Punkten in Claude. {% endcomment %}

---

## Mit der KI arbeiten

Fragt Claude oder ChatGPT nach, ob es ein Werkzeug des ZZA Template Generators benutzen darf, erlaube es. Ohne diese Erlaubnis kann die KI nichts nachsehen oder ändern.

Lass die App des ZZA Template Generators am besten nebenher laufen. Änderungen an einem Template erscheinen in der Vorschau und im Editor von selbst. Ein neues Template siehst du, sobald du in der App auf **Galerie** klickst.

Beschreibe der KI in normalen Worten, was du möchtest. Sie liest zuerst die Beschreibung des Template-Formats, schaut sich ähnliche Templates an und zeigt dir nach jeder Änderung ein Vorschaubild. Ein paar Beispiele:

- „Bau mir ein Template mit dunkelblauem Hintergrund, weißer Schrift und dem Gleis groß in der rechten oberen Ecke.“
- Foto eines echten Anzeigers in den Chat einfügen: „Bau mir ein Template, das so aussieht.“
- „Nimm das Logo `C:\Users\deinname\Bilder\logo.png` und setz es oben links ins Template.“
- „Mach in `mein-bahnhof-105-v1` die Zielzeile größer und teste mit einem sehr langen Zielnamen.“
- „Zeig bei Verspätung oben einen gelben Hinweisbalken.“
- „Zeig die Halte aus Via untereinander, höchstens fünf, jeden in einer eigenen Zeile.“
- „Zeichne unter dem Ziel die Wagenreihung des nächsten Zugs, Wagen für Wagen mit Abschnitten und Wagennummern, so wie im Template DB V4 5X2.“

> **Hinweis:** Die Wagenreihung kann die KI erst mit der App ab Version **v1.0.48-beta** zeichnen, und der Anzeiger braucht dafür die Firmware **3.3.23-beta** oder neuer. Listen wie die Halte gehen schon mit v1.0.45-beta. Damit die KI bei **DB V4 5X2** nachschauen kann, muss das Template in deinem Ordner `templates` liegen, siehe [Weitere Templates von gen.yuv.de holen](einstieg.md#weitere-templates-von-genyuvde-holen). Wie beides funktioniert, steht unter [Wiederholung](wiederholung.md).

Ist dir etwas nicht recht, sag es einfach: „Die Uhr ist zu klein“, „nimm eine schmalere Schrift“. Am Ende kannst du das Template in der App im Editor weiter verfeinern.

### Beispiel: zwei Designs mit ChatGPT

So sah ein echter Chat mit der ChatGPT-App unter Windows aus, im Bereich **Codex**. Die Sätze sind so eingetippt, wie man eben tippt, nur die Rechtschreibung ist geglättet. Die Antworten von ChatGPT sind leicht gekürzt.

**Ein schlichtes Design mit drei Zügen**

> **Du:** Kennst du den ZZA Template Generator?
>
> **ChatGPT:** Ja. Der ZZA Template Generator erstellt Vorlagen für Zugzielanzeigen, zum Beispiel für Modellbahn-Abfahrtsanzeigen. Was möchtest du damit machen?
>
> **Du:** Erstelle eine einfache schwarz-weiße Anzeige, die nur Abfahrtszeit und Ziel in groß anzeigt.
>
> **ChatGPT:** Fertig: „Schlicht SW 1.05“ zeigt Abfahrtszeit und Ziel groß in Weiß auf Schwarz. Beide Seiten der Anzeige sind gleich gestaltet. Die Vorschau ist auch mit einem langen Ziel geprüft; es bleibt einzeilig, wird dafür aber schmaler gesetzt.
>
> **Du:** Mache es dreispaltig mit zusätzlichem Zug 2 und 3.
>
> **ChatGPT:** Erledigt. Die Anzeige hat jetzt drei Spalten mit Abfahrtszeit und Ziel für Zug 1, 2 und 3. Bei sehr langen Zielen kann Text über die Spaltengrenze laufen.

Zwei Sätze, gut zwei Minuten Arbeit für ChatGPT, und das Template steht in der App:

![Links der Chat in der ChatGPT-App mit den beiden Aufträgen, rechts die Vorschauseite des Templates Schlicht SW 1.05 in der App: drei Spalten mit 10:12 Stuttgart Hbf, 10:24 Würzburg Hbf und 10:31 Gelnhausen in Weiß auf Schwarz, rechts die Felder Abfahrt und Ziel für Zug 1 bis 3](ki-beispiel-schlicht.png)

**Eine Weltzeituhr mit drei analogen Uhren**

Das zweite Beispiel zeigt, wie man sich Schritt für Schritt an ein Design herantastet:

> **Du:** Mache ein neues Template. Und zwar eine Weltzeituhr analog. Drei Ziffernblätter nebeneinander, Titel oben drüber Zug 1 bis 3, und die Uhrzeit soll die aktuelle Zeit mit Zeitverschiebung sein, die über die Verspätung vom Zug eingestellt werden kann.
>
> **ChatGPT:** Das neue Template „Weltzeituhr analog 1.05“ ist angelegt. Es zeigt drei analoge Uhren mit den Titeln „Zug 1“ bis „Zug 3“. Die Verschiebung stellst du in Minuten über zug1.abw, zug2.abw und zug3.abw ein.
>
> **Du:** Die Verspätung soll als Stunde und nicht Minute interpretiert werden. Außerdem sollen die Zielnamen über den Uhren stehen. Als Beispiel hätte ich gerne New York, Berlin und Shenzhen, wobei Berlin 0 Abweichung ist.
>
> **ChatGPT:** Erledigt. Die Beschriftungen über den Uhren lauten New York, Berlin und Shenzhen. abw wird jetzt als Stundenverschiebung interpretiert; die Beispielwerte sind −6, 0 und +7 Stunden. Die Offsets sind feste Werte und passen zu Berlins Winterzeit. Sie ändern sich nicht automatisch bei der Sommerzeit.
>
> **Du:** Ich möchte, dass die Beschriftung aus dem Parameter vonnach genommen wird, um hier voll flexibel zu sein.
>
> **ChatGPT:** Erledigt. Die Beschriftungen kommen jetzt aus zug1.vonnach, zug2.vonnach und zug3.vonnach.
>
> **Du:** Mache die Uhren ein wenig größer und mit weißem Ziffernblatt.
>
> **ChatGPT:** Erledigt. Die drei Uhren sind größer und haben jetzt weiße Zifferblätter mit schwarzen Markierungen und Zeigern.
>
> **Du:** Schiebe alles ein wenig nach oben und ergänze unter den analogen Uhren noch die Zeit im 24-h-Format, Stunde und Minute.
>
> **ChatGPT:** Erledigt. Ich habe Titel und Zifferblätter etwas nach oben gerückt und unter jeder Uhr die digitale Zeit im 24-Stunden-Format ergänzt. Sie verwendet denselben Stunden-Offset wie die analoge Uhr.

![Links der Chat in der ChatGPT-App, rechts die Vorschauseite des Templates Weltzeituhr analog 1.05: auf beiden Displays drei weiße Zifferblätter mit den Namen New York, Berlin und Shenzhen darüber und den Uhrzeiten 08:56, 14:56 und 21:56 darunter; rechts bei Zug 1 bis 3 die Felder Verspätung (Min.) mit -6, 0 und 7 und Ziel mit New York, Berlin und Shenzhen](ki-beispiel-weltzeituhr.png)

> **Tipp:** Die KI darf die Felder deiner Züge für ganz andere Zwecke benutzen. Hier wird aus der Verspätung die Zeitverschiebung in Stunden und aus dem Ziel der Name der Stadt. Die Beschriftung in der Vorschau heißt trotzdem weiter **Verspätung (Min.)**.

> **Tipp:** Als Vorlage kannst du Fotos, Screenshots oder Skizzen einfach in den Chat einfügen oder an die Nachricht anhängen. Die KI sieht sich das Bild an und baut das Design danach nach. Soll ein Bild dagegen unverändert ins Template, etwa ein Logo oder ein Hintergrund, gib es **als Pfad** an. Den kopierst du unter Windows mit einem Rechtsklick auf die Datei und **Als Pfad kopieren**, am Mac mit gedrückter Wahltaste (⌥), Rechtsklick und **… als Pfadname kopieren**. Ein angehängtes Bild kann die KI nur ansehen, die Datei selbst holt sie sich über den Pfad von deinem Computer.

### Namen der Templates

Templates, die die KI anlegt oder umbenennt, bekommen einen Namen, der auf `-105-v1` endet, zum Beispiel `weltzeituhr-105-v1`. Das verlangt die Verbindung zur KI. Einen Namen ohne diese Endung lehnt sie ab, die KI ergänzt sie dann oder fragt nach. Für den Anzeiger selbst zählt nur, dass der Name höchstens 24 Zeichen lang ist. Templates, die du in der App anlegst, brauchen die Endung nicht.

### Schriften

Die KI kann Schriften verwenden, die schon in einem deiner Templates stecken. Eine neue Schrift (TTF- oder OTF-Datei) legst du dafür in einen Ordner `fonts`, den du direkt neben dem Ordner `templates` anlegst. Schriften, die nur auf deinem Computer installiert sind, kann sie nicht nehmen. Mehr zu Schriften steht unter [Texte und Schriften](texte-und-schriften.md).

> **Tipp:** Die KI arbeitet manchmal ungenau oder übersieht etwas. Schau dir das Ergebnis immer in der Vorschau an, am besten auch in der Ansicht **ZZA**. Sie zeigt, wie der Anzeiger selbst das Template zeichnet, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md).

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Windows fragt, mit welcher App die `.mcpb`-Datei geöffnet werden soll | Schließe das Fenster, ohne etwas auszuwählen. Ziehe die Datei stattdessen in Claude auf die Seite **Einstellungen** → **Desktop-App** → **Erweiterungen** → **Verwalten**, siehe [Mit Claude verbinden](#mit-claude-verbinden) |
| Claude oder ChatGPT öffnet sich nicht | Prüfe, ob das Programm auf deinem Computer installiert ist. Die Seite im Browser genügt nicht |
| Claude kennt den ZZA Template Generator nicht | Prüfe unter **Einstellungen** → **Desktop-App** → **Erweiterungen** → **Verwalten**, ob er dort mit **Läuft** steht. Wenn nicht, verbinde die App über **Extras** noch einmal und beginne einen neuen Chat |
| ChatGPT weiß nichts vom ZZA Template Generator | Schalte oben links auf den Bereich **Codex** um und starte einen **Neuen Chat**. Hilft das nicht, öffne über **Extras** → **Mit ChatGPT verbinden …** die Seite des Plugins und prüfe, ob dort noch **Verbinden** steht |
| Das Plugin ist in den Einstellungen von ChatGPT nicht zu finden | Öffne es über **Extras** → **Mit ChatGPT verbinden …**, siehe [Verbindung wieder entfernen](#verbindung-wieder-entfernen) |
| `zza.exe` lässt sich unter Windows nicht ersetzen | Claude oder ChatGPT läuft noch im Hintergrund und benutzt die Datei. Beende das Programm über den Infobereich unten rechts in der Taskleiste, siehe [Claude und ChatGPT ganz beenden](einstieg.md#claude-und-chatgpt-ganz-beenden) |
| Nach dem Verschieben der App geht nichts mehr | Verbinde neu, bei ChatGPT vorher das Plugin deinstallieren, siehe [Gut zu wissen](#gut-zu-wissen) |
| Nach einer neuen Version startet die Verbindung am Mac nicht mehr | Starte die neue App einmal selbst und erlaube sie, siehe [Der erste Start am Mac](einstieg.md#der-erste-start-am-mac). Danach das KI-Programm neu starten |
| ChatGPT zeigt statt der Vorschau nur einen grauen Platzhalter | Das passiert mit älteren Versionen der App. Nimm mindestens **v1.0.53-beta**, starte ChatGPT neu und beginne einen neuen Chat |
| Du hast es mit ChatGPT im Browser versucht | Dort geht es nicht. Nimm die **ChatGPT-App** für den Computer |
| Die KI hat ein Template gebaut, die App zeigt es nicht | Die KI arbeitet im Ordner `templates` direkt neben der App. Prüfe, ob die App, die du startest, und die verbundene App dieselbe ist. Wechsle in der App zur **Galerie** |
| Die KI kann ein Bild über den Pfad nicht öffnen | Nenne den Pfad ohne Anführungszeichen und prüfe ihn auf Tippfehler |
| Die KI schreibt, ein Zeichen sei nicht erlaubt | Der Anzeiger kennt nur Zeichen aus westeuropäischen Sprachen (Latin-1). Ersetze das Zeichen, zum Beispiel einen langen Gedankenstrich durch einen normalen Bindestrich |

---

## Von Hand einrichten (für Fortgeschrittene)

> **Hinweis:** Diesen Abschnitt brauchst du normalerweise nicht. Empfohlen ist der Weg über das Menü **Extras**, siehe [Schritt 2](#schritt-2-mit-claude-oder-chatgpt-verbinden). Von Hand richtest du die Verbindung nur ein, wenn das nicht klappt, wenn deine App das Menü **Extras** noch nicht hat (Versionen vor v1.0.53-beta) oder wenn du ein anderes KI-Programm benutzt.

Richte Claude oder ChatGPT nur auf **einem** Weg ein. Sonst steht der ZZA Template Generator dort doppelt.

### Der Pfad zur App

Das KI-Programm muss wissen, wo die App liegt. Dafür brauchst du den **Pfad**, also die genaue Adresse der Programmdatei auf deinem Computer. Am einfachsten geht es in der App: **Extras** → **Pfad für KI-Programme kopieren** legt ihn fertig in die Zwischenablage. Hat deine App dieses Menü nicht, kopierst du ihn so:

#### Am Mac

`zza.app` sieht aus wie eine Datei, ist am Mac aber ein Ordner. Das eigentliche Programm liegt darin. Der Pfad braucht deshalb noch einen Zusatz am Ende.

1. Öffne im Finder den Ordner, in dem `zza.app` liegt
2. Halte die **Wahltaste** (⌥) gedrückt und klicke mit der rechten Maustaste auf `zza.app`
3. Wähle **„zza.app“ als Pfadname kopieren**
4. Füge den Pfad in ein leeres Dokument von **TextEdit** ein
5. Hänge **direkt dahinter**, ohne Leerzeichen, diesen Zusatz an:

   ```
   /Contents/MacOS/zza
   ```

Das Ergebnis sieht so aus, nur mit deinem Benutzernamen und Ordner:

```
/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza
```

> **Wichtig:** Der Pfad endet auf `/zza`, nicht auf `zza.app`. Fehlt der Zusatz, meldet Claude **Fehlgeschlagen** und „No executable file at …/zza.app“.

#### Unter Windows

1. Öffne im Explorer den Ordner, in dem `zza.exe` liegt
2. Klicke mit der rechten Maustaste auf `zza.exe` und wähle **Als Pfad kopieren**
3. Öffne den **Editor** (Notepad) mit einem leeren Dokument und füge den Pfad dort ein

Das Ergebnis sieht so aus:

```
"C:\Users\deinname\Documents\zza\zza.exe"
```

Windows setzt den Pfad dabei in Anführungszeichen. **Lösche diese beiden Anführungszeichen**, am Anfang und am Ende. Für ChatGPT ist der Pfad damit fertig (so liefert ihn auch das Menü **Extras**):

```
C:\Users\deinname\Documents\zza\zza.exe
```

Für Claude brauchst du ihn zusätzlich mit **doppelten** umgekehrten Schrägstrichen. Das erledigt der Editor für dich:

1. Drücke **Strg + H**. Es öffnet sich das Fenster zum Suchen und Ersetzen
2. Trage bei **Suchen** einen umgekehrten Schrägstrich `\` ein und bei **Ersetzen** zwei: `\\`
3. Klicke auf **Alle ersetzen**

Jetzt sieht der Pfad so aus:

```
C:\\Users\\deinname\\Documents\\zza\\zza.exe
```

> **Hinweis:** Die doppelten Schrägstriche sind kein Tippfehler. In der Einstellungsdatei von Claude bedeutet ein einzelner `\` etwas anderes; erst `\\` steht dort für einen Schrägstrich im Pfad. Mach das Ersetzen nur in diesem leeren Dokument, nicht später in der Einstellungsdatei von Claude.

### Claude über die Einstellungsdatei

Claude bekommt den ZZA Template Generator über eine Einstellungsdatei namens `claude_desktop_config.json`. In ihr steht schon einiges, was Claude selbst hineingeschrieben hat. Du fügst am Ende einen Abschnitt hinzu.

#### Die Einstellungsdatei öffnen

1. Öffne **Claude** und klicke unten links auf deinen Namen, dann auf **Einstellungen**
2. Wähle links ganz unten **Desktop-App**
3. Scrolle rechts ganz nach unten bis **Erweiterungen** und klicke dort auf **Verwalten**
4. Klicke unter **Lokale MCP-Server** auf **Konfiguration bearbeiten**

   ![Die Seite Erweiterungen: oben Keine Erweiterungen installiert, darunter der Abschnitt Lokale MCP-Server mit Keine Server hinzugefügt und dem Knopf Konfiguration bearbeiten](ki-claude-erweiterungen.png)

   Es öffnet sich ein Ordner, in dem die Datei `claude_desktop_config.json` schon ausgewählt ist.

5. **Windows:** Klicke mit der rechten Maustaste auf die Datei und wähle **Im Editor bearbeiten**. **Mac:** Klicke mit der rechten Maustaste auf die Datei und wähle **Öffnen mit** → **TextEdit**

![Der Explorer mit dem Ordner von Claude, die Datei claude_desktop_config.json ist ausgewählt, im Kontextmenü der Eintrag Im Editor bearbeiten](ki-claude-config-datei.png)

#### Den ZZA Template Generator eintragen

Die Datei ist in **JSON** geschrieben, einer Schreibweise für Einstellungen. Ein paar Regeln musst du dafür kennen:

- Jeder Eintrag hat einen Namen und einen Wert, zum Beispiel `"sidebarMode": "epitaxy"`
- Einträge stehen in geschweiften Klammern `{ }` und sind durch **Kommas** getrennt. Hinter dem **letzten** Eintrag in einer Klammer steht **kein** Komma
- Die Datei beginnt mit `{` und endet mit `}`. Alles dazwischen gehört zu dieser äußersten Klammer

Du fügst deinen Abschnitt als letzten Eintrag in diese äußerste Klammer ein:

1. Geh ganz ans Ende der Datei. Die letzte Zeile ist eine einzelne `}`
2. Schau dir die Zeile **darüber** an. Das ist der bisher letzte Eintrag, zum Beispiel `"coworkUserFilesPath": "C:\\Users\\deinname\\Claude"` oder nur eine schließende `}`
3. Setze ans Ende dieser Zeile ein **Komma**
4. Drücke die **Eingabetaste** und füge in die neue Zeile diesen Abschnitt ein:

   ```json
   "mcpServers": {
     "zza": {
       "command": "PFAD",
       "args": ["mcp"]
     }
   }
   ```

5. Ersetze `PFAD` durch den [Pfad der App](#der-pfad-zur-app). Die Anführungszeichen um `PFAD` bleiben stehen
6. Speichere die Datei mit **Strg + S** (Mac: **⌘ + S**)

So sieht das Ende der Datei danach aus, markiert ist alles, was dazugekommen ist, auch das Komma:

![Das Ende der Datei claude_desktop_config.json im Editor: hinter der Zeile coworkUserFilesPath ist ein Komma markiert, darunter der markierte Abschnitt mcpServers mit zza, command und dem Pfad zur zza.exe sowie args mit mcp, ganz unten die schließende Klammer der Datei](ki-claude-config-editor.png)

Als Text, mit einem Pfad unter Windows:

```json
  "coworkUserFilesPath": "C:\\Users\\deinname\\Claude",
  "mcpServers": {
    "zza": {
      "command": "C:\\Users\\deinname\\Documents\\zza\\zza.exe",
      "args": ["mcp"]
    }
  }
}
```

Am Mac sieht die Zeile mit dem Pfad so aus:

```json
      "command": "/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza",
```

> **Wichtig:** Schau dir die Zeile mit `"command"` noch einmal genau an. Zwischen den beiden Anführungszeichen steht nur der Pfad. Hast du den Pfad direkt mit **Als Pfad kopieren** eingefügt, stehen dort doppelte Anführungszeichen wie `""C:\...""`, und Claude kann die Datei nicht lesen. Unter Windows braucht der Pfad außerdem überall `\\` statt `\`.

> **Tipp:** Gibt es in der Datei schon einen Eintrag `"mcpServers"`, weil du schon andere Werkzeuge eingerichtet hast, lege keinen zweiten an. Füge dann nur den Teil von `"zza": {` bis zur passenden `}` innerhalb von `"mcpServers"` ein und trenne ihn mit einem Komma vom Eintrag davor.

> **Hinweis:** In TextEdit am Mac stört die Funktion für „schöne“ Anführungszeichen: Aus `"` wird dann `“`, und Claude kann die Datei nicht mehr lesen. Schalte sie vorher unter **Bearbeiten** → **Ersetzungen** → **Intelligente Anführungszeichen** aus.

#### Claude neu starten und prüfen

1. Starte Claude neu. Unter Windows klickst du dafür unten rechts in der Taskleiste auf das Claude-Symbol (eventuell erst auf den kleinen Pfeil `^`) und wählst **Claude neu starten**. Am Mac beendest du Claude mit **⌘ + Q** und startest es wieder. Nur das Fenster zu schließen reicht nicht
2. Öffne wieder **Einstellungen** → **Desktop-App** → **Erweiterungen** → **Verwalten**

Unter **Lokale MCP-Server** steht jetzt **zza** mit dem grünen Hinweis **Läuft**:

![Die Seite Erweiterungen nach dem Neustart: unter Lokale MCP-Server steht zza mit dem grünen Hinweis Läuft, darunter Befehl mit dem Pfad zur zza.exe, Argumente mit mcp und der Knopf Protokolle anzeigen](ki-claude-zza-laeuft.png)

### ChatGPT über die Einstellungen

In der ChatGPT-App heißen solche Verbindungen **MCPs** und stehen bei den **Plugins**.

1. Öffne die **ChatGPT-App** und dort die **Einstellungen**
2. Wähle links unter **Integrationen** den Eintrag **Plugins**
3. Klicke oben rechts auf **Hinzufügen** und wähle **MCP-Server hinzufügen**

   ![Die Einstellungen der ChatGPT-App mit der Seite Plugins: links unter Integrationen ist Plugins ausgewählt, oben rechts ist das Menü Hinzufügen aufgeklappt mit den Einträgen Plugin erstellen, Marketplace hinzufügen und MCP-Server hinzufügen](ki-chatgpt-plugins.png)

4. Gib als Namen `zza` ein
5. Trage bei **Befehl zum Starten** den [Pfad der App](#der-pfad-zur-app) ein, **ohne** Anführungszeichen, also zum Beispiel `C:\Users\deinname\Documents\zza\zza.exe` oder am Mac `/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza`
6. Trage bei **Argumente** in das erste Feld `mcp` ein
7. Lass die übrigen Felder (**Umgebungsvariablen**, **Arbeitsverzeichnis**) leer und klicke auf **Speichern**

![Das Formular des MCP-Servers zza in der ChatGPT-App: bei Befehl zum Starten steht der Pfad zur zza.exe im entpackten Download-Ordner, bei Argumente steht mcp, die Felder Umgebungsvariablen, Durchreichen von Umgebungsvariablen und Arbeitsverzeichnis sind leer, unten rechts der Knopf Speichern](ki-chatgpt-mcp-server.png)

Auf der Seite **Plugins** steht der Server danach in der Liste, die Zahl hinter **MCPs** ist um eins gestiegen. Klicke oben links auf **Zurück zur App**. Schalte dann oben links auf den Bereich **Codex** um und starte dort einen **Neuen Chat**.

### Nur Mac: die Sperre für heruntergeladene Programme aufheben

Hast du die App schon einmal über **Dennoch öffnen** gestartet, wie im [Einstieg](einstieg.md#der-erste-start-am-mac) beschrieben, brauchst du diesen Schritt normalerweise nicht. Er hilft, wenn das KI-Programm die App trotzdem nicht starten kann.

Ein Programm aus dem Internet darf am Mac zunächst nicht im Hintergrund von einem anderen Programm gestartet werden. Diese Sperre hebst du einmal auf:

1. Öffne das Programm **Terminal** (im Finder unter **Programme** → **Dienstprogramme**)
2. Tippe Folgendes, **mit einem Leerzeichen am Ende**, aber drücke noch nicht die Eingabetaste:

   ```
   xattr -dr com.apple.quarantine
   ```

3. Ziehe `zza.app` aus dem Finder ins Terminal-Fenster. Dahinter erscheint der Pfad der App
4. Drücke die **Eingabetaste**. Kommt keine Meldung, hat es geklappt

Das musst du nach jedem Herunterladen einer neuen Version wiederholen.

### Wenn es beim Einrichten von Hand hakt

| Problem | Lösung |
|---|---|
| **zza** steht nicht unter **Lokale MCP-Server** | Meist enthält die Datei `claude_desktop_config.json` einen Schreibfehler, und Claude kann sie nicht lesen. Prüfe: Komma hinter dem bisher letzten Eintrag? Keine doppelten Anführungszeichen `""` um den Pfad? Unter Windows `\\` statt `\` im Pfad? Nur gerade Anführungszeichen `"`, keine geschwungenen? Speichern nicht vergessen und Claude danach neu starten. Vergleiche das Ende der Datei mit dem Bild unter [Den ZZA Template Generator eintragen](#den-zza-template-generator-eintragen) |
| **zza** steht da, aber nicht mit **Läuft** | Klicke bei **zza** auf **Protokolle anzeigen**. Häufigste Ursachen: Der Pfad stimmt nicht (Tippfehler, App inzwischen verschoben) oder am Mac greift noch [die Sperre](#nur-mac-die-sperre-für-heruntergeladene-programme-aufheben). Am Mac muss der Pfad auf `/Contents/MacOS/zza` enden |
| Claude meldet „No executable file at …/zza.app“ | Dem Pfad fehlt das Ende. Hänge in der Datei `claude_desktop_config.json` hinter `zza.app` noch `/Contents/MacOS/zza` an, speichere und starte Claude neu, siehe [Der Pfad zur App](#der-pfad-zur-app) |
