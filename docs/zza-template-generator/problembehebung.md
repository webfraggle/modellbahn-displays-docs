---
title: Problembehebung
layout: anleitung
parent: ZZA Template Generator
nav_order: 13
---

# Problembehebung

Hier stehen die häufigsten Stolperstellen mit dem ZZA Template Generator auf einen Blick, sortiert nach Themen. Ausführlichere Erklärungen findest du in den verlinkten Kapiteln.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## App und Templates-Ordner

| Problem | Lösung |
|---|---|
| Der Mac sagt, die App könne nicht geöffnet werden | Ab macOS 15 gibst du sie unter **Systemeinstellungen** → **Datenschutz & Sicherheit** mit **Dennoch öffnen** frei, bei älteren Versionen startest du sie mit der rechten Maustaste und **Öffnen**. Siehe [Einstieg](einstieg.md#der-erste-start-am-mac) |
| Statt des Fensters der App öffnet sich der Browser | Unter Windows fehlt die Komponente **WebView2**. Die App läuft dann im Browser und funktioniert dort genauso. Für das eigene Fenster installiere **Microsoft Edge WebView2** von der Seite von Microsoft |
| Windows zeigt „Der Computer wurde durch Windows geschützt“ | Klicke auf **Weitere Informationen** und dann auf **Trotzdem ausführen** |
| Ein heruntergeladenes Template fehlt in der Galerie | Der Ordner muss direkt in `templates` liegen, so heißen wie das Template (nur Kleinbuchstaben, Ziffern und Bindestriche) und die Datei `template.yaml` direkt enthalten. Ordnernamen mit Großbuchstaben oder wie `sbb-105-v1 (1)` und ein Ordner im Ordner werden stillschweigend übergangen |
| Die Galerie zeigt statt **ZZA Standard hell 1.05"** nur ein Template namens **default** | Neben der App lag kein Ordner `templates` mit Templates. Die App hat deshalb eine Kopie des Beispiels im Ordner `default` angelegt. Lege den mitgelieferten Ordner `templates` direkt neben die App. Am Mac kann auch die noch aktive Sperre für heruntergeladene Programme der Grund sein, siehe [Einstieg](einstieg.md#der-erste-start-am-mac) |
| Der Editor lässt sich nicht finden | Klicke in der Galerie auf das Template und auf der Vorschauseite unter dem Bild auf **Bearbeiten** |

---

## Schriften und Texte

| Problem | Lösung |
|---|---|
| Die Schrift ist hochgeladen, steht aber nicht in der Liste **Schrift** | Hochladen allein genügt nicht, die Schrift muss auch hinzugefügt werden. Wähle in der Liste **Schrift** den letzten Eintrag **+ Schrift hinzufügen …**, wähle bei **Datei** deine Schriftdatei und klicke auf **Hinzufügen**. Siehe [Texte und Schriften](texte-und-schriften.md#schriften-ins-template-holen) |
| **+ Ebene** → **Text** legt keinen Text an | Das Template hat noch keine Schrift. Füge rechts unter **Schriften** eine hinzu und versuch es noch einmal |
| Ein Text ist nicht zu sehen | Er liegt hinter einem Bild oder einer Fläche. Ziehe seine Zeile in der Liste weiter nach oben. Oder er hat dieselbe Farbe wie der Untergrund: Ein neuer Text übernimmt die Farbe des zuletzt gewählten Textes. Stell rechts bei **Farbe** eine andere ein |
| Ein Text ragt über sein Feld | Kleinere Schrift, **Stauchen**, eine Textbox für zwei Zeilen, Laufschrift oder ein Abdeck-Rechteck, siehe [Wenn ein Text zu lang ist](texte-und-schriften.md#wenn-ein-text-zu-lang-ist) |
| **mittig** oder **unten** bei **Text sitzt** wirken nicht | Die Textbox braucht eine Höhe (**H**) |

---

## Editor

| Problem | Lösung |
|---|---|
| Eine Ebene lässt sich auf der Leinwand nicht ziehen | Ihre Position wird berechnet (**fx**, Schloss am Rahmen). Ändere sie rechts bei **X** und **Y** |
| Die untere Hälfte lässt sich nicht bearbeiten | Sie ist eine Kopie der oberen Hälfte. Ändere die Ebenen oben |
| Etwas fehlt in der unteren Hälfte | Die Ebene steht in der Liste über den Kopie-Ebenen. Ziehe sie darunter |
| Eine Ebene ist verrutscht oder gelöscht | **Strg+Z** (am Mac **⌘Z**) nimmt den letzten Schritt zurück |
| Unter den **Testdaten** steht „Das JSON ist gerade nicht lesbar“ | In den Testdaten fehlt ein Anführungszeichen oder ein Komma. Nimm die Änderung mit **Strg+Z** (am Mac **⌘Z**) zurück |
| Die Bearbeitung ist gesperrt, oben steht „Das YAML ist gerade nicht lesbar“ | Im Reiter **YAML** steht ein Fehler. Nimm die letzte Änderung zurück oder korrigiere die genannte Zeile |
| Nach dem Löschen einer Datei zeichnet das Template nicht mehr | Eine Ebene braucht die Datei noch. Lade sie im Reiter **Dateien** unter demselben Namen wieder hoch |
| **Umbenennen** öffnet kein Fenster, sondern warnt | Es gibt ungespeicherte Änderungen. Speichere zuerst |

---

## Bedingungen, Wiederholung und Animation

| Problem | Lösung |
|---|---|
| Eine Ebene bleibt sichtbar, obwohl die Bedingung nicht zutrifft | Die Klammer oder eine Ebene darin ist ausgewählt. Klicke auf **Echte Ansicht** über der Leinwand oder drücke **Esc** |
| Der falsche Fall wird gezeichnet | Ein Fall weiter oben trifft auch zu. Setze den genaueren Fall nach oben |
| Die Regel trifft nie zu | Groß- und Kleinschreibung und Leerzeichen im Vergleichswert prüfen |
| Eine Regel mit **ist höchstens** trifft zu, obwohl das Feld leer ist | So ist es gedacht: Ein leeres Feld oder ein Text ohne Zahl gilt nicht als größer. Ergänze die Regel „ist nicht leer“ |
| Ein Warnzeichen blinkt nicht, sondern wechselt mit etwas anderem ab | Seine Bedingung hat einen Fall **Sonst**. Setze das Warnzeichen in eine eigene Bedingung, siehe [Blinken](animation.md#blinken) |
| Eine Wiederholung zeichnet alle Einträge übereinander | In der Position fehlt der Zähler **i**, siehe [Wiederholung](wiederholung.md#jeden-halt-eine-zeile-tiefer) |
| **+ In Frames** fehlt | Das Template hat keine Animation oder mehr als 24 Frames |
| Die Laufschrift steht still | Der Text passt in die Textbox, die Textbox hat keine Breite, oder dem Template fehlt die Animation |
| Ein Uhrzeiger bewegt sich in der Vorschau nicht | Schalte unter **Template** die Animation **Uhr** ein |

---

## Export und Anzeiger

| Problem | Lösung |
|---|---|
| Im Paket oder in der **ZZA-Ansicht** fehlt die letzte Änderung | Beide arbeiten mit dem gespeicherten Stand. Erst **Speichern** |
| Der Export meldet „nicht ZZA-kompatibel“ | Lies die Gründe und behebe sie, siehe [Exportieren](exportieren.md#nicht-zza-kompatibel) |
| Der Anzeiger lehnt die Datei ab | Die Datei muss über **Für ZZA exportieren** entstanden sein und darf nicht entpackt werden |
| Auf dem Anzeiger erscheint die eingebaute Zugtafel statt des Templates | Siehe [Templates – Anzeigen im Stil anderer Bahnen](../zugzielanzeiger/templates.md#problembehebung) |
