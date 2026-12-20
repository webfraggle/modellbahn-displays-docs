---
title: Templates mit KI bauen (Claude und ChatGPT)
layout: anleitung
parent: ZZA Template Generator
nav_order: 11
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

> **Hinweis:** Die KI sieht alles, was du ihr gibst: deine Beschreibung, die Dateien deiner Templates und die Bilder, die du ihr nennst. Ändern kann sie über diese Verbindung nur Dateien im Ordner `templates`. Außerhalb davon liest sie nur Bilder (PNG oder JPG), deren Pfad sie kennt, normalerweise weil du ihn ihr genannt hast.

Was die KI baut, ist ein ganz normales Template. Du siehst es in der Galerie der App, kannst es im Editor weiter bearbeiten und wie gewohnt [exportieren](exportieren.md).

---

## Was du brauchst

- die App des ZZA Template Generators, entpackt an ihrem festen Platz, siehe [Einstieg](einstieg.md#die-app-herunterladen-und-starten). Starte sie vorher einmal, damit dein Computer sie kennt
- eines der beiden KI-Programme **für den Computer** (nicht die Seite im Browser):
  - **Claude Desktop** von Anthropic, zu bekommen unter [claude.ai/download](https://claude.ai/download), mit einem Konto bei Claude
  - die **ChatGPT-App** für Mac oder Windows von OpenAI, mit einem Konto bei ChatGPT

> **Tipp:** Mit Claude ist die Einrichtung erprobt. Die Verbindung mit ChatGPT ist neuer und funktioniert noch nicht überall zuverlässig, siehe [Einrichten in ChatGPT](#einrichten-in-chatgpt).

{% comment %} OFFEN-47: Welche Abos brauchen Claude Desktop und die ChatGPT-App für einen lokalen MCP-Server? (Claude: vermutlich auch das kostenlose Konto; ChatGPT: laut Berichten Plus oder Pro, offiziell nicht belegt.) {% endcomment %}

---

## Schritt 1: den Pfad zur App kopieren

Das KI-Programm muss wissen, wo die App liegt. Dafür brauchst du den **Pfad**, also die genaue Adresse der Programmdatei auf deinem Computer.

### Am Mac

Am Mac steckt das eigentliche Programm **in** `zza.app`, im Unterordner `Contents/MacOS`.

1. Öffne im Finder den Ordner, in dem `zza.app` liegt
2. Halte die **Wahltaste** (⌥) gedrückt und klicke mit der rechten Maustaste auf `zza.app`
3. Wähle **„zza.app“ als Pfadname kopieren**
4. Füge den Pfad in ein leeres Dokument von **TextEdit** ein und hänge hinten `/Contents/MacOS/zza` an

Das Ergebnis sieht so aus, nur mit deinem Benutzernamen und Ordner:

```
/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza
```

### Unter Windows

1. Öffne im Explorer den Ordner, in dem `zza.exe` liegt
2. Halte die **Umschalttaste** gedrückt und klicke mit der rechten Maustaste auf `zza.exe`
3. Wähle **Als Pfad kopieren**
4. Füge den Pfad in ein leeres Dokument im **Editor** (Notepad) ein

Das Ergebnis sieht so aus:

```
"C:\Users\deinname\Documents\zza\zza.exe"
```

Für Claude brauchst du ihn gleich in einer etwas anderen Schreibweise: ohne die Anführungszeichen und mit **doppelten** umgekehrten Schrägstrichen:

```
C:\\Users\\deinname\\Documents\\zza\\zza.exe
```

> **Hinweis:** Die doppelten Schrägstriche sind kein Tippfehler. In der Einstellungsdatei von Claude bedeutet ein einzelner `\` etwas anderes; erst `\\` steht für einen normalen Schrägstrich im Pfad.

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

### Die Einstellungsdatei öffnen

1. Öffne **Claude Desktop**
2. Öffne die **Einstellungen** (am Mac im Menü **Claude**, unter Windows über das Menü oben links)
3. Wähle links **Entwickler**
4. Klicke auf **Konfiguration bearbeiten**

Es öffnet sich ein Ordner mit der Datei `claude_desktop_config.json`. Öffne sie mit **TextEdit** (Mac) oder dem **Editor** (Windows).

{% comment %} OFFEN-48: Beschriftungen in Claude Desktop mit deutscher Oberfläche prüfen (Einstellungen → Entwickler → Konfiguration bearbeiten; englisch: Settings → Developer → Edit Config). {% endcomment %}

### Den ZZA Template Generator eintragen

Ist die Datei leer oder steht darin nur `{}`, ersetze den ganzen Inhalt durch den folgenden Text. Setze an der Stelle von `PFAD` deinen Pfad aus Schritt 1 ein, die Anführungszeichen drumherum bleiben stehen.

**Am Mac:**

```json
{
  "mcpServers": {
    "zza": {
      "command": "/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza",
      "args": ["mcp"]
    }
  }
}
```

**Unter Windows:**

```json
{
  "mcpServers": {
    "zza": {
      "command": "C:\\Users\\deinname\\Documents\\zza\\zza.exe",
      "args": ["mcp"]
    }
  }
}
```

Speichere die Datei.

> **Tipp:** Steht in der Datei schon etwas anderes, zum Beispiel weil du bereits andere Werkzeuge eingerichtet hast, ersetze nicht alles. Füge nur den Block ab `"zza":` bis zur passenden schließenden Klammer `}` innerhalb von `"mcpServers"` ein und trenne ihn mit einem Komma vom Eintrag davor. Gibt es noch keinen Abschnitt `"mcpServers"`, füge ihn mit einem Komma hinter dem letzten Eintrag der obersten Ebene ein.

> **Hinweis:** In TextEdit am Mac stört die Funktion für „schöne“ Anführungszeichen: Aus `"` wird dann `“`, und Claude kann die Datei nicht mehr lesen. Schalte sie vorher unter **Bearbeiten** → **Ersetzungen** → **Intelligente Anführungszeichen** aus, oder stelle mit **Format** → **In reinen Text umwandeln** auf reinen Text um.

### Claude neu starten und prüfen

1. Beende Claude **vollständig**: am Mac mit **Claude** → **Claude beenden** (oder ⌘Q), unter Windows über das Claude-Symbol unten rechts in der Taskleiste und **Beenden**. Nur das Fenster zu schließen reicht nicht
2. Starte Claude wieder
3. Klicke unten im Eingabefeld auf das Symbol für Werkzeuge und Verbindungen. Dort muss **zza** stehen

Steht dort **zza**, ist alles bereit. Weiter geht es unter [Mit der KI arbeiten](#mit-der-ki-arbeiten).

{% comment %} OFFEN-49: Unter Windows praktisch prüfen: Startet Claude Desktop die zza.exe (Programm für die Fensteroberfläche) als MCP-Server? Laut Generator-Doku noch nicht geprüft. Außerdem: Wo genau zeigt Claude Desktop die verbundenen Werkzeuge (Symbol und Beschriftung im Eingabefeld)? {% endcomment %}

---

## Einrichten in ChatGPT

> **Hinweis:** Die ChatGPT-App kann solche Verbindungen erst seit Kurzem einrichten. Nach Berichten anderer Nutzer erkennt sie die Werkzeuge zwar, bietet sie in einem normalen Chat aber nicht immer an, vor allem unter Windows. Klappt es bei dir nicht, nimm Claude. Die Seite von ChatGPT im Browser kann gar keine Programme auf deinem Computer verwenden.

1. Öffne die **ChatGPT-App** auf deinem Computer
2. Öffne die **Einstellungen** und wähle **MCP servers**
3. Klicke auf **Add server**
4. Gib als Namen `zza` ein
5. Wähle als Art **STDIO**
6. Trage als Befehl (Command) deinen Pfad aus Schritt 1 ein, und zwar **ohne** Anführungszeichen und mit **einfachen** Schrägstrichen, also zum Beispiel `C:\Users\deinname\Documents\zza\zza.exe` oder `/Users/deinname/Documents/zza/zza.app/Contents/MacOS/zza`
7. Trage als Argument `mcp` ein
8. Speichere und klicke auf **Restart**

Starte danach einen neuen Chat und frage: „Welche Werkzeuge von zza stehen dir zur Verfügung?“ Zählt ChatGPT Werkzeuge wie `list_templates` oder `render_preview` auf, steht die Verbindung.

{% comment %} OFFEN-50: Einrichtung in der ChatGPT-App am Mac und unter Windows praktisch prüfen. Beschriftungen (Settings → MCP servers → Add server, STDIO, Restart) stammen aus der Hilfe von OpenAI und Berichten, nicht aus eigener Ansicht; gibt es eine deutsche Oberfläche? Gibt es ein eigenes Feld für Argumente? Funktionieren die Werkzeuge in einem normalen Chat (bekanntes Problem: github.com/openai/codex/issues/38162)? Welches Abo ist nötig? {% endcomment %}

---

## Mit der KI arbeiten

Lass die App des ZZA Template Generators am besten nebenher laufen. Was die KI ändert, erscheint dort von selbst: neue Templates in der Galerie, Änderungen in der Vorschau.

Beschreibe der KI in normalen Worten, was du möchtest. Sie liest zuerst die Beschreibung des Template-Formats, schaut sich ähnliche Templates an und zeigt dir nach jeder Änderung ein Vorschaubild. Ein paar Beispiele:

- „Bau mir ein Template mit dunkelblauem Hintergrund, weißer Schrift und dem Gleis groß in der rechten oberen Ecke.“
- „Hier ist ein Foto von einem echten Anzeiger: `C:\Users\deinname\Bilder\anzeiger.jpg`. Bau daraus ein Template.“
- „Mach in `mein-bahnhof-105-v1` die Zielzeile größer und teste mit einem sehr langen Zielnamen.“
- „Zeig bei Verspätung oben einen gelben Hinweisbalken.“

Ist dir etwas nicht recht, sag es einfach: „Die Uhr ist zu klein“, „nimm eine schmalere Schrift“. Am Ende kannst du das Template in der App im Editor weiter verfeinern.

> **Wichtig:** Gib Fotos und Bilder **als Pfad** an, so wie in Schritt 1 beschrieben, und hänge sie nicht an die Nachricht an. Ein angehängtes Bild kann die KI zwar sehen, aber nicht zuverlässig in dein Template übernehmen. Den Pfad holt sie sich direkt von deinem Computer.

### Namen der Templates

Der Name eines Templates muss auf `-105-v1` enden und darf höchstens 24 Zeichen lang sein, sonst kann der Anzeiger es nicht installieren. Fehlt die Endung, ergänzt die KI sie oder fragt nach. Einen zu langen Namen kürzt du später in der App mit **Umbenennen** oder lässt es die KI machen.

### Schriften

Die KI kann Schriften verwenden, die schon in einem deiner Templates stecken. Eine neue Schrift (TTF- oder OTF-Datei) legst du dafür in einen Ordner `fonts`, den du direkt neben dem Ordner `templates` anlegst. Schriften, die nur auf deinem Computer installiert sind, kann sie nicht nehmen. Mehr zu Schriften steht unter [Texte und Schriften](texte-und-schriften.md).

> **Tipp:** Die KI arbeitet manchmal ungenau oder übersieht etwas. Schau dir das Ergebnis immer in der Vorschau an, am besten auch in der Ansicht **ZZA**. Sie zeigt, wie der Anzeiger selbst das Template zeichnet, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md).

---

## Problembehebung

| Problem | Lösung |
|---|---|
| **zza** erscheint in Claude nicht | Beende Claude vollständig und starte es neu. Prüfe in `claude_desktop_config.json` den Pfad, die Anführungszeichen (gerade `"`, keine geschwungenen) und die Kommas. Unter Windows braucht der Pfad doppelte `\\` |
| Claude meldet, dass der Server **zza** nicht starten konnte | Am Mac: Hebe die Sperre für heruntergeladene Programme auf, siehe [Schritt 2](#schritt-2-nur-mac-die-sperre-für-heruntergeladene-programme-aufheben). Prüfe, ob der Pfad am Mac auf `/Contents/MacOS/zza` endet. Genauere Hinweise stehen in der Protokolldatei: am Mac `~/Library/Logs/Claude/mcp-server-zza.log`, unter Windows `%APPDATA%\Claude\logs\mcp-server-zza.log` |
| ChatGPT zeigt die Werkzeuge von zza nicht | Klicke in den Einstellungen unter **MCP servers** auf **Restart** und starte einen neuen Chat. Klappt es weiterhin nicht, liegt es vermutlich an der ChatGPT-App selbst. Nimm dann Claude |
| Die KI hat ein Template gebaut, die App zeigt es nicht | Die KI arbeitet im Ordner `templates` direkt neben der App. Prüfe, ob die App, die du startest, und der eingetragene Pfad zur selben App gehören. Wechsle in der App zur **Galerie** |
| Die KI kann ein Foto nicht öffnen | Nenne den Pfad ohne Anführungszeichen und prüfe ihn auf Tippfehler |
| Die KI schreibt, ein Zeichen sei nicht erlaubt | Der Anzeiger kennt nur Zeichen aus westeuropäischen Sprachen (Latin-1). Ersetze das Zeichen, zum Beispiel einen langen Gedankenstrich durch einen normalen Bindestrich |
| Nach einer neuen Version der App startet **zza** nicht mehr | Am Mac die Sperre noch einmal aufheben, siehe [Schritt 2](#schritt-2-nur-mac-die-sperre-für-heruntergeladene-programme-aufheben). Liegt die neue Version an einem anderen Ort, trage den neuen Pfad ein |
