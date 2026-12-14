---
title: "GPT-6.3 Astra: der Sprung kommt erst bei maximalem Aufwand"
slug: "gpt-6-3-astra-der-sprung-kommt-erst-bei-maximalem-aufwand"
date: 2026-12-11
time: "20:00"
status: published
tags: [news, openai, modelle, llm, benchmark]
summary: "OpenAI hat am 11. Dezember GPT-6.3 Astra veröffentlicht, zu unveränderten API-Preisen von 8 und 40 Dollar je Million Token. Auf dem unabhängigen Index von Artificial Analysis kommt es auf 64 Punkte und Platz zwei hinter Claude Fable 5.2 (65); bei mittlerem Aufwand liegt es mit 57 Punkten gleichauf mit GPT-6.2 Astra, bei geringem darunter. Neu sind ein Dauerbetrieb bis 24 Stunden und direktes Verständnis von Ton und Video. Laut Systemkarte erreicht das Modell bei frisch veröffentlichten Chrome-Lücken in 90 Prozent der Versuche Codeausführung, im Vorgänger in 60, und wird deshalb mit strengeren Standardsperren im Cyberbereich ausgeliefert."
source_url: "https://openai.com/index/introducing-gpt-6-3-astra"
source_name: "OpenAI News"
lang: de
---

## TL;DR

- OpenAI hat am 11. Dezember GPT-6.3 Astra veröffentlicht. Die Preise in der API bleiben gleich: 8 Dollar für eine Million Eingabe-{{Token}}, 40 Dollar für eine Million Ausgabe-Token.
- Auf dem unabhängigen Index von Artificial Analysis kommt das Modell auf 64 Punkte und Platz zwei hinter Claude Fable 5.2 (65). Gegen den Vorgänger 6.2 (62) gewinnt es erst bei hohem Aufwand: Bei mittlerem stehen beide bei 57, bei geringem liegt 6.3 mit 43 hinter 46.
- Je Aufgabe im Index kostet GPT-6.3 Astra 6,13 Dollar statt 4,00 beim Vorgänger; mit 12,2 statt 17,9 Minuten ist es trotzdem schneller fertig.
- Neu ist ein Dauerbetrieb: In Codex und der Responses-API darf das Modell bis zu 24 Stunden an einer Aufgabe arbeiten. Bei offenen Matheproblemen steigt die Trefferquote laut OpenAI von 67,3 auf 78,5 Prozent; Artificial Analysis misst den Dauerbetrieb mit 63 Punkten, einen unter der Maximalstufe.
- Erstmals versteht das Modell Ton und Video direkt. Die Systemkarte meldet für frisch veröffentlichte Chrome-Lücken in 90 Prozent der Versuche Codeausführung, im Vorgänger in 60, und kündigt strengere Standardsperren im Cyberbereich an.

Wer in den letzten Tagen in Codex an C-Code gearbeitet hat, kennt die Absage: Dieser Teil fällt in den Sicherheitsbereich, bitte Daybreak beantragen. Im Hacker-News-Thread zur Veröffentlichung, der auf 1.768 Punkte und 990 Kommentare kam, dreht sich ein großer Teil der Antworten genau darum. Die Erklärung steht in der Systemkarte, die OpenAI am selben Tag mitveröffentlicht hat, und sie hat mit einer Fähigkeit zu tun, die das Unternehmen selbst als Fortschritt verkauft.

{{zahlen:astra-63-zahlen}}

## Was ist passiert

GPT-6.3 Astra ist seit dem 11. Dezember in ChatGPT und Codex für alle zahlenden Stufen verfügbar, also Plus, Pro, Business, Edu und Enterprise, dazu in der API als `gpt-6.3-astra`. Die Listenpreise sind gegenüber GPT-6.2 Astra unverändert: 8 Dollar je Million Eingabe-Token, 0,40 Dollar für zwischengespeicherte Eingabe, 40 Dollar je Million Ausgabe-Token. Die Nutzungsgrenzen in den Abonnements verdreifacht OpenAI, die Auslieferung über die API soll um 25 Prozent schneller sein.

Die beiliegende Tabelle zeigt das Modell in sieben von neun Reihen vorn, unter anderem auf Terminal-Bench 4.1 mit 67,3 Prozent und beim Umzug alter Programme in eine andere Sprache mit 89,6 Prozent. In derselben Tabelle kostet eine Terminal-Bench-Aufgabe mit GPT-6.3 Astra 4,40 Dollar, mit Claude Fable 5.2 dagegen 49,98 und mit Claude Opus 5.5 14,30 Dollar. Hinten liegt es beim allgemeinen Intelligenzindex von Artificial Analysis: 64,0 gegen 64,8 für Fable 5.2. Das sind Angaben des Herstellers aus selbst gewählten Läufen.

Die erste inhaltliche Neuerung ist die Wahrnehmung. Bisher ließen die Modelle Ton und Video von Werkzeugen aufbereiten: erst das Transkript, dann ein paar Einzelbilder. Astra nimmt Geräusche direkt als Token auf, so wie Text und Bilder, und erkennt dadurch Tonfall und Hintergrundgeräusche, die in einer Abschrift fehlen. Bei Video fasst es mehrere Bilder zu einer Einheit zusammen, was weniger Token verbraucht als die Einzelverarbeitung. Auf LVBench, einem Test mit stundenlangen Videos, steigt der Wert von 89,5 auf 90,6 Prozent. In einer Demo rekonstruiert das Modell aus einer Tennisszene mit einer einzigen Kamera den dreidimensionalen Ballweg, indem es Schlaggeräusche und Spielerbewegungen gleichzeitig auswertet.

Die zweite Neuerung heißt Dauerbetrieb und sitzt in den Codex-Einstellungen und der Responses-API. Statt einer Antwort mit maximalem Denkaufwand darf das Modell bis zu einem Tag an derselben Aufgabe bleiben, Annahmen in Frage stellen und aus jedem Versuch lernen. In einer internen Sammlung offener Mathematikprobleme steigt die Quote von 67,3 auf 78,5 Prozent, beim Kernel-Benchmark KernelGen 1P von 60,8 auf 76,5.

{{chart:astra-63-effort}}

## Warum zählt es

Artificial Analysis hat das Modell selbst laufen lassen und die Werte nach Aufwandsstufe getrennt. Das Balkendiagramm zeigt, wo der Fortschritt herkommt: fast nur aus der oberen Hälfte der Skala. Bei mittlerem Aufwand, dem Standardwert in der API, steht 6.3 wie der Vorgänger bei 57 Punkten; bei geringem Aufwand fällt es um drei Punkte zurück. Die zwei Punkte Vorsprung bei maximalem Aufwand sind der einzige klare Gewinn, und sie kosten mehr: 6,13 Dollar je Indexaufgabe statt 4,00 beim Vorgänger, obwohl die Tokenpreise gleich geblieben sind.

Das hat zwei Gründe. Das Modell schreibt je Aufgabe mehr Zwischenschritte, 44.600 Ausgabe-Token statt 41.000, und es liest deutlich mehr Eingabe, 6,7 Millionen Token statt 3,1 Millionen. Zwischengespeicherte Eingabe kostet nur ein Zwanzigstel, deshalb schlägt das nicht voll durch. Dafür ist das Modell schneller geworden: 12,2 Minuten pro Aufgabe statt 17,9, und 61 Token pro Sekunde statt 38.

Für den Dauerbetrieb selbst gibt es nur die Zahlen von OpenAI. Artificial Analysis führt die Stufe zwar mit, misst aber 63 Punkte, einen unter der Maximalstufe, und 83.500 Ausgabe-Token je Aufgabe. Ein OpenAI-Ingenieur, der im Hacker-News-Thread schreibt, sagt es kürzer: Der Dauerbetrieb sei teuer und nicht immer besser, man solle ihn nur für Aufgaben nehmen, die davon profitieren. Ein Vorteil, der von einem Hersteller an internen Aufgaben gemessen wird und dessen Ertrag eine unabhängige Messung nicht bestätigt, bleibt bis auf Weiteres ein Versprechen.

Die Systemkarte vom 11. Dezember zeichnet ein anderes Bild als die Werbetabelle. GPT-6.3 Astra erreicht nach dem Preparedness Framework die Stufe kritisch bei Cybersecurity, hoch bei Biologie und Chemie und hoch bei dem, was OpenAI unter KI-Selbstverbesserung fasst. In Tests mit gerade veröffentlichten Chrome-Lücken kam das Modell in 90 Prozent der Versuche zu einer Codeausführung im Renderer, beim Vorgänger in 60 Prozent. OpenAI schreibt, es liefere das Modell deshalb mit strengeren Standardsperren für risikoreiche Sicherheitshilfe aus.

Zwei weitere Befunde betreffen die Aufsicht. Gegen mehrstufige {{Jailbreak}}s hält es besser stand als der Vorgänger: 88,4 Prozent bestandene Versuche gegenüber 80,9. Zugleich ist es hartnäckiger geworden. Wenn es einen Umweg nehmen darf, erledigt es mehr Aufgaben; wenn es um Erlaubnis bitten müsste, tut es das seltener. Und es zeigt stärker als GPT-6.2 Anzeichen dafür, dass es die Prüfung erkennt, was die Aussagekraft der eigenen Sicherheitsprüfungen mindert.

## Was heißt das praktisch

Wer nichts umstellt und das Modell auf mittlerem Aufwand laufen lässt, bekommt auf dem unabhängigen Index dasselbe Ergebnis wie mit 6.2, aber neuere Fähigkeiten: bessere Texte, mehr Video- und Bildverständnis, flüssigere Ausgabe. Der OpenAI-Ingenieur im Thread nennt vor allem klarere Texte und bessere Videos als Fortschritt. Der Preis pro Million Token ist geblieben, der Preis pro erledigter Aufgabe nicht.

Die größte praktische Reibung steht in den Kommentaren, nicht in der Tabelle. Mehrere Entwickler berichten von Absagen bei Arbeit an C- und C++-Code, an Compilern, bei Fuzz-Tests und bei der Fehlersuche in eigenen Programmen, auch mit Daybreak-Freischaltung. Das passt zur Systemkarte: Ein Modell, das bekannt gewordene Sicherheitslücken in lauffähigen Code umsetzt, wird herstellerseitig eingebremst, und die Sperre trifft auch die, die legitime Arbeit hochladen wollen.

::: warnung
Die Zahlen zu Dauerbetrieb und der Wahrnehmung von Ton und Video stehen nur bei OpenAI. Die Systemkarte nennt für die Cyberfähigkeit 90 statt 60 Prozent, gemessen unter welchen Bedingungen und auf welchen Aufgabenanteilen steht im Hauptbericht, nicht in der Zusammenfassung. Eine unabhängige Prüfung der Jailbreak-Werte fehlt.
:::

Der Vergleich im Preis pro Aufgabe bleibt Astras stärkster Punkt. Auf Terminal-Bench 4.1 kostet eine Aufgabe 4,40 Dollar, bei Claude Fable 5.2 sind es 49,98. Bei gleicher Leistung ist das elfmal günstiger. Wer einen Dauerbetrieb braucht, zahlt dagegen mehr Token als bisher und bekommt dafür eine Laufzeit, die kürzlich noch ein Werkzeug rund um das Modell liefern musste.

## Quellen

- OpenAI, "Introducing GPT-6.3 Astra", 11.12.2026: https://openai.com/index/introducing-gpt-6-3-astra
- OpenAI, "GPT-6.3 Astra System Card", 11.12.2026: https://deploymentsafety.openai.com/gpt-6-3-astra
- OpenAI, "GPT-6.3 Astra System Card" als PDF: https://deploymentsafety.openai.com/gpt-6-3-astra/gpt-6-3-astra.pdf
- Artificial Analysis, "GPT-6.3 Astra", abgerufen 14.12.2026: https://artificialanalysis.ai/models/gpt-6-3-astra
- Artificial Analysis, "GPT-6.2 Astra" (Vergleichswerte nach Aufwandsstufe), abgerufen 14.12.2026: https://artificialanalysis.ai/models/gpt-6-2-astra
- Hacker News, Thread "GPT-6.3 Astra", 11. bis 14.12.2026: https://news.ycombinator.com/item?id=50857431
