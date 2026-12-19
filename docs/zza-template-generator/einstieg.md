---
title: "Einstieg: die App herunterladen und starten"
layout: anleitung
parent: ZZA Template Generator
nav_order: 1
---

# Einstieg: die App herunterladen und starten

Der ZZA Template Generator ist ein Programm für deinen Computer, mit dem du Templates für den Zugzielanzeiger baust und änderst. Diese Seite zeigt, wo du das Programm bekommst, wie du es zum ersten Mal startest und wo deine Templates liegen.

> **Vorabversion:** Der ZZA Template Generator ist noch nicht veröffentlicht. Beschriftungen und Abläufe können sich bis dahin noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Was der ZZA Template Generator kann

Ein Template legt fest, wie die Displays eines Gleises aussehen: Hintergrund, Bilder, Schriften und an welcher Stelle Uhrzeit, Ziel, Zugnummer oder Hinweis stehen. Die Angaben der Züge kommen später von deinem Anzeiger, das Template bestimmt nur die Form.

Den ZZA Template Generator gibt es in zwei Fassungen:

- **Die App für deinen Computer** (Mac oder Windows). Mit ihr baust und änderst du Templates. Sie enthält den Editor, um den es in diesem Bereich geht. Du brauchst dafür kein Internet
- **Die Seite [gen.yuv.de](https://gen.yuv.de)** im Internet. Sie zeigt alle fertigen Templates in einer Galerie. Dort lädst du Templates herunter, ändern kannst du sie dort aber nicht

Wie du ein fertiges Template von gen.yuv.de auf den Anzeiger bringst, steht unter [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md). Für eigene Templates brauchst du die App.

---

## Die App herunterladen und starten

Die App gibt es unter [www.modellbahn-displays.de/downloads](https://www.modellbahn-displays.de/downloads/). Dort stehen drei ZIP-Dateien, eine für jede Art von Computer:

| Dein Computer | Datei |
|---|---|
| Mac mit Apple-Chip (M1, M2 und neuer) | `zza-macos-arm64-…zip` |
| Mac mit Intel-Prozessor | `zza-macos-intel-…zip` |
| Windows-PC | `zza-windows-x64-…zip` |

Am Ende des Dateinamens steht die Version, zum Beispiel `zza-windows-x64-v1.0.42-beta.zip`. Nimm die neueste.

> **Tipp:** Welchen Chip dein Mac hat, siehst du im Apple-Menü oben links unter **Über diesen Mac**. Steht dort „Chip“ mit Apple M…, nimm die Datei mit `arm64`, steht dort „Prozessor“ mit Intel, die Datei mit `intel`.

1. Lade die passende ZIP-Datei herunter
2. Entpacke sie. Am Mac genügt ein Doppelklick auf die Datei, unter Windows klickst du mit der rechten Maustaste darauf und wählst **Alle extrahieren …**
3. Lege den entpackten Ordner an einen Platz, an dem er bleiben darf, zum Beispiel in deinen Ordner **Dokumente**

Im Ordner liegen:

- das Programm: am Mac `zza.app`, unter Windows `zza.exe`
- der Ordner `templates` mit deinen Templates (mehr dazu weiter unten)
- `README.txt` mit einer Kurzanleitung und `THIRD_PARTY_NOTICES.txt` mit den Lizenzen der enthaltenen Bausteine

### Der erste Start am Mac

Der Mac kennt die App noch nicht und warnt beim ersten Start. So öffnest du sie trotzdem:

1. Klicke mit der **rechten Maustaste** auf `zza.app`
2. Wähle **Öffnen**
3. Bestätige die Rückfrage mit **Öffnen**

Ab dem zweiten Start genügt ein Doppelklick.

{% comment %} OFFEN-40: Am Mac mit der heruntergeladenen ZIP-Datei prüfen. (1) Seit macOS 15 (Sequoia) öffnet Rechtsklick → Öffnen nicht signierte Apps nicht mehr; der Weg führt dann über Systemeinstellungen → Datenschutz & Sicherheit → „Dennoch öffnen“. Welcher Weg gilt für die ausgelieferte App, mit welchen Beschriftungen? (2) Findet die App ihren Ordner „templates“, wenn sie direkt im entpackten Download-Ordner gestartet wird (macOS startet Apps aus dem Quarantäne-Zustand unter Umständen von einem anderen Ort)? {% endcomment %}

### Der erste Start unter Windows

Doppelklicke auf `zza.exe`. Windows zeigt beim ersten Start vielleicht einen blauen Hinweis von **SmartScreen**:

1. Klicke im Hinweis auf **Weitere Informationen**
2. Klicke auf **Trotzdem ausführen**

### Das Fenster der App

Nach dem Start öffnet sich das Fenster **ZZA Template Generator** mit der **Galerie**. Sie zeigt alle Templates aus deinem Ordner `templates` mit einem Vorschaubild. Oben rechts steht der Knopf **+ Neues Template**.

![Die Galerie der App: oben links der Schriftzug ZZA Template Generator, rechts die Knöpfe Galerie und + Neues Template, darunter zwei Kacheln mit Vorschaubild, Titel und Beschreibung: SBB 1.05" und ZZA Standard hell 1.05"](einstieg-galerie.png)

Ein Klick auf eine Kachel öffnet die **Vorschauseite** des Templates. Rechts kannst du Abfahrt, Ziel und Hinweis eintragen und siehst links sofort, wie das Template damit aussieht. Unter der Vorschau stehen die Knöpfe **PNG herunterladen**, **Source herunterladen**, **Für ZZA exportieren** und **Bearbeiten**. **Bearbeiten** öffnet das Template im Editor.

Ganz unten rechts steht der aufklappbare Abschnitt **Für Entwickler**. Darin findest du unter anderem den Knopf **Umbenennen**.

![Die Vorschauseite des Templates ZZA Standard hell 1.05": links die beiden Displays mit dem ICE nach Stuttgart Hbf, darunter die Knöpfe PNG herunterladen, Source herunterladen, Für ZZA exportieren und Bearbeiten; rechts die Felder für Gleis, Zug 1 und Zug 2](einstieg-vorschau.png)

> **Tipp:** Über **Vorschau** oberhalb des Bildes schaltest du zwischen **PNG/GIF** und **ZZA** um. **ZZA** zeigt das Bild so, wie es der Anzeiger selbst zeichnet. Mehr dazu unter [Exportieren und auf den Anzeiger bringen](exportieren.md).

---

## Der Ordner „templates“

Jedes Template ist ein eigener Ordner im Ordner `templates`. Der Ordner `templates` muss **direkt neben der App** liegen: am Mac neben `zza.app`, unter Windows neben `zza.exe`. Verschiebst du die App, nimm den Ordner `templates` mit.

Im Ordner eines Templates liegen alle Dateien, die es braucht, ohne Unterordner:

- `template.yaml`: der Bauplan des Templates. Ihn schreibt der Editor für dich
- `default.json`: die Beispieldaten, mit denen die Vorschau zeichnet
- die Bilder als PNG- oder JPG-Datei
- die Schriften als TTF- oder OTF-Datei

> **Hinweis:** Der Name des Ordners ist der Name des Templates. Unter diesem Namen erscheint es später auch auf dem Anzeiger. Erlaubt sind Kleinbuchstaben, Ziffern und Bindestriche, höchstens 24 Zeichen.

### Was mitgeliefert wird

Die App bringt genau ein Template mit: `zza-default-105-v1` mit dem Titel **ZZA Standard hell 1.05"**. Es ist ein gutes Beispiel zum Ansehen und Ausprobieren. Legst du mit **+ Neues Template** ein Template mit **Beispiel** an, beginnt es als Kopie davon. Alle weiteren Templates holst du dir selbst, siehe nächster Abschnitt.

---

## Weitere Templates von gen.yuv.de holen

Die Templates von [gen.yuv.de](https://gen.yuv.de) kannst du in die App holen, um sie anzusehen oder als Vorlage für ein eigenes Template zu nehmen:

1. Öffne [gen.yuv.de](https://gen.yuv.de) im Browser und klicke auf das Template, das du haben möchtest
2. Klicke auf der Seite des Templates auf **Source herunterladen**. Dein Browser lädt eine ZIP-Datei herunter, die so heißt wie das Template, zum Beispiel `sbb-105-v1.zip`
3. Entpacke die Datei. Es entsteht ein Ordner mit demselben Namen, zum Beispiel `sbb-105-v1`
4. Lege diesen Ordner in den Ordner `templates` neben der App
5. Wechsle in der App zur **Galerie** (oben rechts). Das neue Template erscheint dort, ein Neustart der App ist nicht nötig

> **Wichtig:** Die Datei `template.yaml` muss **direkt** im Ordner des Templates liegen, also `templates/sbb-105-v1/template.yaml`. Ist beim Entpacken ein Ordner im Ordner entstanden oder hat der Ordner einen anderen Namen bekommen, zum Beispiel `sbb-105-v1 (1)`, zeigt die Galerie das Template nicht an. Benenne den Ordner dann um oder verschiebe die Dateien eine Ebene höher.

> **Hinweis:** **Source herunterladen** liefert die Bausteine eines Templates zum Bearbeiten. Für den Anzeiger brauchst du dagegen das Paket aus **Für ZZA exportieren**, siehe [Exportieren und auf den Anzeiger bringen](exportieren.md).

---

## Wie es weitergeht

Am besten baust du als Nächstes [dein erstes Template](erstes-template.md). Die Anleitung führt Schritt für Schritt durch alle Handgriffe, die du immer wieder brauchst.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Der Mac sagt, die App könne nicht geöffnet werden | Starte sie beim ersten Mal mit der rechten Maustaste und **Öffnen**, wie unter [Der erste Start am Mac](#der-erste-start-am-mac) beschrieben |
| Windows zeigt „Der Computer wurde durch Windows geschützt“ | Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen** |
| Ein heruntergeladenes Template fehlt in der Galerie | Prüfe den Ordner: Er muss direkt in `templates` liegen, so heißen wie das Template (nur Kleinbuchstaben, Ziffern und Bindestriche) und die Datei `template.yaml` direkt enthalten |
| Die Galerie zeigt statt **ZZA Standard hell 1.05"** nur ein Template namens **default** | Die App hat neben sich keinen Ordner `templates` mit Templates gefunden. Sie hat deshalb einen neuen angelegt, mit einer Kopie des Beispiel-Templates im Ordner `default`. Lege den mitgelieferten Ordner `templates` direkt neben die App |
