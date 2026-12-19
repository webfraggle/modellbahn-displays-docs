---
title: Zugzielanzeiger
layout: anleitung
nav_order: 4
has_children: true
has_toc: false
permalink: /docs/zugzielanzeiger/
---

# Zugzielanzeiger

Anleitungen rund um den Zugzielanzeiger: Inbetriebnahme, Zugverwaltung und Anzeigearten — dazu die Steuerung über DCC, ein Steuerungsprogramm wie TrainController oder MQTT.

Am besten der Reihe nach von oben nach unten:

- [Zugzielanzeiger in Betrieb nehmen](inbetriebnahme.md) — anschließen, mit dem WLAN verbinden, Weboberfläche öffnen und kennenlernen
- [Züge anlegen und anzeigen](zuege-verwalten.md) — Züge eintragen, ändern, löschen und auf dem Display umschalten
- [Anzeigeart und Einstellungen](anzeigearten.md) — zwischen Hand- und Automatikbetrieb wählen, Gleis und Intervall einstellen
- [Wagenreihung darstellen](wagenreihung.md) — die Wagenstandsanzeige mit dem Editor zusammenstellen
- [Echte Fahrplandaten anzeigen](live-daten.md) — den Anzeiger an den Fahrplan der Deutschen Bahn oder der SBB hängen
- [Bilder statt Züge anzeigen](bilder-anzeigen.md) — Anzeigen im Stil anderer Bahnen als Bild einbinden
- [Templates – Anzeigen im Stil anderer Bahnen](templates.md) — fertige Layouts von gen.yuv.de herunterladen und auf den Anzeiger spielen (ab Firmware 3.3.x)
- [Über die Modellbahnzentrale steuern (DCC)](dcc-steuern.md) — Züge per Weichen- oder Lokfunktionsbefehl aufrufen
- [Anbindung an TrainController, iTrain und Rocrail](steuerungsprogramme.md) — den Anzeiger aus deinem Steuerungsprogramm schalten
- [Fernsteuerung über MQTT](mqtt.md) — für Home Assistant, ioBroker und Node-RED
- [Sichern und wiederherstellen](backup.md) — nur die Züge eines Gleises oder alles mit Bildern und Einstellungen in einer Datei sichern
- [Zwei Anzeiger gleich schalten (Client-Modus)](client-modus.md) — ein Gleis zeigt, was ein Gleis auf einem anderen Controller zeigt

> **Gilt für:** Diese Anleitung beschreibt die Zugzielanzeiger mit **1,05"-Displays** ab Firmware 3.x — die Ausführung für einen Außenbahnsteig ebenso wie die für einen Mittelbahnsteig. Für die älteren Anzeiger mit 0,96"-Displays gelten weiterhin die Anleitungen auf [modellbahn-displays.de](https://www.modellbahn-displays.de/anleitungen/).

> **Eigene Templates bauen:** Mit dem ZZA Template Generator klickst du dir ein eigenes Layout zusammen. Er hat einen eigenen Bereich: [ZZA Template Generator](../zza-template-generator/) (Vorabversion).

> **Neu hier?** Die Schritte, die bei allen Displays gleich sind — WLAN einrichten, Flachbandkabel anschließen, Displays montieren und den Controller aktualisieren — stehen gesammelt unter [Allgemein](../allgemein/).
