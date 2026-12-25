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

Diese Verbindung heißt in den KI-Programmen **MCP-Server** (MCP steht für „Model Context Protocol“). Den Begriff brauchst du nur, um die richtige Stelle in den Einstellungen zu finden.

> **Hinweis:** Die KI sieht alles, was du ihr gibst: deine Beschreibung, die Dateien deiner Templates und die Bilder, die du ihr nennst. Ändern kann sie über diese Verbindung nur Dateien im Ordner `templates`. Außerhalb davon liest sie nur Bilder (PNG oder JPG), deren Pfad sie kennt, normalerweise weil du ihn ihr genannt hast, und Schriften aus dem Ordner `fonts` neben dem Ordner `templates`.

Was die KI baut, ist ein ganz normales Template. Du siehst es in der Galerie der App, kannst es im Editor weiter bearbeiten und wie gewohnt [exportieren](exportieren.md).

---

## Was du brauchst

- die App des ZZA Template Generators, entpackt an ihrem festen Platz, siehe [Einstieg](einstieg.md#die-app-herunterladen-und-starten). Starte sie vorher einmal, damit dein Computer sie kennt
- eines der beiden KI-Programme **für den Computer** (nicht die Seite im Browser):
  - **Claude Desktop** von Anthropic, zu bekommen unter [claude.ai/download](https://claude.ai/download), mit einem Konto bei Claude
  - die **ChatGPT-App** von OpenAI für Mac oder Windows, mit einem Konto bei ChatGPT. Die Seite von ChatGPT im Browser kann keine Programme auf deinem Computer verwenden

> **Tipp:** Unter Windows ist die Einrichtung mit der ChatGPT-App erprobt, die beiden Beispiele weiter unten sind damit entstanden.

{% comment %} OFFEN-47: Welche Abos brauchen Claude Desktop und die ChatGPT-App für einen lokalen MCP-Server? (Claude: vermutlich auch das kostenlose Konto; ChatGPT: mit welchem Abo wurde getestet?) Wo gibt es die ChatGPT-App zum Herunterladen (Adresse)? {% endcomment %}

---

## Schritt 1: den Pfad zur App kopieren

Das KI-Programm muss wissen, wo die App liegt. Dafür brauchst du den **Pfad**, also die genaue Adresse der Programmdatei auf deinem Computer.

### Zuerst: ein fester Ordner für die App

Der entpackte Ordner trägt die Versionsnummer im Namen, zum Beispiel `zza-windows-x64-v1.0.45-beta`. Damit würde sich der Pfad mit jeder neuen Version ändern. Gib der App deshalb einen eigenen Ordner **ohne** Versionsnummer:

1. Lege in **Dokumente** einen Ordner `zza` an
2. Verschiebe die App (`zza.app` am Mac, `zza.exe` unter Windows) in diesen Ordner
3. Verschiebe den Ordner `templates` direkt daneben

Bei einer neuen Version beendest du Claude oder ChatGPT, ersetzt nur die App in diesem Ordner und startest das KI-Programm wieder. Deine Templates bleiben liegen, und der Pfad bleibt gleich.

### Am Mac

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

### Unter Windows

1. Öffne im Explorer den Ordner, in dem `zza.exe` liegt
2. Klicke mit der rechten Maustaste auf `zza.exe` und wähle **Als Pfad kopieren**
3. Öffne den **Editor** (Notepad) mit einem leeren Dokument und füge den Pfad dort ein

Das Ergebnis sieht so aus:

```
"C:\Users\deinname\Documents\zza\zza.exe"
```

Windows setzt den Pfad dabei in Anführungszeichen. **Lösche diese beiden Anführungszeichen**, am Anfang und am Ende. Für ChatGPT ist der Pfad damit fertig:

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

---

## Schritt 2 (nur Mac): die Sperre für heruntergeladene Programme aufheben

Ein Programm aus dem Internet darf am Mac zunächst nicht im Hintergrund von einem anderen Programm gestartet werden. Diese Sperre hebst du einmal auf:

1. Öffne das Programm **Terminal** (im Finder unter **Programme** → **Dienstprogramme**)
2. Tippe Folgendes, **mit einem Leerzeichen am Ende**, aber drücke noch nicht die Eingabetaste:

   ```
   xattr -dr com.apple.quarantine
   ```

3. Ziehe `zza.app` aus dem Finder ins Terminal-Fenster. Dahinter erscheint der Pfad der App
4. Drücke die **Eingabetaste**. Kommt keine Meldung, hat es geklappt

Das musst du nach jedem Herunterladen einer neuen Version wiederholen.

---

## Einrichten in Claude

Claude bekommt den ZZA Template Generator über eine Einstellungsdatei namens `claude_desktop_config.json`. In ihr steht schon einiges, was Claude selbst hineingeschrieben hat. Du fügst am Ende einen Abschnitt hinzu.

### Die Einstellungsdatei öffnen

1. Öffne **Claude** und klicke unten links auf deinen Namen, dann auf **Einstellungen**
2. Wähle links ganz unten **Desktop-App**
3. Scrolle rechts ganz nach unten bis **Erweiterungen** und klicke dort auf **Verwalten**

![Die Einstellungen von Claude: links ist Desktop-App ausgewählt, rechts ganz unten der Eintrag Erweiterungen mit dem Knopf Verwalten](ki-claude-einstellungen.png)

4. Klicke unter **Lokale MCP-Server** auf **Konfiguration bearbeiten**

![Die Seite Erweiterungen: oben Keine Erweiterungen installiert, darunter der Abschnitt Lokale MCP-Server mit Keine Server hinzugefügt und dem Knopf Konfiguration bearbeiten](ki-claude-erweiterungen.png)

Es öffnet sich ein Ordner, in dem die Datei `claude_desktop_config.json` schon ausgewählt ist.

5. **Windows:** Klicke mit der rechten Maustaste auf die Datei und wähle **Im Editor bearbeiten**. **Mac:** Klicke mit der rechten Maustaste auf die Datei und wähle **Öffnen mit** → **TextEdit**

![Der Explorer mit dem Ordner von Claude, die Datei claude_desktop_config.json ist ausgewählt, im Kontextmenü der Eintrag Im Editor bearbeiten](ki-claude-config-datei.png)

{% comment %} OFFEN-48: Am Mac prüfen: gleicher Weg (Name unten links → Einstellungen → Desktop-App → Erweiterungen → Verwalten → Konfiguration bearbeiten)? Öffnet sich dort der Finder mit der Datei? {% endcomment %}

### Den ZZA Template Generator eintragen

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

5. Ersetze `PFAD` durch deinen Pfad aus [Schritt 1](#schritt-1-den-pfad-zur-app-kopieren). Die Anführungszeichen um `PFAD` bleiben stehen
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

### Claude neu starten und prüfen

1. Starte Claude neu. Unter Windows klickst du dafür unten rechts in der Taskleiste auf das Claude-Symbol (eventuell erst auf den kleinen Pfeil `^`) und wählst **Claude neu starten**. Am Mac beendest du Claude mit **⌘ + Q** und startest es wieder. Nur das Fenster zu schließen reicht nicht
2. Öffne wieder **Einstellungen** → **Desktop-App** → **Erweiterungen** → **Verwalten**

Unter **Lokale MCP-Server** steht jetzt **zza** mit dem grünen Hinweis **Läuft**:

![Die Seite Erweiterungen nach dem Neustart: unter Lokale MCP-Server steht zza mit dem grünen Hinweis Läuft, darunter Befehl mit dem Pfad zur zza.exe, Argumente mit mcp und der Knopf Protokolle anzeigen](ki-claude-zza-laeuft.png)

Zum Ausprobieren fragst du in einem neuen Chat: „Welche Templates gibt es im ZZA Template Generator?“ Claude zeigt dann kurz **Tools geladen, zza verwendet** an und zählt die Templates aus deinem Ordner `templates` auf:

![Ein Chat in Claude: auf die Frage Welche Templates gibt es im zza generator antwortet Claude nach dem Hinweis Tools geladen, zza verwendet mit einer Tabelle der drei Templates schlicht-105-v1, weltzeit-105-v1 und zza-default-105-v1 mit Titel und Beschreibung](ki-claude-test.png)

Weiter geht es unter [Mit der KI arbeiten](#mit-der-ki-arbeiten).

{% comment %} OFFEN-49: Am Mac prüfen: Taskleisten-Weg entfällt, ⌘Q und neu starten genügt? {% endcomment %}

---

## Einrichten in ChatGPT

In der ChatGPT-App heißen solche Verbindungen **MCPs** und stehen bei den **Plugins**.

1. Öffne die **ChatGPT-App** und dort die **Einstellungen**
2. Wähle links unter **Integrationen** den Eintrag **Plugins**
3. Klicke oben rechts auf **Hinzufügen** und wähle **MCP-Server hinzufügen**

![Die Einstellungen der ChatGPT-App mit der Seite Plugins: links unter Integrationen ist Plugins ausgewählt, oben rechts ist das Menü Hinzufügen aufgeklappt mit den Einträgen Plugin erstellen, Marketplace hinzufügen und MCP-Server hinzufügen](ki-chatgpt-plugins.png)

4. Gib als Namen `zza` ein
5. Trage bei **Befehl zum Starten** deinen Pfad aus Schritt 1 ein, **ohne** Anführungszeichen, also zum Beispiel `C:\Users\deinname\Documents\zza\zza.exe` oder am Mac `/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza`
6. Trage bei **Argumente** in das erste Feld `mcp` ein
7. Lass die übrigen Felder (**Umgebungsvariablen**, **Arbeitsverzeichnis**) leer und klicke auf **Speichern**

![Das Formular des MCP-Servers zza in der ChatGPT-App: bei Befehl zum Starten steht der Pfad zur zza.exe im entpackten Download-Ordner, bei Argumente steht mcp, die Felder Umgebungsvariablen, Durchreichen von Umgebungsvariablen und Arbeitsverzeichnis sind leer, unten rechts der Knopf Speichern](ki-chatgpt-mcp-server.png)

Auf der Seite **Plugins** steht der Server danach in der Liste, die Zahl hinter **MCPs** ist um eins gestiegen. Klicke oben links auf **Zurück zur App**. Schalte oben links auf den Bereich **Codex** um und starte dort einen **Neuen Chat**.

> **Hinweis:** Codex ist ein Teil der ChatGPT-App, gedacht für Arbeiten, bei denen ChatGPT Programme auf deinem Computer benutzt. Im normalen Chat-Bereich stehen die Werkzeuge des ZZA Template Generators nach Berichten anderer Nutzer nicht zuverlässig zur Verfügung. Bleib deshalb für Templates im Bereich **Codex**.

> **Tipp:** Ob die Verbindung steht, siehst du am schnellsten mit der Frage „Welche Templates liegen in meinem ZZA Template Generator?“. Zählt ChatGPT die Templates aus deinem Ordner `templates` auf, kann es losgehen.

{% comment %} OFFEN-50: (1) Wie öffnet man die Einstellungen der ChatGPT-App (Menü, Tastenkürzel)? (2) Wie sieht das Formular beim ersten Anlegen aus: Feld für den Namen, Auswahl der Server-Art (STDIO)? Der Screenshot zeigt nur das Formular zum Ändern („Zza MCP aktualisieren“). (3) Am Mac prüfen. (4) Lassen sich die Werte am Anzeiger so eingeben (negative Verspätung -6 für die Weltzeituhr)? (5) Fragt ChatGPT vor dem Benutzen der Werkzeuge nach einer Erlaubnis (Feld „Für mich genehmigen“ im Eingabefeld)? (6) Die Beispiel-Chats liefen im Bereich „Codex“ (oben links in der App, seit Juli 2026 Teil der ChatGPT-App). Wie genau schaltet man um (Beschriftung)? Funktioniert es auch im normalen Chat (bekanntes Problem: github.com/openai/codex/issues/38162)? {% endcomment %}

---

## Mit der KI arbeiten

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

> **Tipp:** Als Vorlage kannst du Fotos, Screenshots oder Skizzen einfach in den Chat einfügen oder an die Nachricht anhängen. Die KI sieht sich das Bild an und baut das Design danach nach. Soll ein Bild dagegen unverändert ins Template, etwa ein Logo oder ein Hintergrund, gib es **als Pfad** an, so wie in Schritt 1 beschrieben. Ein angehängtes Bild kann die KI nur ansehen, die Datei selbst holt sie sich über den Pfad von deinem Computer.

### Namen der Templates

Templates, die die KI anlegt oder umbenennt, bekommen einen Namen, der auf `-105-v1` endet, zum Beispiel `weltzeituhr-105-v1`. Das verlangt die Verbindung zur KI. Einen Namen ohne diese Endung lehnt sie ab, die KI ergänzt sie dann oder fragt nach. Für den Anzeiger selbst zählt nur, dass der Name höchstens 24 Zeichen lang ist. Templates, die du in der App anlegst, brauchen die Endung nicht.

### Schriften

Die KI kann Schriften verwenden, die schon in einem deiner Templates stecken. Eine neue Schrift (TTF- oder OTF-Datei) legst du dafür in einen Ordner `fonts`, den du direkt neben dem Ordner `templates` anlegst. Schriften, die nur auf deinem Computer installiert sind, kann sie nicht nehmen. Mehr zu Schriften steht unter [Texte und Schriften](texte-und-schriften.md).

> **Tipp:** Die KI arbeitet manchmal ungenau oder übersieht etwas. Schau dir das Ergebnis immer in der Vorschau an, am besten auch in der Ansicht **ZZA**. Sie zeigt, wie der Anzeiger selbst das Template zeichnet, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md).

---

## Problembehebung

| Problem | Lösung |
|---|---|
| **zza** steht nicht unter **Lokale MCP-Server** | Meist enthält die Datei `claude_desktop_config.json` einen Schreibfehler, und Claude kann sie nicht lesen. Prüfe: Komma hinter dem bisher letzten Eintrag? Keine doppelten Anführungszeichen `""` um den Pfad? Unter Windows `\\` statt `\` im Pfad? Nur gerade Anführungszeichen `"`, keine geschwungenen? Speichern nicht vergessen und Claude danach neu starten. Vergleiche das Ende der Datei mit dem Bild unter [Den ZZA Template Generator eintragen](#den-zza-template-generator-eintragen) |
| **zza** steht da, aber nicht mit **Läuft** | Klicke bei **zza** auf **Protokolle anzeigen**. Häufigste Ursachen: Der Pfad stimmt nicht (Tippfehler, App inzwischen verschoben) oder am Mac fehlt [Schritt 2](#schritt-2-nur-mac-die-sperre-für-heruntergeladene-programme-aufheben). Am Mac muss der Pfad auf `/Contents/MacOS/zza` enden |
| Claude meldet „No executable file at …/zza.app“ | Dem Pfad fehlt das Ende. Hänge in der Datei `claude_desktop_config.json` hinter `zza.app` noch `/Contents/MacOS/zza` an, speichere und starte Claude neu, siehe [Schritt 1](#am-mac) |
| ChatGPT weiß nichts vom ZZA Template Generator | Schalte oben links auf den Bereich **Codex** um. Prüfe in den Einstellungen unter **Plugins**, ob **zza** in der Liste steht und eingeschaltet ist. Öffne den Eintrag und prüfe **Befehl zum Starten** (ohne Anführungszeichen) und **Argumente** (`mcp`). Starte danach einen **Neuen Chat** |
| Du hast es mit ChatGPT im Browser versucht | Dort geht es nicht. Nimm die **ChatGPT-App** für den Computer |
| Die KI hat ein Template gebaut, die App zeigt es nicht | Die KI arbeitet im Ordner `templates` direkt neben der App. Prüfe, ob die App, die du startest, und der eingetragene Pfad zur selben App gehören. Wechsle in der App zur **Galerie** |
| Die KI kann ein Bild über den Pfad nicht öffnen | Nenne den Pfad ohne Anführungszeichen und prüfe ihn auf Tippfehler |
| Die KI schreibt, ein Zeichen sei nicht erlaubt | Der Anzeiger kennt nur Zeichen aus westeuropäischen Sprachen (Latin-1). Ersetze das Zeichen, zum Beispiel einen langen Gedankenstrich durch einen normalen Bindestrich |
| Nach einer neuen Version der App startet **zza** nicht mehr | Am Mac die Sperre noch einmal aufheben, siehe [Schritt 2](#schritt-2-nur-mac-die-sperre-für-heruntergeladene-programme-aufheben). Liegt die neue Version an einem anderen Ort, trage den neuen Pfad ein, oder ersetze nur die App im bisherigen Ordner, siehe [Schritt 1](#zuerst-ein-fester-ordner-für-die-app) |
