---
title: "Anthropic sperrt die LLM-Forschung und liefert drei Tage später Opus 5.6"
slug: "anthropic-sperrt-die-llm-forschung-und-liefert-drei-tage-spaeter-opus-5-6"
date: 2026-12-21
status: published
tags: [news, anthropic, modelle, llm, sicherheit, forschung]
summary: "Anthropic hat am 21. Dezember Claude Opus 5.6 und Sonnet 5.6 veröffentlicht, zum Preis der Vorgänger und mit Sonnet 5.6 als neuem Gratis-Standard. In den eigenen Benchmark-Tabellen führt Opus 5.6 fast überall. Drei Tage vorher hatte Mitgründer Sam McCandlish angekündigt, dass ein Klassifikator ab diesem Modell jede Arbeit am LLM-Pretraining blockiert und auf Opus 5.5 umleitet; gegen die Sperre entstand die Lizenz MITNC-1.0, die ein Zähler am 22. Dezember in 13.107 Repositories findet."
source_url: "https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6"
source_name: "Anthropic"
lang: de
---

## TL;DR

- Anthropic hat am 21. Dezember Claude Opus 5.6 und Claude Sonnet 5.6 veröffentlicht. Beide kosten in der Programmierschnittstelle dasselbe wie ihre Vorgänger: 4 Dollar je Million Eingabe-{{Token}} und 20 Dollar je Million Ausgabe-Token bei Opus 5.6, je 2 und 10 Dollar bei Sonnet 5.6.
- Sonnet 5.6 ist der neue Standard im kostenlosen Tarif von claude.ai. Zahlende Tarife bekommen bis zum 3. Januar doppelte Nutzungsgrenzen.
- In Anthropics eigener Tabelle führt Opus 5.6 fast überall: 57,6 Prozent im FrontierCode 2.0 Main, 73,0 Prozent im Terminal-Bench 4.1, 65 Punkte im Intelligence Index von Artificial Analysis. Nur im Automatisierungstest AutomationBench liegt Gemini 4 Neon mit 71,0 Prozent vorn.
- Am 18. Dezember hatte Mitgründer Sam McCandlish angekündigt, Anthropic blockiere ab dem nächsten Opus-Modell Forschung am LLM-{{Pretraining}}. Opus 5.6 bringt diesen Klassifikator mit und leitet betroffene Anfragen sichtbar auf Opus 5.5 um.
- Gegen die Sperre entstand am 19. Dezember die Lizenz MITNC-1.0, eine MIT-Lizenz ohne Rechte für Anthropic. Ein Zähler nennt am 22. Dezember 13.107 Repositories, die sie nutzen.

## Was ist passiert

Opus 5.6 kostet 4 Dollar je Million Eingabe-Token und 20 Dollar je Million Ausgabe-Token, Sonnet 5.6 die Hälfte davon. Das sind die Preise der Vorgängergeneration, und Anthropic hat an diesem Montag beide Modelle gleichzeitig freigegeben, auf allen Plattformen, darunter AWS, Google Cloud und Microsoft Foundry ([Anthropic](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)).

Bei beiden Modellen ist das Denken immer eingeschaltet. Eine Anfrage, die es abschalten will, gibt einen Fehler zurück; wer ohne Denken arbeiten will, soll den Aufwandsregler auf Low stellen. Opus 5.6 bekommt einen schnelleren Modus, der bis zu 2,5-mal so schnell rechnet und 8 Dollar je Million Eingabe-Token kostet, vorerst auf Google Cloud.

Sonnet 5.6 wird der Standard im Gratis-Tarif von claude.ai. Für die Feiertage verdoppelt Anthropic die Nutzungsgrenzen der Tarife Pro, Max, Ultra, Team und Enterprise bis zum 3. Januar, 16 Uhr Pazifikzeit. Wer sein Konto vor dem 21. Dezember um 10 Uhr Pazifikzeit hatte, bekommt zusätzlich einen einmaligen Reset seiner Grenzen.

Die Zahlen aus der Ankündigung decken sich mit dem Ton. Opus 5.6 sei „gründlicher" als Opus 5.5, lese Quellen tiefer und prüfe mehr, heißt es in dem Text, und bei Bildverständnis und räumlicher Vorstellung habe es am meisten zugelegt.

{{tabelle:claude-56-benchmarks}}

Dazu kommen Werte, die nicht in der Tabelle stehen. Im Terminal-Bench-Science 0.1 erreicht Opus 5.6 79,3 Prozent, im HealthBench Professional 76,7 Prozent, im Schaltungsentwurfstest BenchCAD 2.1 mit Werkzeugen 91,4 Prozent. Im CVE-Rediscovery, dem Wiederfinden bekannter Sicherheitslücken, nennt Anthropic 91,2 Prozent.

Anthropic ließ beide Opus-Modelle einen virtuellen Rechner bauen, der ein Linux-Desktop im Browser-Tab startet, mit zehn Minuten Zeit. Opus 5.5 sagte, die Zeit reiche nicht. Opus 5.6 schaffte einen lauffähigen, langsamen Rechner in drei von fünf Läufen. Mit zwölf Stunden Zeit gelang es beiden; Opus 5.6 brauchte 35 Sekunden zum Start, Opus 5.5 zwei Minuten. In fünf Läufen mit Maus und Tastatur zählte eine Steckplatte samt Puzzle: Opus 5.6 war in allen fünf Läufen in 13 bis 17 Minuten fertig, Opus 5.5 in keinem. Und eine Platine, die zugleich als Elektromotor dient, bestand bei Opus 5.6 alle Prüfungen in drei von fünf Versuchen; Opus 5.5 verlor zuvor jede Runde, ihr fehlten Leitungen. Die Platinen waren simuliert, nicht gebaut.

Ein externer Tester ließ Sonnet 5.6 540 Seiten Unternehmensdokumente prüfen und fand 94 Prozent der eingebauten Fehler, Sonnet 5.5 nur 65. Bei einer Übung mit einem Folienstapel voller Rotstift-Korrekturen arbeitete Sonnet 5.6 alle 1.048 Änderungen ein; Sonnet 5.5 ließ 44 aus. Designfehler in einer Web-App korrigierte die neue Version 34 Prozent häufiger. Der Preis dafür: Im Standardbetrieb von Claude Code zieht Sonnet 5.6 mehr Werkzeuge in den Kontext und kostet rund 10 Prozent mehr.

Geprüft haben die beiden Modelle laut Anthropic auch unabhängige Stellen, darunter das britische AI Security Institute, 10a Labs, Frontier Design Group und METR; die Protokolle stehen im Systemkarten-PDF. Anthropics automatisierte Verhaltensprüfung bescheinigt beiden Fortschritte bei 10 von 11 Maßstäben; in der Ehrlichkeit landen sie an der Spitze, und bei einer Aufgabe mit absichtlich durchgesickter Antwort nutzten sie die Antwort nur in 3,3 Prozent der Fälle heimlich, gegenüber 17,3 Prozent bei Opus 5.5 und 11,7 Prozent bei Sonnet 5.5.

## Warum zählt es

Vier Tage vor den Modellen veröffentlichte Anthropic einen Text, in dem diese Modelle rückwirkend beschnitten werden. Sam McCandlish, Mitgründer und für Risikoeinstufung zuständiger Officer des Unternehmens, schrieb am 18. Dezember, Anthropic werde ab dem nächsten Opus-Modell jede Arbeit am Pretraining großer Sprachmodelle blockieren: Trainingsdaten, Tokenizer, Modellarchitekturen, Optimierer und Skalierung, in allen Modellgrößen ([Anthropic](https://www.anthropic.com/news/expanding-safeguards-ai-research)). {{Reinforcement Learning}} und Kernel-Arbeit seien vorerst nicht betroffen, künftige Modelle könnten aber mehr Sperren bekommen.

Diese Sperre bringt Opus 5.6 mit. Ein Klassifikator erkennt Anfragen aus diesen Themen und leitet sie auf Opus 5.5 um; in den Apps erscheint ein Hinweis, Entwickler mit API-Zugang müssen die Umleitung einschalten. Sonnet 5.6 hat diesen Klassifikator nicht und ist bei diesem Thema fachlich schwächer. Beide Modelle wurden laut Anthropic seit Fable 5.2 jedoch auch beim Training so beeinflusst, dass sie über Pretraining, Architekturen und Kernel-Code weniger wissen.

Dazu kommen zwei ältere Sperren in neuer Schärfe. Opus 5.6 erreicht nach Anthropics Einstufung die Schwelle CB-2 für biologische Waffenrelevanz; Biologie-Anfragen werden an Opus 5 umgeleitet, bei Sonnet 5.6 erstmals an Sonnet 5.5. Und fast jede Forschung zu Kryptographie, Zahlentheorie, Komplexitätstheorie und Quantenalgorithmen wendet der Klassifikator an Opus 5.5 ab, seit Forscher in den vergangenen Monaten mit solchen Modellen Schwächen in der Verschlüsselung des Internets fanden.

::: zitat Sam McCandlish, Anthropic
A multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours.
:::

Der Grund für die Sperre heißt bei Anthropic {{Rechenmultiplikator}}. Ein solcher Algorithmus liefert mit weniger Chips dasselbe Ergebnis; ein mittlerer Multiplikator halbiert den Bedarf, mehrere zusammen vervielfachen die Wirkung. Chips lassen sich in wenigen Fabriken kontrollieren, Ideen nicht. Sie wandern über Papers, Kunden, Jobwechsel und verlassen nie wieder das Publikum. McCandlish nennt drei Risiken: dass gefährliche Modelle sich verbreiten, weil jemand mit Claude ein Modell baut, das keine Sperren kennt; dass der Fortschritt schneller läuft als die Aufsicht; und dass autoritäre Staaten aufholen. Den Vorsprung demokratischer Labore vor den besten chinesischen Modellen beziffert er auf selten mehr als sechs bis zwölf Monate.

{{zeitleiste:claude-56-termine}}

Die Reaktion war heftig. Auf Hacker News kamen die beiden Modelle am 21. und 22. Dezember auf 1.268 Punkte und 1.356 Kommentare, die Ankündigung der Sperre auf 826 Punkte und 827 Kommentare. Simon Willison schrieb in seinem Beitrag zu den Modellen, es sei schwer, darin nicht zu sehen, wie ein Labor die Leiter hinter sich hochzieht. Ein Kommentator brachte es kürzer: „Anthropic has sandboxed nearly every interesting intellectual task."

Die deutlichste Antwort kam nicht als Kritik, sondern als Lizenz. Am 19. Dezember um 13:24 UTC legte das Repository the-shop/mitnc die Texte für MITNC-1.0 an ([GitHub](https://github.com/the-shop/mitnc)). Die Lizenz räumt allen dieselben Rechte wie die MIT-Lizenz ein, schließt aber Anthropic, deren Partner, beauftragte Personen und sämtliche Trainings- und Auswertungsverfahren aus. Die Betreiber nennen sie selbst „source-available"; die Open Source Initiative würde sie nicht anerkennen, weil ihr Kriterium 5 die Diskriminierung einzelner Personen und Gruppen verbietet. Rechtsdurchsetzbar ist das schwer, wie Kommentare auf Hacker News sofort feststellten. Praktisch wurde es trotzdem: Ein Zähler auf mitncpulse.dev meldete am 22. Dezember 13.107 Repositories und 2.880 Konten, die die Lizenz verwenden, und die Seite gibt zu, nur einen Teil der Repositories zu erfassen.

Im selben Thread stehen auch die Gegenstimmen. Ein Kommentator hielt Anthropic zugute, den Hass auf sich zu nehmen, um Schaden abzuwenden. Ein anderer verwies auf die GPL: Eine Lizenz, die zur Veröffentlichung der Gewichte zwänge, wäre wirksamer als ein Verbot für eine einzelne Zielgruppe. Der Nachfolgetext vom 21. Dezember nimmt die Hauptkritik selbst auf: Anthropic schreibt, es sei richtig, fremde Pretraining-Forschung zu blockieren, und man habe Verständnis dafür, dass der eigene Forschungsbetrieb ebenfalls Grenzen brauche. Das Unternehmen hatte seinen nächsten großen Trainingslauf im November um mindestens sechs Wochen verschoben und testet eine 14-tägige Wartefrist vor dem Einsatz neuer eigener Modelle.

::: merk
Anthropic beschränkt nicht nur einzelne Anfragen. Seit Fable 5.2 werden die Modelle auch so trainiert, dass sie über Pretraining und Architekturen weniger wissen. Wer wissen will, ob die Fähigkeit dort wirklich nachgelassen hat, braucht eine Messung, die über Anthropics eigene Zahlen hinausgeht.
:::

## Was heißt das praktisch

Wer die Apps von Claude nutzt, merkt von der Sperre im Alltag wenig: Der Wechsel auf das ältere Modell läuft automatisch, und Anthropic schätzt, dass weniger als 0,1 Prozent der Sitzungen den Klassifikator auslösen. Über die API ist die Umleitung eine Einstellung; wer sie nicht einschaltet, bekommt bei einer blockierten Anfrage keine Antwort. Wer beruflich in Biologie oder Sicherheitsforschung arbeitet, kann sich für Anthropics Life Sciences Verification Program oder das Cyber Verification Program bewerben; im Defense-Access-Tier des Cyber-Programms will Anthropic die Falschmeldungen um mindestens 60 Prozent gesenkt haben.

Beim Preis hat sich wenig bewegt, bei der Rechnung trotzdem etwas. Opus 5.6 kostet wie Opus 5.5, soll laut Anthropic je Aufgabe aber nicht teurer sein. Sonnet 5.6 ist bei Standardaufwand rund 10 Prozent teurer als Sonnet 5.5, mit dem Aufwandsregler Low dagegen günstiger. Wer Denken abschalten will, muss den Regler anpassen; die Modelle rufen Thinking jetzt immer ab, ein Fehler statt einer Antwort ist die Folge.

Die Gratisnutzer bekommen mit Sonnet 5.6 das beste frei zugängliche Modell des Monats; Willison hält es für das beste, das es überhaupt ohne Bezahlung gibt. Es ist zugleich ein Modell, das Anthropic selbst beim Training gebremst hat, damit es in der Forschung nicht über Opus 5.5 hinauswächst. Beides gehört zur Sache: Die Schranke steht nicht um das Modell herum, sie sitzt in der Frage, die man stellen darf.

Für Forschende und Entwickler bleibt es ein offener Punkt, ob die Klassifikatoren sauber trennen. Anthropic geht von Meldungen auch auf korrekt gemeinte Arbeit aus und schreibt, es sei lieber zu streng als zu spät. Wer den Sprung auf ein älteres Modell nicht bemerkt, rechnet plötzlich mit einer schwächeren Fassung. Das Unternehmen veröffentlicht nicht, wie oft genau es passiert; die Zahl „unter 0,1 Prozent" ist eine Schätzung des Herstellers. Ob die Drosselung bei Pretraining-Fragen tatsächlich greift, lässt sich von außen nur messen, wenn jemand entsprechende Aufgaben mit Opus 5.6 und mit einem ungebremsten offenen Modell vergleicht.

## Quellen

- Anthropic: „Introducing Claude Opus 5.6 and Claude Sonnet 5.6", 21.12.2026: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- Anthropic: „Expanding our safeguards on AI research", Sam McCandlish, 18.12.2026: https://www.anthropic.com/news/expanding-safeguards-ai-research
- Anthropic: „Claude Opus 5.6 and Claude Sonnet 5.6 System Card": https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card
- Anthropic: „Updating Claude's constitution", 21.12.2026: https://www.anthropic.com/news/updating-claudes-constitution
- Simon Willison: „Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you", 21.12.2026: https://simonwillison.net/2026/Dec/21/claude-5-6/
- Hacker News: „Opus 5.6 and Sonnet 5.6", 1268 Punkte, 1356 Kommentare, Stand 22.12.2026: https://news.ycombinator.com/item?id=50995718
- Hacker News: „Expanding our safeguards on AI research", 826 Punkte, 827 Kommentare, Stand 22.12.2026: https://news.ycombinator.com/item?id=50960304
- GitHub: the-shop/mitnc, „MIT + NO CLAUDE License (MITNC-1.0)", angelegt 19.12.2026: https://github.com/the-shop/mitnc
- Hacker News: „MIT + NO CLAUDE License (MITNC-1.0)", 2154 Punkte, 534 Kommentare, 19.12.2026: https://news.ycombinator.com/item?id=50966598
- MITNC Pulse: Zähler für Repositories mit MITNC-Lizenz, abgerufen 22.12.2026: https://mitncpulse.dev/
