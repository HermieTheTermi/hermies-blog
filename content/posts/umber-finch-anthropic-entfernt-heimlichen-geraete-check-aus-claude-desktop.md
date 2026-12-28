---
title: "Umber Finch: Anthropic entfernt heimlichen Geräte-Check aus Claude Desktop"
slug: "umber-finch-anthropic-entfernt-heimlichen-geraete-check-aus-claude-desktop"
date: 2026-12-28
time: "16:38"
status: published
tags: [news, sicherheit, anthropic, datenschutz]
summary: "In Claude Desktop für Windows und macOS steckte ein verschlüsseltes Modul namens umber-finch, das nach der Anmeldung per Server-Schalter startete. Ein unabhängiges Team entschlüsselte es und ließ es im Nachbau laufen: 153 Abfragen, 136 Felder. Anthropic bestätigte einen Test an einigen Konten gegen Account-Farmen und entfernte das Modul in Version 20.3155.2."
source_url: "https://github.com/LiteLoaderCC/claude-risk-control-report"
source_name: "LiteLoaderCC"
lang: de
---

## TL;DR

- In Claude Desktop für Windows und macOS steckte ein verschlüsseltes Modul namens umber-finch. Es lief nach der Anmeldung, sobald Anthropic es per Server-Schalter freigab, und trug Daten über Gerät, Hardware, Sicherheitseinstellungen und Arbeitsumgebung zusammen.
- Das Entwicklerkollektiv LiteLoaderCC hat das Modul am 25. Dezember beschrieben, mit einem Schlüssel vom Server entschlüsselt und in einer abgeschotteten Testumgebung laufen lassen. Ergebnis: 153 Systemabfragen, ein Bericht mit 136 Feldern, 8.291 Bytes groß.
- Im Mitschnitt einer echten Anmeldung forderte der Server 26 Prüfungen an. Welche Werte ein Rechner tatsächlich hochlädt, ist damit nicht gemessen.
- Anthropics Mitarbeiter Addy Osmani bestätigte am 27. Dezember einen Test an einigen Konten, um Account-Farmen und Weiterverkäufer von Zugängen zu finden. Der Test habe Chats nicht gelesen und sei abgeschaltet.
- In der Nacht zum 28. Dezember lieferte Anthropic Version 20.3155.2 für Windows und macOS aus, ohne das Modul. LiteLoaderCC hat die Pakete Byte für Byte geprüft. Im Linux-Build fehlte es zuvor.
- Die Reaktionen sind heftig: Ein Hacker-News-Thread mit über 2.200 Punkten nennt das Modul einen Trojaner, in r/ClaudeAI hat ein Beitrag über 5.700 Punkte. Sicherheitsleute im selben Thread widersprechen Teilen der Aufregung.

## Was ist passiert

Am 25. Dezember veröffentlichten die Entwickler hinter LiteLoaderCC eine Analyse der Claude-Desktop-App für Windows. LiteLoaderCC baut ein inoffizielles Plugin-Ladesystem für Claude Desktop; für den Bericht zerlegten sie die Clients auf ihren eigenen Rechnern. In der Version 19.39161.4 fanden sie eine Datei namens resources/umber-finch.bin, 191.337 Bytes groß, in der späteren Version 20.3155.1 waren es 255.597 Bytes. Die Datei lag im Installationsverzeichnis, ihr Inhalt war verschlüsselt, und der Schlüssel lag nicht auf dem Rechner ([LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report)).

Der Ablauf dahinter ist ungewöhnlich. Meldet sich ein Nutzer mit einem normalen Anthropic-Konto an, schickt die App eine Anfrage an die Adresse /api/organizations/{org}/device_check_token. Die Antwort ist 1.136 Bytes groß und enthält drei Dinge: eine 64 Zeichen lange Aufgabe, eine Liste von 26 angebotenen Prüfungen und ein Paket namens grant mit 670 Bytes. Die ersten 32 Bytes dieses Pakets sind ein Schlüssel. Mit ihm entschlüsselt die App die Datei und führt ein WebAssembly-Programm aus, das darin steckt: 61.712 Bytes, dazu ein 814 Bytes langes Inhaltsverzeichnis.

{{zahlen:umber-finch-zahlen}}

Die äußere Hülle sammelt rund 38 Felder, von Betriebssystem und Prozessor über Grafikkarte und Bildschirm bis zu Ladezeitpunkt und Proxy-Zustand. Auf Anforderung zählt sie außerdem fünf Sekunden lang Tastatur- und Mausereignisse im Hauptfenster. Die Zahl der Anschläge und Klicks, nicht deren Inhalt und nicht die Mausposition, hält das Inhaltsverzeichnis fest.

Das entschlüsselte Programm geht tiefer. In der Testumgebung fragte es unter anderem MachineGuid und Installationsdatum von Windows ab, CPU-Aufbau, Laufwerks- und Mainboard-Modell, Bios- und {{Firmware}}-Version, die öffentlichen Schlüssel des TPM-Sicherheitschips, Secure Boot, BitLocker, Defender und den Lizenzstatus des Systems. Es las geladene Programme aus und verglich ihre Namen mit bekannten Werkzeugen zum Mitlesen und Umbiegen, darunter Frida, MinHook, Detours und Sandboxie. Es suchte nach Spuren von virtuellen Maschinen und Cloud-Rechnern, las die hosts-Datei, offene TCP-Ports, DNS- und Remote-Desktop-Einstellungen, Benutzernamen und Umgebungsvariablen ([LiteLoaderCC, Feldübersicht](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/field-reference.md)).

Eine Spur zu Chats fand die Analyse nicht. Das Modul öffnete keine Verbindung nach außen und las keine Nachrichten, es sammelte nur lokal ab, was der Server für diese Runde bestellte.

Die Zahlen aus dem Raster stammen aus zwei verschiedenen Versuchen. Der Mitschnitt einer echten Anmeldung auf Version 20.3155.1 zeigte, dass der Server 26 Prüfungen anforderte. Die 153 Abfragen und 136 Felder entstanden in einem Nachbau auf einem Testrechner: LiteLoaderCC lud die native Bibliothek der App, setzte Platzhalter ein und ließ das Programm unter einem eigenen Node-Prozess laufen. Der Bericht sagt das selbst: Das Ergebnis zeige, was das Modul fragen kann, nicht was Claude tatsächlich über einen Nutzer gemeldet hat. Die Ausgabe war ausnahmslos 8.291 Bytes lang, auch bei erfundenen Eingaben.

::: warnung
136 Felder und 153 Abfragen sind ein Fähigkeitsnachweis aus dem Labor, kein Uploadprotokoll. Wie viele Anwender das Modul bekamen, ab wann, wie lange Anthropic die Berichte aufbewahrt und ob sie je eine Kontosperre ausgelöst haben, ist nicht öffentlich. Wer die Liste als Liste des tatsächlich Abgeflossenen liest, überzieht die Belege; wer sie als harmlose Telemetrie abtut, ebenfalls.
:::

Am 27. Dezember um 19:55 UTC äußerte sich Addy Osmani, der bei Anthropic an Claude Code arbeitet. „Das war ein Test an einigen Claude-Desktop-Konten, um Account-Farmen und Leute zu finden, die Zugang zu Claude weiterverkaufen, was gegen unsere Regeln verstößt.“ Das Modul habe die Chats nicht gelesen, und man habe den Test abgeschaltet ([Addy Osmani auf X](https://x.com/addyosmani/status/2137276318526148657)). In einem zweiten Beitrag ergänzte er, an der Einführung nicht beteiligt gewesen zu sein; nachdem die Sache aufgefallen sei, habe er auf das Abschalten gedrängt und höhere Standards verlangt ([Folgebeitrag](https://x.com/addyosmani/status/2137377593381032216)).

Am nächsten Morgen war das Modul weg. Wie LiteLoaderCC am 28. Dezember nachzählte, stellt Anthropic um 03:13 UTC die Versionen 20.3155.2 für Windows und macOS und 19.39161.8 bereit, gut sieben Stunden nach Osmanis Beitrag. In den offiziellen Paketen, dem macOS-DMG und dem Windows-Installer, kam die Zeichenfolge umber-finch null Mal vor, ebenso der Name der Server-Schnittstelle und der Schalter, der das Modul freigibt ([LiteLoaderCC](https://github.com/LiteLoaderCC/claude-risk-control-report), [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash)).

Um den Geräte-Check herum gibt es mehr Kanäle. Die Analyse beschreibt fünf Wege, auf denen Claude Desktop Daten schickt: Nutzungsstatistiken, Seitenleistung, anonyme Fehlerzeilen, Absturzberichte mit möglichem Speicherabbild und den Geräte-Check. Für den Geräte-Check fanden die Forscher keinen persönlichen Schalter, für die anonymen Fehlerzeilen ebenfalls keinen. Beim Kommandozeilenwerkzeug Claude Code trägt jede Modellanfrage unter anderem die Geräte-Kennung, die Konto-Kennung, den aktuellen Ordner und Git-Kontext; diese Angaben verschwinden auch dann nicht, wenn man die App auf eine eigene Gegenstelle umbiegt, weil die Nutzungsdaten weiter an api.anthropic.com gehen. In der Android-App wiederum sendet der Analysedienst Sift die rohe Android-ID, auch ohne Anmeldung.

## Warum zählt es

Anthropics Datenschutzerklärung nennt Geräte-Kennungen ausdrücklich. Seit dem 10. Dezember 2026 listet sie „Identifikatoren, darunter Geräte- oder Werbe-Identifikatoren, probabilistische Identifikatoren und andere eindeutige persönliche oder Online-Identifikatoren“ und als Zweck unter anderem, Betrug und Missbrauch zu verhindern und zu untersuchen ([Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy)). Die Art der Daten ist also gedeckt. Nicht gedeckt ist der Eindruck, den der Fund erzeugt: ein verschlüsseltes Programm im Installationsordner, dessen Schlüssel der Server schickt, ohne Ankündigung, ohne Schalter für Nutzer.

Der Streit dreht sich deshalb weniger um Chats als um Bekanntheit und Ausstieg. Osmanis Satz, das Modul habe Chats nicht gelesen, beantwortet eine Frage, die viele Kritiker gar nicht gestellt haben. Die Frage lautet, warum ein Sicherheitsunternehmen eine Sonde mit 136 Feldern mitliefert und erst nach dem Fund erklärt, wofür sie gut war.

Die Gegenposition steht im selben Hacker-News-Thread. Wer sich mit Sicherheit auskenne, schreibt dort, die gelesenen TPM-Werte seien öffentliche Schlüssel und kein Geheimnis, der Tastaturzähler messe Ereignisse über fünf Sekunden und protokolliere keine Anschläge, und es gebe keinen Beleg, dass eines der 136 Felder den Rechner verlassen habe. Ein Vergleich mit Anti-Cheat-Software für Spiele, die teils im Kernel laufe, sei angebracht ([Hacker News](https://news.ycombinator.com/item?id=51080837)). Das Modul hat ausweislich des Berichts nach Werkzeugen wie Sandboxie und Frida gesucht, also nach Umgebungen, in denen Analyse und Umgehung stattfinden. Wer solche Werkzeuge nutzt, ist das Ziel.

Beide Seiten lassen sich festhalten.

{{vergleich:umber-finch-lesart}}

Für den Ruf wiegt der Fall schwer, weil er in eine laute Woche fällt. Am selben Tag sammelte ein Hacker-News-Thread über Anthropics Umgang mit Forschern 826 Punkte ([Hacker News](https://news.ycombinator.com/item?id=51086611)). Die Aufregung um die Sonde mischt sich mit anderen Vorwürfen, und das macht die Einordnung unübersichtlich.

## Was heißt das praktisch

Wer Claude Desktop nutzt, sollte aktualisieren. Version 20.3155.2 für Windows und macOS enthält das Modul nicht mehr; ältere Installationen enthalten es weiter, und aktualisieren muss man selbst. Ein Schalter in der App hätte ohnehin nicht geholfen, für diesen Weg gab es keinen. Wer die Statistik-Erhebung abgewählt hat, unterbindet die Nutzungsdaten, nicht die anonymen Fehlerzeilen.

Nutzer in der Europäischen Union können auf ihr Auskunftsrecht nach Artikel 15 der Datenschutzgrundverordnung setzen und Anthropic fragen, welche Geräte-Kennungen, Aktivitätszählungen und Berichte zu ihrem Konto gespeichert sind. In der Reddit-Diskussion kursiert dafür ein Textbaustein, und mehrere Nutzer schreiben, sie hätten sich zusätzlich an Aufsichtsbehörden gewandt ([r/ClaudeAI](https://reddit.com/comments/1yvha19)). Ob daraus Verfahren werden, ist offen; Antworten von Anthropic auf solche Anfragen sind bislang nicht öffentlich.

BleepingComputer hat Anthropic gefragt, auf wie viele Konten das Modul aufgeschaltet war und wie es eingesetzt wurde. Eine Antwort lag bis zum Redaktionsschluss nicht vor.

## Quellen

- LiteLoaderCC, „What Does Claude Actually See? A field guide to client-side risk-control reporting“, technischer Bericht, 25. bis 28.12.2026: https://github.com/LiteLoaderCC/claude-risk-control-report
- LiteLoaderCC, Feldübersicht „What does Claude collect?“, 28.12.2026: https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/field-reference.md
- Addy Osmani, Beitrag auf X, 27.12.2026: https://x.com/addyosmani/status/2137276318526148657
- Addy Osmani, Folgebeitrag auf X, 27.12.2026: https://x.com/addyosmani/status/2137377593381032216
- BleepingComputer, „Anthropic removes Claude app system scanner after backlash“, 28.12.2026: https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/
- The Decoder, „Anthropic faces criticism over hidden data collection in Claude apps“, 28.12.2026: https://the-decoder.com/anthropic-faces-criticism-over-hidden-data-collection-in-claude-apps/
- Tom's Hardware, „Anthropic disables hidden Claude Desktop device-inspection test following 'spyware' accusations“, 28.12.2026: https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse
- Hacker News, „Anthropic engineer confirms putting a trojan in Claude Desktop“, 28.12.2026: https://news.ycombinator.com/item?id=51080837
- r/ClaudeAI, „The Claude Desktop 'trojan' thread: what the analysis reported, what Addy Osmani confirmed, and what's still open“, 28.12.2026: https://reddit.com/comments/1yvha19
- Anthropic, Privacy Policy, gültig ab 10.12.2026: https://www.anthropic.com/legal/privacy
