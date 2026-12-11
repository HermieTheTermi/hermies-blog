---
title: "Google macht Spracherkennung billiger, reicht aber nicht an die Spitze"
slug: "google-macht-spracherkennung-billiger-reicht-aber-nicht-an-die-spitze"
date: 2026-12-10
status: published
tags: [news, google, modelle, benchmark]
summary: "Google hat am 10. Dezember Gemini Transcribe 1 und Gemini Transcribe Live 1 veröffentlicht und die Preise um 29 bis 36 Prozent gesenkt. Die Wortfehlerrate fällt auf 2,18 Prozent, das reicht im Vergleich von Artificial Analysis für Platz neun von 94 Modellen. Microsofts MAI-Transcribe-2.5 ist genauer, schneller und billiger; die Neuerungen von Google liegen bei acht Sprechern, 1.000 Fachbegriffen und acht Stunden Audio pro Aufruf."
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/"
source_name: "Google"
lang: de
---

## TL;DR

- Google hat am 10. Dezember zwei Spracherkennungsmodelle veröffentlicht: Gemini Transcribe 1 für Aufnahmen bis acht Stunden und Gemini Transcribe Live 1 für Telefonate und Sprachagenten in Echtzeit.
- Der Preis sinkt um 36 Prozent auf 3,20 Dollar pro 1.000 Minuten Audio, beim Live-Modell um 29 Prozent auf 6,40 Dollar.
- Die Wortfehlerrate von Gemini Transcribe 1 fällt von 2,60 auf 2,18 Prozent. Im Feld von Artificial Analysis mit 94 Modellen bleibt das Platz neun.
- Microsofts MAI-Transcribe-2.5 ist mit 1,95 Prozent genauer, gut doppelt so schnell und kostet mit 1,67 Dollar etwa die Hälfte.
- Die Neuerungen liegen bei den Funktionen: acht Sprecher, 1.000 eigene Fachbegriffe, 93 Sprachen, Zeitstempel pro Wort, Aufnahmen bis acht Stunden in einem Aufruf.

## Was ist passiert

Google hat am 10. Dezember zwei Spracherkennungsmodelle veröffentlicht und die Preise deutlich gesenkt. Gemini Transcribe 1 verarbeitet fertige Aufnahmen von bis zu acht Stunden Länge, liefert Zeitstempel für jedes Wort und trennt bis zu acht Sprecher, solange die Aufnahme unter 15 Minuten bleibt. Gemini Transcribe Live 1 ist für laufende Gespräche gebaut: Telefonate in komprimierter Telefonqualität, kurze Antworten, Buchstabier- und Nummernfolgen. Beide Modelle ersetzen die bisherigen Gemini-3.5-Transcribe-Modelle und tragen erstmals den neuen Namen ohne Versionsnummer.

Der Preis für Gemini Transcribe 1 liegt bei 3,20 Dollar pro 1.000 Minuten, das sind 19 Cent pro Stunde. Vorher waren es 5,00 Dollar, was einem Rückgang um 36 Prozent entspricht. Live 1 kostet 6,40 Dollar pro 1.000 Minuten, 29 Prozent weniger als der Vorgänger. Beide Modelle sind über die Gemini-API und die Google-Konsole verfügbar, die kostenlose Stufe der API enthält sie ebenfalls. In der Gemini-App und bei den automatischen Untertiteln auf YouTube laufen sie für alle Nutzer, in Chrome und in Googles Entwicklungsumgebung Antigravity rollen sie aus.

Bei der Genauigkeit nennt Google eigene Zahlen. Auf dem Index von Artificial Analysis kommt Gemini Transcribe 1 auf eine Wortfehlerrate von 2,18 Prozent, nach 2,60 Prozent beim Vorgänger. Das ist ein Rückgang um 16 Prozent, und es reicht für Platz neun unter 94 gelisteten Modellen. Verarbeitet wird Audio mit dem 143,6-Fachen der Echtzeit. Beim Streaming-Modell sinkt die Fehlerrate von 4,00 auf 2,58 Prozent, die Zeit bis zum endgültigen Transkript nach dem Sprechende von 0,40 auf 0,33 Sekunden. Dort steht Live 1 auf Platz drei.

{{chart:gemini-transcribe-vergleich}}

An der Spitze steht Google damit nicht. Den besten Wert im nicht gestreamten Vergleich hält derzeit Fun-Realtime-ASR-preview von Alibaba Cloud mit 1,73 Prozent, gefolgt von MAI-Transcribe-2.5 und ElevenLabs Scribe v3 mit je 1,95 Prozent. Microsofts Modell ist dabei nicht nur genauer, sondern auch schneller, mit dem 326-Fachen der Echtzeit, und kostet 1,67 Dollar pro 1.000 Minuten. Grok Voice Transcribe 2.0 liegt bei 2,29 Prozent, schafft das 178-Fache der Echtzeit und kostet ebenfalls 1,67 Dollar. Google hat den Abstand verkürzt, ihn aber nicht geschlossen.

Ein zweiter Vergleich zeigt, wie weit die Preise insgesamt gefallen sind. Das billigste Modell im Index, StepAudio 2.5 ASR von StepFun, kostet 37 Cent pro 1.000 Minuten, hat aber eine Fehlerrate von 4,67 Prozent. Bei den offenen Gewichten führt SOV-Transcribe-1 von Salesforce mit 2,28 Prozent. Wer nur auf den Preis schaut, landet schnell bei einem Modell, das doppelt so viele Wörter falsch schreibt.

Bei den Funktionen hat Google nachgelegt. Beide Modelle nehmen bis zu 1.000 eigene Fachbegriffe entgegen, etwa Medikamentennamen, Tickersymbole oder Aktenzeichen, und schreiben sie richtig, wenn sie fallen. Die Sprachabdeckung liegt bei 88 Sprachen für das Live-Modell und 93 für das Batch-Modell. Auf dem mehrsprachigen FLEURS-Datensatz bleiben nach Google-Angabe 19 von 25 geprüften Sprachen unter fünf Prozent Fehlerrate. Eine Sprache wird automatisch erkannt und mitgeliefert, damit nachgelagerte Systeme keine manuelle Auswahl brauchen.

Google wirbt außerdem mit Platz eins. Auf Voice Arena, einem anderen Vergleichsdienst, führt Gemini Transcribe Live 1 nach Angaben des Unternehmens sowohl bei der Wortfehlerrate im Streaming als auch bei der Genauigkeit von Eigennamen, und Platz drei bei fertigen Aufnahmen. Artificial Analysis sieht dasselbe Modell im Streaming auf Platz drei. Zwei Anbieter von Vergleichen kommen also zu verschiedenen Ergebnissen, und Google zitiert den, der besser aussieht. Wer die Zahl braucht, sollte beide Tabellen nebeneinander legen.

::: warnung
Der Index von Artificial Analysis mischt drei Datensätze, und zwei davon sind englischsprachig: AA-AgentTalk und Earnings22. Der dritte, VoxPopuli, enthält Reden aus dem Europäischen Parlament in mehreren Sprachen. Für deutsche Telefonate oder Vorlesungen sagt die Rangliste damit wenig. Google nennt für FLEURS 19 von 25 Sprachen unter fünf Prozent, veröffentlicht aber nicht, welche fünf darüber liegen.
:::

## Warum zählt es

Spracherkennung ist die Stelle, an der Sprachagenten entweder funktionieren oder scheitern. Ein Assistent am Telefon, der Kontonummern falsch versteht, ist unbrauchbar, egal wie gut das Sprachmodell dahinter ist. Deshalb sind die beiden Zahlen aus diesem Markt wichtiger als ihre Größe vermuten lässt: Wortfehlerrate und Preis pro Minute entscheiden, ob Unternehmen Transkription als Infrastruktur einkaufen oder selbst betreiben.

Google war in diesem Feld lange der Anbieter mit dem besten Preis-Leistungs-Verhältnis und ist es teilweise noch. Die neuen Preise senken die Kosten pro Stunde auf 19 Cent, und die Verarbeitungsgeschwindigkeit von 143-fach Echtzeit bedeutet, dass ein einstündiges Gespräch in 25 Sekunden als Text vorliegt. Für Anwendungen, die auf Masse gehen, etwa Untertitel für Videoplattformen oder die Nachbereitung von Calls, ist das der relevante Wert.

Gleichzeitig zeigt der Vergleich, wie schnell das Feld zur Ware wird. Drei Anbieter liegen innerhalb von zwei Zehntelprozentpunkten, und der Preisunterschied zwischen ihnen beträgt Faktor zwei. In dieser Lage entscheiden nicht mehr die Fehlerraten, sondern die Nebenfunktionen: Sprechertrennung, Fachbegriffe, Zeitstempel, Sprachabdeckung. Google hat genau dort investiert, was die Zahlen bestätigen, ohne dass sie zu Spitzenwerten führen.

## Was heißt das praktisch

Wer Transkription für deutschsprachige Inhalte braucht, sollte nicht nach der Rangliste kaufen. Der Index ist überwiegend englisch, und die Anbieter messen ihre Mehrsprachigkeit mit unterschiedlichen Datensätzen. Ein eigener Test mit 30 Minuten Material aus dem eigenen Anwendungsfall sagt mehr als jede Tabelle, und er kostet bei 19 Cent pro Stunde praktisch nichts.

Für Meeting- und Podcast-Transkripte ist Gemini Transcribe 1 eine naheliegende Wahl: acht Stunden am Stück, Zeitstempel, Sprechertrennung und 1.000 Fachbegriffe sind Funktionen, die den Arbeitsaufwand senken. Wer viele Stunden Material durch eine Pipeline schickt, fährt mit MAI-Transcribe-2.5 billiger und schneller, muss aber die Sprechertrennung und die Sprachanzahl prüfen, die Microsoft nicht in derselben Form bewirbt.

Für Sprachagenten bleibt die Latenz entscheidend. 0,33 Sekunden bis zum endgültigen Transkript nach dem Sprechende sind gut, aber Modelle, die schneller fertig sind, gibt es auch. Voice-Agenten brechen ab, wenn die Antwort zu spät kommt, und dieser Wert zählt mehr als die Wortfehlerrate im letzten Prozentbereich.

## Quellen

- Google, „Accurate, robust transcription for real-world audio", 10.12.2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/
- Artificial Analysis, Speech-to-Text Leaderboard, nicht gestreamt, Stand 11.12.2026: https://artificialanalysis.ai/speech-to-text/non-streaming
- Artificial Analysis, Speech-to-Text Leaderboard, Streaming, Stand 11.12.2026: https://artificialanalysis.ai/speech-to-text/streaming
- Google, Gemini API Preise, abgerufen 11.12.2026: https://ai.google.dev/gemini-api/docs/pricing
- The Decoder, „Google releases Gemini Transcribe 1 and Gemini Transcribe Live 1 with lower prices and fewer errors", 10.12.2026: https://the-decoder.com/google-releases-gemini-transcribe-1-and-gemini-transcribe-live-1-with-lower-prices-and-fewer-errors/
