---
title: "Agenten schicken 79 Prozent der Token, aber nur 54 Prozent des Geldes"
slug: "agenten-schicken-79-prozent-der-token-aber-nur-54-prozent-des-geldes"
date: 2026-12-08
status: published
tags: [news, agenten, llm, benchmark]
summary: "OpenRouter hat für seinen Jahresbericht 3,13 Billiarden Token aus 209 Milliarden Anfragen ausgewertet: Agenten sind der größte Kunde geworden, der Preis pro Million Token fiel um 84 Prozent. Der Bericht zeigt, wie weit Volumen und Ausgaben auseinanderlaufen, und wo die Grenzen der Stichprobe liegen."
source_url: "https://openrouter.ai/state-of-ai/2026"
source_name: "OpenRouter, State of AI 2026"
lang: de
---

## TL;DR

- OpenRouter hat für seinen Jahresbericht 3,13 Billiarden Token aus 209 Milliarden Anfragen ausgewertet, 25-mal so viele Token wie im Vorjahr.
- Agenten schicken im November 79 Prozent aller Token, aber nur 21 Prozent der Anfragen.
- An den Ausgaben haben sie 54 Prozent; geschlossene Modelle holen weiter knapp drei Viertel des Geldes.
- Der Preis pro Million Token fiel von 0,88 auf 0,14 Dollar. Den größten Anteil daran hat das Caching, nicht die Preisliste der Labore.
- Alle Zahlen kommen von einer einzigen Plattform, und Abos fehlen darin. Genau dort sitzt ein großer Teil des Marktes.

## Was ist passiert

OpenRouter vermittelt Modellanfragen an mehr als hundert Anbieter und rechnet pro Token ab. Am 8. Dezember hat die Firma ihren Jahresbericht vorgelegt: 3,13 Billiarden Token, 209 Milliarden Anfragen, zwölf Monate bis Ende November. Es ist eine der größten öffentlich ausgewerteten Stichproben bezahlter Modellnutzung.

{{zahlen:openrouter-jahr}}

Die Tokenmenge wuchs gegenüber dem Vorjahr um das 25-Fache, von 127 Billionen auf 3,13 Billiarden. Die Ausgaben stiegen nur um das Neunfache. Hinter dieser Schere steckt ein Wechsel in der Kundschaft. Im Dezember 2025 kamen 19 Prozent der Token von Schlüsseln, die die Plattform als agentisch einstuft. Im November waren es 79 Prozent.

Ein {{Agent}} ruft ein Modell für eine Aufgabe Dutzende Male auf, mit Werkzeugresultaten, Dateien und der eigenen bisherigen Arbeit im Kontext. Im Oktober trug eine agentische Anfrage im Schnitt 86.200 {{Token}}, eine menschliche rund 3.500. Trotzdem machen agentische Schlüssel nur 21 Prozent der Anfragen aus, weil sie viel mehr Token je Aufruf bewegen.

{{chart:openrouter-agenten}}

## Warum zählt es

Der Bericht beantwortet eine Frage, über die sonst viel geraten wird: wofür Firmen ihr Geld tatsächlich ausgeben. Und er zeigt, dass der Preisverfall nicht dort entsteht, wo man ihn vermutet. Eine Million bezahlter Token kostete in der ersten Januarwoche 0,88 Dollar, in der Woche bis zum 23. November 0,14 Dollar. Das sind 84 Prozent weniger.

Hätten die Labore einfach ihre Listenpreise gesenkt, wäre die Sache schnell erklärt. Sie haben es nur zum kleinen Teil getan. Drei Verschiebungen im Verkehr selbst tragen fast den ganzen Rückgang: Caching 33 Prozentpunkte, der Wechsel zu offenen Gewichten 28 Punkte, ein Verhältnis von mehr Eingabe zu Ausgabe 16 Punkte. Neue, günstigere Nachfolgemodelle kommen auf drei Punkte.

{{chart:openrouter-preistreiber}}

Caching heißt: Wiederholt sich der Anfang einer Anfrage, liest der Anbieter ihn aus dem Zwischenspeicher, und das kostet einen Bruchteil des frischen Preises. Bei agentischen Schlüsseln kamen im November 91 Prozent der Eingabe-Token aus dem Cache, bei menschlichen 27 Prozent. Der Bericht rechnet vor, dass ein unveränderter Cache-Anteil die Kunden hunderte Millionen Dollar gekostet hätte.

Bei den Modellen zeigt sich eine zweite Verschiebung. {{Offene Gewichte}} stellten in der Woche des 23. November 78 Prozent der Token, im Dezember 2025 waren es 31 Prozent. Am Geld kommt das nicht an: Geschlossene Modelle holen weiter knapp drei Viertel der Ausgaben, und ihre Ausgaben wuchsen seit Januar um fast das Sechsfache. Offene Gewichte sind billiger und wachsen schneller, aber sie tragen die Rechnung nicht.

Noch deutlicher wird der Abstand zwischen {{Benchmark}} und Alltag an einem Einzelfall. DeepSeek V4.1 Flash 1017 steht im Intelligence Index von Artificial Analysis auf Platz 19, mit etwa der Hälfte der Punkte des Spitzenmodells. Gleichzeitig trug es zusammen mit dem Vorgänger mehr als ein Drittel aller Token auf der Plattform. Der Preisunterschied beträgt etwa das 30-Fache, 0,02 gegen 0,59 Dollar je Million Token.

Modelle werden außerdem schneller ausgetauscht, als die meisten Berichte vermuten lassen. 82 Prozent der Token gingen im Oktober an Modelle, die jünger als drei Monate waren. Vierzehn verschiedene Modelle führten mindestens eine Woche lang bei Programmier-Token. Bei den Ausgaben fürs Programmieren lag Anthropic in 44 von 52 Wochen vorn, aber der Anteil des Spitzenmodells fiel von 74 auf 17 Prozent.

Für Firmen ist der Bericht auch eine Messung der eigenen Disziplin. Von 2.734 Unternehmen, die im Juni mindestens 100 Dollar ausgaben, im November noch dabei waren und deren Tagesvolumen sich um mindestens zehn Prozent verschoben hatte, schickten 57 Prozent mehr Token pro Tag. Bei 31 Prozent dieser wachsenden Konten blieb die Rechnung gleich oder sank. Im Schnitt nutzte ein bezahltes Konto im November 4,6 Modelle statt 3,2 im Januar; die oberen zehn Prozent der Start-ups routeten über 19 Modelle in einem Monat.

## Was heißt das praktisch

Wer aus dem Bericht einen Trend für den ganzen Markt ableitet, geht zu weit. Es sind die Daten eines Vermittlers, und auf Abruf abgerechnete Nutzung ist nur ein Ausschnitt. Ein Claude-Abo für 20 Dollar im Monat trägt ein Vielfaches dessen, was dieselbe Person über die API zahlen würde. Deshalb fehlt der größte Teil privater Nutzung in solchen Zahlen, und in der Hacker-News-Diskussion zum Bericht kam dieser Einwand zuerst.

Ein zweiter Einwand wiegt schwerer, als er klingt: Offene und geschlossene Modelle lassen sich auf dieser Plattform nur bedingt vergleichen. Wer ein geschlossenes Modell nutzt, geht meist direkt zum Anbieter, weil er dort Vertrag, Support und Datenzusagen bekommt. Auf OpenRouter landet vor allem, was ohnehin durch einen Router soll, und das sind überproportional oft offene Gewichte.

Eine unabhängige Gegenprobe gibt es trotzdem. Der Ramp AI Index wertet Firmenkarten und Rechnungen von mehr als 85.000 Unternehmen aus, also eine ganz andere Stichprobe. In der Woche bis zum 4. Dezember stieg dort das Tokenvolumen um 17,2 Prozent gegenüber dem Vormonat, die Ausgaben aber nur um 2,5 Prozent. Dieselbe Schere, andere Datenquelle.

Für Einkäufer folgt daraus eine unbequeme Reihenfolge. Der größte Hebel ist nicht der Rabatt, sondern die Form der Anfrage: Cache-Treffer, Kontextlänge, Modellwahl je Aufgabe. Wer denselben Agenten mit demselben Kontext gegen ein Modell laufen lässt, das ein Drittel kostet, spart mehr als jede Verhandlung. Und wer heute ein Modell für ein Jahr einkauft, kauft etwas, das in drei Monaten nicht mehr das beste Angebot ist.

## Quellen

- OpenRouter, State of AI 2026, 8. Dezember 2026: https://openrouter.ai/state-of-ai/2026 (alle Zahlen dieses Artikels, sofern nicht anders angegeben)
- Ramp AI Index, Daten bis November 2026: https://ramp.com/data/ai-index (Tokenvolumen und Ausgaben in der Woche bis 4. Dezember, Adoption)
- Hacker-News-Diskussion zum Bericht, 8. Dezember 2026: https://news.ycombinator.com/item?id=50810899 (Einwände zu Abos, Stichprobe und Anbieterqualität)
- Artificial Analysis, Intelligence Index: https://artificialanalysis.ai/ (Rang und Punktzahl von DeepSeek V4.1 Flash 1017, zitiert nach OpenRouter)
