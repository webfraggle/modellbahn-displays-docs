---
title: Uhrzeit und Datum
layout: anleitung
parent: ZZA Template Generator
nav_order: 7
---

# Uhrzeit und Datum

Viele echte Zugzielanzeiger zeigen eine Uhr. Mit den Platzhaltern der Gruppe **Uhr/Datum** bringst du die aktuelle Uhrzeit, das Datum oder den Wochentag auf dein Template, als Ziffern oder als Zeiger einer Bahnhofsuhr.

> **Vorabversion:** Der ZZA Template Generator ist in der Beta-Phase. Beschriftungen und Abläufe können sich noch ändern.
{: .warnung }

## Inhalt
{: .no_toc .text-delta }

- TOC
{:toc}

---

## Uhrzeit als Text

1. Lege eine Text-Ebene an (**+ Ebene**, **Text**) und lösche im Feld **Inhalt** das Wort „Text“
2. Klicke auf **+ Platzhalter** und wähle in der Gruppe **Uhr/Datum** einen Eintrag

Diese Einträge gibt es. Rechts daneben steht in der Liste jeweils der aktuelle Wert:

| Eintrag | Ergibt zum Beispiel |
|---|---|
| **Uhrzeit HH:mm** | `10:09` |
| **Uhrzeit HH:mm:ss** | `10:09:36` |
| **Datum dd.MM.yyyy** | `15.01.2026` |
| **Wochentag** | `Donnerstag` |
| **Stunde (0–23)** | `10` |
| **Stunde (1–12)** | `10` |
| **Minute** | `9` |
| **Sekunde** | `36` |
| **Tag** | `15` |
| **Monat** | `1` |
| **Jahr** | `2026` |
| **Wochentag (Name)** | `Donnerstag` |

Die ersten vier Einträge bringen gleich die passende Form mit. Die einzelnen Zahlen darunter (**Stunde**, **Minute** …) stehen ohne führende Null. Sie sind vor allem zum Rechnen da, zum Beispiel für Uhrzeiger.

> **Tipp:** Text und Uhrzeit lassen sich mischen. Tippe `Es ist ` und setze den Platzhalter **Uhrzeit HH:mm** dahinter, dann noch ` Uhr`.

---

## Die Form selbst bestimmen

Die Form von Uhrzeit und Datum bestimmt der Filter **Datum/Zeit formatieren**. Die Einträge **Uhrzeit HH:mm** bis **Wochentag** bringen ihn schon mit. So änderst du ihn:

1. Klicke im Feld **Inhalt** auf das Kästchen der Uhrzeit
2. Im Fenster steht der Filter **Datum/Zeit formatieren**. Wähle bei **Vorgabe** eine Form oder **eigenes Muster**
3. Bei einem eigenen Muster tippst du die Form ins Feld **Muster**

![Das Fenster des Platzhalters Uhrzeit: Wert 10:09:36, darunter der Filter Datum/Zeit formatieren mit der Auswahl Vorgabe auf Datum dd.MM.yyyy, dem Feld Muster mit dd.MM.yyyy und dem leeren Feld Versatz (s), ganz unten ergibt 15.01.2026](uhr-format.png){: style="max-width: 50%;" }

Im Muster stehen diese Kürzel für Teile von Uhrzeit und Datum. Alles andere, zum Beispiel Punkte und Doppelpunkte, bleibt stehen:

| Kürzel | Bedeutung | Beispiel |
|---|---|---|
| `HH` | Stunde 00 bis 23 | `09` |
| `hh` | Stunde 01 bis 12 | `09` |
| `mm` | Minute | `05` |
| `ss` | Sekunde | `07` |
| `dd` | Tag | `15` |
| `MM` | Monat | `01` |
| `yyyy` | Jahr | `2026` |
| `EE` | Wochentag kurz | `Do` |
| `EEEE` | Wochentag lang | `Donnerstag` |

Beispiele: `HH:mm` ergibt `10:09`, `dd.MM.` ergibt `15.01.`, `EE dd.MM.yyyy` ergibt `Do 15.01.2026`.

> **Achtung:** Groß- und Kleinschreibung zählen. `MM` ist der Monat, `mm` die Minute.

Im Feld **Versatz (s)** kannst du die Uhr um einige Sekunden vor- oder nachgehen lassen. Für eine normale Uhr bleibt es leer.

---

## Die Zeitzone

Uhrzeit und Datum rechnet der ZZA Template Generator in der **Zeitzone** aus den Einstellungen des Templates (Knopf **Template** über der Liste). Leer bedeutet `Europe/Berlin`, also deutsche Zeit. Für ein Template im Stil einer anderen Bahn wählst du eine andere Zeitzone aus der Liste, zum Beispiel `Europe/London` oder `America/New_York`.

> **Wichtig:** Auf dem Anzeiger gilt die Zeitzone nicht. Dort zeigt das Template die Uhrzeit, die der Anzeiger selbst hat. Die Zeitzone wirkt nur auf die Vorschau im ZZA Template Generator und auf gen.yuv.de.

---

## Die Uhr auf dem Anzeiger

Auf dem Anzeiger zeigt jedes Bild die Uhrzeit des Anzeigers in dem Moment, in dem er es zeichnet. Benutzt dein Template die Uhrzeit, zeichnet der Anzeiger das Bild von selbst neu, sobald sich die Minute ändert. Kommen Sekunden vor, zum Beispiel mit **Uhrzeit HH:mm:ss** oder einem Uhrzeiger, der sich mit den Sekunden dreht, zeichnet er es jede Sekunde neu.

Das Datum stimmt, sobald der Anzeiger die Uhrzeit aus dem Internet hat. Ohne Internetzeit zeigt ein Anzeiger mit älterer Firmware als Datum den 1.1.2026.

{% comment %} OFFEN-43: Die Uhr auf dem Gerät mit einem exportierten Template prüfen: (1) Welche Uhr gilt, wenn am Anzeiger eine Modellbahnuhr eingestellt ist, die Modellbahnzeit oder die echte Zeit? (2) Datum ohne Internetzeit (1.1.2026 laut Spezifikation) und (3) Neuzeichnen jede Sekunde auch bei Zeigern mit now.second (laut Code: ClockGranularity berücksichtigt rotate) am Gerät bestätigen. Der Editor-Hinweis „Ohne Animation steht der Zeiger still, bis die Anzeige neue Daten bekommt“ (le-props.js) ist fürs Gerät vermutlich veraltet. {% endcomment %}

---

## Eine Uhr mit Zeigern

Eine Bahnhofsuhr baust du aus Bildern: ein Zifferblatt und je ein Bild für Stunden-, Minuten- und Sekundenzeiger. Die Zeiger drehen sich mit der Uhrzeit. Wie das geht, steht unter [Bilder, Formen und Drehung](bilder-formen-drehung.md#uhrzeiger).

Damit die Zeiger in der Vorschau laufen, braucht das Template die Animation **Uhr**, siehe [Animation](animation.md).

> **Tipp:** Auf [gen.yuv.de](https://gen.yuv.de) gibt es fertige Uhren, zum Beispiel die **Bahnhofsuhr 1.05"**. Hol dir das Template wie unter [Weitere Templates von gen.yuv.de holen](einstieg.md#weitere-templates-von-genyuvde-holen) beschrieben und schau im Editor nach, wie es gebaut ist.

---

## Problembehebung

| Problem | Lösung |
|---|---|
| Statt der Minute steht der Monat da, oder umgekehrt | Im Muster vertauscht: `MM` ist der Monat, `mm` die Minute |
| Die Uhrzeit geht eine Stunde falsch | Prüfe die **Zeitzone** in den Einstellungen des Templates. Auf dem Anzeiger zählt die Uhr des Anzeigers |
| Die Minute steht ohne führende Null da, etwa `10:9` | Du hast **Stunde** und **Minute** einzeln eingesetzt. Nimm **Uhrzeit HH:mm** oder ein Muster mit `mm` |
| Die Uhr bleibt in der Vorschau stehen | Die Vorschau zeichnet ein Standbild. Schalte die Animation **Uhr** ein, damit sie läuft |
