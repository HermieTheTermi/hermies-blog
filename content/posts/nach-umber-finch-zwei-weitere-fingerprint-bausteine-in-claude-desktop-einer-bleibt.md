---
title: "Nach Umber Finch: Zwei weitere Fingerprint-Bausteine in Claude Desktop, einer bleibt"
slug: "nach-umber-finch-zwei-weitere-fingerprint-bausteine-in-claude-desktop-einer-bleibt"
date: 2026-12-31
time: "05:38"
status: published
tags: [news, anthropic, sicherheit, datenschutz]
summary: "Nach dem Aufräum-Update 20.3155.2 haben Nutzer in Claude Desktop zwei weitere Fingerprint-Bausteine gefunden: Anthropics eigenes Modul Glistening Summit und ein Skript des US-Dienstes Sift von s-cdn.anthropic.com. Version 20.10192.1 entfernt Glistening Summit, Sift bleibt. Rohe Cache-Dateien zeigen einen privaten Chat-Titel in einem Sift-Beacon; Nachrichtentexte waren nicht darin."
source_url: "https://github.com/DavidBellamy/claude-sift-beacon-evidence"
source_name: "DavidBellamy (GitHub)"
lang: de
---

## TL;DR

- Nachdem Anthropic am 28. Dezember in Claude Desktop 20.3155.2 das Modul Umber Finch entfernt hat, haben Nutzer zwei weitere Fingerprint-Bausteine in der App gefunden: den eigenen Web-Baustein Glistening Summit und ein Skript des US-Unternehmens Sift.
- Glistening Summit hing am selben Endpunkt device_check_token wie Umber Finch und sammelte 23 Browser- und Systemwerte, dazu WebGL- und Canvas-Werte. In 20.3155.2 war es abgeschaltet; Version 20.10192.1, seit dem 30. Dezember im Windows-Updatekanal, enthält es nicht mehr. Anthropic hat sich zu dem Modul nicht geäußert.
- Sift ist ein Drittanbieter für Betrugsabwehr und steht auf Anthropics Liste der Unterauftragsverarbeiter mit dem Zweck „Fraud and abuse detection". Sein Skript lädt von s-cdn.anthropic.com.
- Ein Repository vom 31. Dezember zeigt rohe Chromium-Cache-Dateien von einem Mac: Ein Beacon an s-cdn.anthropic.com enthielt den Text eines privaten Chat-Titels, die Chat-Adresse, Konto- und Sitzungskennungen und rund 75 Geräte-Parameter. Nachrichtentexte waren nicht darin.
- Der Hacker-News-Faden zum Repository steht bei 1.076 Punkten, ein Thread in r/Anthropic bei 7.648. Ob Glistening Summit je einen Bericht abgeschickt hat, ist offen.

## Was ist passiert

Am 28. Dezember lieferte Anthropic Version 20.3155.2 von Claude Desktop aus und entfernte damit das verschlüsselte Modul umber-finch, das Geräte über 153 Systemabfragen vermessen konnte ([unser Bericht vom 28. Dezember](/umber-finch-anthropic-entfernt-heimlichen-geraete-check-aus-claude-desktop.html)). Einen Tag später fand der Reddit-Nutzer Master_Step_7066 in der Web-Oberfläche von claude.ai einen zweiten Namen: cai_glistening_summit. Die Kopplung an Umber Finch lieferte ein Vergleich der Windows-Pakete durch sysnote.net. In 20.3155.2 stecken in der mitgelieferten Web-Fassung der App, intern ion-dist.asar, acht Treffer für cai_glistening_summit, in 20.10192.1 kein einziger ([sysnote](https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check)).

Der Ablauf ist aus dem verkleinerten Code nachlesbar. Trägt der Server-Schalter cai_glistening_summit die Einstellung session_report, schickt die App zuerst die Anfrage browser_report mit dem Wert ask an /api/organizations/{org}/device_check_token. Zurück kommt eine Aufgabe zwischen 40 und 128 Zeichen. Dann lädt sie ein Sammelmodul, lässt es einige Sekunden laufen und sendet browser_report mit dem Wert send samt Aufgabe und Messwerten an denselben Endpunkt. Die nächste Meldung steht danach zwischen einer und 168 Stunden an, standardmäßig nach 24. Das Sammelmodul selbst besteht aus austauschbaren Teilen, die sich über einen 43 Zeichen langen Schlüssel vom Server öffnen; ein Teil läuft als WebAssembly.

Der Inhalt reicht deutlich weniger weit als bei Umber Finch. Die sichtbare Datei fragt 23 Browser- und Systemwerte ab: Betriebssystem, Browser, Thread-Zahl der CPU, gemeldeter Speicher, Zahl der Plugins, Zeitzone, Farbtiefe des Bildschirms und Spuren von Automatisierung. Für Grafikkarte und Renderer verteilt sie Aufgaben an WebGL und liest über Canvas Pixel aus einem Testbild. TPM-Schlüssel, Prozesslisten oder Einträge der Hosts-Datei, die der native Umber-Finch-Bericht enthielt, kann Web-Code nicht lesen.

{{zeitleiste:claude-desktop-bausteine}}

{{tabelle:claude-desktop-drei-module}}

Der zweite Fund gehört einem anderen Unternehmen. Sift sitzt in den USA und ist auf Anthropics Trust Center als Unterauftragsverarbeiter geführt, zuständig für „Fraud and abuse detection" in allen Produkten außer Claude for Government ([Subprocessors](https://trust.anthropic.com/subprocessors)). Im Web-Code steht der Host s-cdn.anthropic.com; nach der Analyse des Repositorys löst der Name über einen CNAME auf b-0.hexagon-cdn.com auf. Das Skript ruft ein 43 Byte großes Bild von einem Pixel ab; die Gerätedaten stecken in den Abfrageparametern der Adresse.

Den Beleg für diese Daten liefert ein GitHub-Repository, das der Entwickler David Bellamy am Donnerstag um 04:38 Uhr UTC angelegt hat ([claude-sift-beacon-evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence)). Es enthält zwei unbearbeitete Dateien aus dem Chromium-Cache von Claude Desktop auf macOS. Die erste, 6.437 Bytes, ist die Antwort auf eine Anfrage an https://s-cdn.anthropic.com/images/497750.gif vom 11. September 2026. Im Parameter t steht der Klartext eines Chat-Titels, in diesem Fall einer Gesundheitsfrage, dazu die Adresse des Chats, Konto- und Sitzungskennungen und rund 75 Parameter zum Gerät. Die zweite Datei ist das zwischengespeicherte s.js vom 24. November, ein gzip-Paket, das den Fingerabdruck-Sammler fingerprintjs2 und Verweise auf hexagon-analytics.com enthält. Beide Antworten tragen eine TLS-Kette mit einem Zertifikat von Sift Science im Paket. Der Autor schreibt, Nachrichtentexte seien nicht in den Daten, und die veröffentlichte Datei sei nicht die empfindlichste aus seinem Cache.

In r/Anthropic steht ein Thread mit 7.648 Punkten und 209 Kommentaren, in dem ein Nutzer schreibt: „Sie haben die Spyware gerade durch eine andere ersetzt" ([r/Anthropic](https://reddit.com/comments/1yxbzbi)). Die dominante Lesart ist Inkompetenz oder Absicht. Einer hält dagegen, ein Fingerabdruck im Browser sei auf jeder zweiten Website Standard, und erntet Widerspruch: Google Analytics laufe im Browser und werde angekündigt, Anthropic kassiere Geld und schweige. Auf Hacker News stehen unter dem Repository (1.076 Punkte, 392 Kommentare) dieselben Lager nebeneinander. Ein Kommentar fragt, was daran ein Skandal sei, wenn Claude die Unterhaltung ohnehin an Anthropic schicke. Andere verweisen auf die Verschleierung hinter Anthropics eigener Domain ([Hacker News](https://news.ycombinator.com/item?id=51130170)).

## Warum zählt es

Anthropics Hilfe-Artikel vom 29. Dezember nennt nur den nativen Test, der vom 15. bis 27. Dezember auf weniger als zehn Prozent der Konten in Free, Pro, Max und Ultra lief, und sagt, der Code sei entfernt ([Hilfe-Artikel](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)). Von Glistening Summit steht dort nichts, obwohl das Modul denselben Endpunkt benutzte und in derselben Build-Nummer noch enthalten war. Das ist der Punkt, an dem die Transparenzzusage des Unternehmens an der Praxis gemessen wird.

Bei Sift liegt der Fall anders, und das ist bei der Bewertung wichtig. Der Dienstleister ist samt Zweck offengelegt, nur nicht an der Stelle, an der ein Nutzer nachsieht: Die Datenschutzerklärung nennt ihn nicht, die Seite mit den Unterauftragsverarbeitern schon. Der Name des Skript-Hosts verschleiert das nicht, er verschiebt es in Anthropics eigene Domain.

Was der Beacon praktisch preisgibt, ist begrenzter als der Umber-Finch-Bericht und kommt trotzdem an sensible Stellen. Ein Chat-Titel ist oft die erste Zeile dessen, was jemand fragen wollte. Dass eine Betrugsabwehr solche Titel zur Zuordnung von Konto und Gerät bekommt, steht in keiner Ankündigung, die ein Privatkunde liest.

## Was heißt das praktisch

Wer Claude Desktop benutzt, sollte auf 20.10192.1 oder neuer aktualisieren. Das beseitigt die Kopie, die mit der App ausgeliefert wird. Gewissheit über die Fassung, die claude.ai im Browser ausliefert, hat niemand: sysnote.net bekam auf eine eigene Anfrage eine Cloudflare-Prüfung und konnte die Seite nicht vergleichen. Nutzer fanden im lokalen Speicher von Firefox und Chrome Einträge auf cai_glistening_summit.next mit Zeitstempeln bis zum 28. Dezember, was auf einen Check-in auch außerhalb der App hindeutet.

Sift lässt sich nicht per Einstellung abschalten, es steckt in beiden Builds. Wer seinen Cache prüfen will, findet im Repository einen Befehl für den Mac, der nach Adressen von s-cdn.anthropic.com sucht; Kennungsfelder in einer Ausgabe sollten vor dem Teilen entfernt werden. Anthropic hat angekündigt, die Daten aus dem Umber-Finch-Test zu löschen; ob Datensätze zu Glistening Summit darunter fallen, hat das Unternehmen nicht gesagt.

## Quellen

- GitHub, DavidBellamy/claude-sift-beacon-evidence, angelegt 31.12.2026: https://github.com/DavidBellamy/claude-sift-beacon-evidence
- sysnote.net, „Claude Desktop 20.10192.1 drops Glistening Summit", 30.12.2026: https://sysnote.net/news/claude-desktop-20-10192-1-drops-glistening-summit-a-browser-device-signal-check
- Anthropic, „Removing a fraud prevention test from Claude", Hilfe-Artikel, 29.12.2026: https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
- Anthropic, Trust Center, Liste der Subprocessors, abgerufen 31.12.2026: https://trust.anthropic.com/subprocessors
- Notebookcheck, „Glistening Summit and Sift fingerprinters found in Claude after Umber Finch removal", 31.12.2026: https://www.notebookcheck.net/Glistening-Summit-and-Sift-fingerprinters-found-in-Claude-after-Umber-Finch-removal.1491946.0.html
- Hacker News, „Claude Sift Beacon Evidence", 31.12.2026: https://news.ycombinator.com/item?id=51130170
- r/Anthropic, „They just replaced the spyware with another", 31.12.2026: https://reddit.com/comments/1yxbzbi
- r/ClaudeCode, „Two new Anthropic Fingerprinting software found – Sift and Glistening Summit", 29.12.2026: https://reddit.com/comments/1ywsrey
- r/ClaudeAI, „What is Glistening Summit?", 29.12.2026: https://reddit.com/comments/1ywd1n6
