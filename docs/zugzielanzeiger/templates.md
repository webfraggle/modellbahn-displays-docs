---
title: Templates – Anzeigen im Stil anderer Bahnen
layout: anleitung
parent: Zugzielanzeiger
nav_order: 7
---

# Templates – Anzeigen im Stil anderer Bahnen

Ein Template ist ein fertiges Layout für deinen Zugzielanzeiger: Deine Züge erscheinen damit zum Beispiel im Stil der SBB, der ÖBB oder der Londoner U-Bahn. Der Anzeiger zeichnet das Layout selbst. Du lädst ein Template einmal aus dem Internet herunter und spielst es auf den Controller, danach braucht der Anzeiger dafür keine Internetverbindung mehr.

![Übersicht aller 28 Templates in vier Reihen, jedes Bild zeigt die beiden Displays eines Gleises übereinander: unter anderem Anzeigen im Stil von Deutscher Bahn, SBB, ÖBB, Rhätischer Bahn, Londoner und New Yorker U-Bahn, Pariser Metro, eine Bahnhofsuhr, eine Faltblatt-Anzeige und zwei Weihnachtsmotive; unter jedem Bild steht der Name des Templates](templates-mosaik.png)

> **Gilt für:** Templates gibt es ab Firmware **3.3.x** auf Controllern mit **1,05"-Displays**. Welche Version dein Controller hat und wie du sie aktualisierst, steht unter [Controller aktualisieren](../allgemein/controller-aktualisieren-wlan.md). Einzelne Templates brauchen eine neuere Version, siehe [Welche Firmware ein Template braucht](#welche-firmware-ein-template-braucht).

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Ein Template aussuchen

Die Templates liegen auf der Seite [gen.yuv.de](https://gen.yuv.de). Öffne sie im Browser deines Computers.

Du siehst eine Galerie mit allen Templates. Zu jedem gehören ein Vorschaubild, ein Titel und eine kurze Beschreibung. Der graue Name darunter, zum Beispiel `sbb-105-v1`, ist der Name, unter dem das Template später auf deinem Anzeiger erscheint.

![Die Galerie auf gen.yuv.de: Kacheln in vier Spalten, jede mit Vorschaubild, Titel wie Adif Vía 1.05" oder Bahnhofsuhr 1.05", einer kurzen Beschreibung und darunter in grauer Schrift dem Namen des Templates](templates-galerie.png){: style="max-width: 80%;" }

Klicke auf das Template, das dir gefällt. Es öffnet sich die Seite des Templates.

## Das Template herunterladen

Auf der Seite des Templates siehst du links eine Vorschau und rechts Felder für Abfahrt, Ziel und Hinweis. Trägst du dort etwas ein, zeigt die Vorschau, wie das Template mit diesen Angaben aussieht.

![Die Seite des Templates SBB 1.05": links die Vorschau mit zwei blauen Anzeigen, darunter die drei Knöpfe PNG herunterladen, Source herunterladen und Für ZZA exportieren, rechts die Felder Abfahrt, Verspätung, Zug / Linie, Ziel, Über und Hinweis für Zug 1](templates-detail.png){: style="max-width: 80%;" }

Klicke auf **Für ZZA exportieren**. Dein Browser lädt eine Datei herunter, zum Beispiel `sbb-105-v1-zza.zip`. Merke dir, wo sie liegt, meist im Ordner **Downloads**.

> **Hinweis:** Lass die Datei so, wie sie ist. Du brauchst sie **nicht zu entpacken**. Der Anzeiger nimmt nur die unveränderte ZIP-Datei an.

Die Angaben, die du rechts in die Felder eingetragen hast, wandern nicht mit in die Datei. Auf dem Anzeiger zeigt das Template deine eigenen Züge.

Die beiden anderen Knöpfe brauchst du hier nicht: **PNG herunterladen** speichert nur das Vorschaubild, **Source herunterladen** liefert die Bausteine des Templates für alle, die es verändern möchten. Beide Dateien lassen sich nicht als Template installieren.

> **Tipp:** Ein eigenes Template baust du mit dem **ZZA Template Generator**. Wie das geht, steht im Bereich [ZZA Template Generator](../zza-template-generator/).

## Das Template auf den Anzeiger spielen

1. Öffne die Weboberfläche deines Zugzielanzeigers
2. Klicke oben links auf das Menü (drei Striche) und wähle **Templates**
3. Klicke im Abschnitt **Template installieren** auf das Feld zur Dateiauswahl und wähle die heruntergeladene ZIP-Datei aus
4. Der Anzeiger prüft die Datei sofort von selbst und zeigt das Ergebnis darunter an
5. Ist die Prüfung in Ordnung, wird der Knopf **Installieren** anklickbar. Klicke darauf und warte, bis der Fortschrittsbalken durchgelaufen ist

![Die Seite Templates nach der Prüfung: oben der Abschnitt Installiert mit dem freien Platz und einem bereits vorhandenen Template, darunter der Abschnitt Template installieren mit der gewählten ZIP-Datei, dem Ergebnis sbb-105-v1, Paket in Ordnung, 18 Dateien, 283 KB und dem orangefarbenen Knopf Installieren](templates-geprueft.png){: style="max-width: 80%;" }

Das Template steht danach oben im Abschnitt **Installiert**. Dort siehst du auch, wie viel Platz auf dem Controller noch frei ist und ob ein Gleis das Template gerade benutzt.

![Die Seite Templates nach dem Installieren: im Abschnitt Installiert stehen zwei Templates, jedes mit Größe, dem Vermerk nicht in Benutzung und einem Knopf Löschen; unten ist der Fortschrittsbalken durchgelaufen, darunter steht Installiert: sbb-105-v1](templates-installiert.png){: style="max-width: 80%;" }

> **Tipp:** Gibt es auf gen.yuv.de eine neuere Fassung eines Templates, lade sie einfach noch einmal herunter und installiere sie erneut. Ein Template mit demselben Namen wird ersetzt. Gleise, die es zeigen, laden es danach von selbst neu.

## Das Template einem Gleis zuweisen

Ein installiertes Template erscheint noch nicht auf dem Display. Du legst für jedes Gleis einzeln fest, ob und welches Template es zeigt.

1. Gehe zurück zur Startseite der Weboberfläche
2. Klicke im Kopf der Kachel des Gleises auf das Zahnrad **⚙**
3. Wähle im Feld **Template** das installierte Template aus
4. Speichere die Einstellungen

![Die Einstellungen von Gleis A: unter den Feldern Gleis, Abschnitt, Folgezüge, Intervall-Zeit, Live-Bahnhof und Image-URL steht das Feld Template, ausgewählt ist sbb-105-v1; unten die Knöpfe Abbrechen und Speichern](templates-gleis-dialog.png){: style="max-width: 40%;" }

Das Gleis zeigt deine Züge jetzt im Stil des Templates. Auch das kleine Bild in der Kachel des Gleises zeigt das Template.

![Die Kachel von Gleis A: das Bild der beiden Displays zeigt den Zug nach Berlin Ostbahnhof als blaue Anzeige im Stil der SBB, darunter die Liste der Züge](templates-kachel.png){: style="max-width: 40%;" }

Wie du die Einstellungen öffnest und was die übrigen Felder bedeuten, steht unter [Anzeigeart und Einstellungen](anzeigearten.md).

Das Template gilt in den Anzeigearten, die Züge zeigen. Es tritt dort an die Stelle eines Bildes, das der Anzeiger sonst über die **Image-URL** aus dem Internet holt (siehe [Bilder statt Züge anzeigen](bilder-anzeigen.md)).

Möchtest du die eingebaute Zugtafel zurück, wähle im Feld **Template** den Eintrag **— keins —** und speichere.

## Welche Firmware ein Template braucht

Die meisten Templates laufen ab Firmware 3.3.x. Zwei Funktionen brauchen eine neuere Version:

| Funktion | Firmware | Mit älterer Firmware |
|---|---|---|
| **Laufschrift**, zum Beispiel lange Hinweise | ab **3.3.21-beta** | Der Text steht still |
| **Wagenreihung**, zurzeit nur im Template **DB V4 5X2** | ab **3.3.23-beta** | Das Template wird falsch angezeigt |

Die Wagenreihung trägst du beim Zug im Feld **Hinweis** ein, am einfachsten mit dem Wagenstand-Editor. Das ist unter [Wagenreihung darstellen](wagenreihung.md) beschrieben.

> **Tipp:** Wechselt ein Template mit langer Laufschrift nur zögernd zum nächsten Zug, hilft ebenfalls die Firmware **3.3.23-beta** oder neuer. Damit erscheint das neue Bild sofort, vorher blieb das alte bis zu 25 Sekunden stehen.

## Templates und das Komplett-Backup

Installierte Templates sind im **Komplett-Backup** enthalten. Sicherst du vor einem Update alles in eine Datei, kommen die Templates beim Wiederherstellen mit zurück. Mehr dazu unter [Sichern und wiederherstellen](backup.md).

## Problembehebung

| Problem | Lösung |
|---|---|
| Im Menü fehlt der Eintrag **Templates** | Die Firmware ist älter als 3.3.x, oder der Controller unterstützt keine Templates. Templates gibt es nur auf Controllern mit 1,05"-Displays |
| Die Prüfung meldet **Zu wenig Platz** | Der Speicher des Controllers reicht nicht. Lösche im Abschnitt **Installiert** Templates, die kein Gleis benutzt |
| Die Prüfung lehnt die Datei ab | Meist ist es die falsche Datei: Sie muss über **Für ZZA exportieren** heruntergeladen sein und darf nicht entpackt und neu gepackt werden. Lade sie noch einmal herunter |
| In den Einstellungen des Gleises fehlt das Feld **Template** | Die Firmware unterstützt keine Templates, oder der Controller war gerade beschäftigt. Schließe das Fenster und öffne es noch einmal |
| Im Feld **Template** steht hinter dem Namen **(nicht installiert)** | Das Template wurde vom Controller gelöscht. Installiere es erneut oder wähle ein anderes |
| Das Display zeigt die eingebaute Zugtafel statt des Templates | Der Anzeiger konnte das Template gerade nicht laden oder zeichnen. Er versucht es nach 60 Sekunden von selbst noch einmal |
| **DB V4 5X2** wird falsch angezeigt | Es braucht die Firmware **3.3.23-beta** oder neuer. Aktualisiere den Controller |
| Im Template fehlt die Wagenreihung | Nur **DB V4 5X2** zeichnet sie. Hast du es schon länger installiert, lade das Paket neu herunter und installiere es noch einmal |
| Eine Animation läuft langsamer als in der Vorschau auf gen.yuv.de | Zeigen beide Gleise gleichzeitig eine Animation, spielt der Anzeiger sie langsamer ab |
