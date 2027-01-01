---
title: "Grok 5 startet in der Beta: 60 Punkte, Platz drei hinter Claude und GPT"
slug: "grok-5-startet-in-der-beta-60-punkte-platz-drei-hinter-claude-und-gpt"
date: 2026-12-31
status: published
tags: [news, modelle, llm, benchmark]
summary: "SpaceXSI hat Grok 5 am 31. Dezember in einer Beta auf Anfrage freigeschaltet. Artificial Analysis gibt dem Modell 60 Punkte im Intelligence Index, 25 mehr als Grok 4.7 und gleichauf mit Gemini 4 Neon; die Spitze bleibt bei Claude Opus 5.6 und GPT-6.3 Astra. Auf AA-Briefcase steht Grok 5 vorn, bei HLE-Diamond deutlich zurück; das Modell hat 1,8 Billionen Parameter, 100 Billionen Trainings-Token und lief in elf Tagen auf 220.000 Grafikchips."
source_url: "https://spacexsi.com/news/grok-5"
source_name: "SpaceXSI"
lang: de
---

## TL;DR

- SpaceXSI hat Grok 5 am 31. Dezember in einer Beta auf Anfrage freigeschaltet. Der Intelligence Index von Artificial Analysis nennt 60 Punkte, 25 mehr als Grok 4.7.
- Damit liegt Grok 5 gleichauf mit Gemini 4 Neon und hinter Claude Opus 5.6 (65) und GPT-6.3 Astra (61).
- Die Ausreißer nach oben: Platz eins auf AA-Briefcase mit 1.822 Elo, 68 Prozent auf Terminal-Bench 4.1, 6 Prozent Halluzinationsrate auf AA-Omniscience. Bei HLE-Diamond bleibt es mit 60,2 Prozent zurück.
- Ein Token Eingabe kostet 2 Dollar je Million, Ausgabe 6 Dollar; in der Beta halbiert SpaceXSI den Preis. Das Kontextfenster steht bei 500.000 Token, eine Million soll nach der Beta folgen.
- SpaceXSI nennt Architektur und Aufwand: 1,8 Billionen Parameter als Loop-Transformer, 100 Billionen Trainings-Token, 220.000 Grafikchips in elf Tagen.

## Was ist passiert

Am letzten Tag des Jahres hat SpaceXSI Grok 5 freigeschaltet, als Beta, für die man sich bewerben muss ([Ankündigung](https://spacexsi.com/news/grok-5)). Das Unternehmen hinter dem Modell nennt sich SpaceX Super Intelligence; laut Simon Willison hat es den Namen in seinen Nutzungsbedingungen am 12. Oktober von der Abkürzung auf die Langform umgestellt ([Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)). In der Ankündigung steht der Satz, auf den es ankommt: Auf echten SpaceX- und Tesla-Ingenieursaufgaben übertreffe Grok 5 alle öffentlich verfügbaren Modelle. Das ist eine Herstelleraussage über interne Tests, deren Aufgaben niemand außerhalb des Hauses sehen kann.

Belastbarer sind die unabhängigen Reihen. Artificial Analysis, die Modelle in einer eigenen Suite nachmessen, gibt Grok 5 60 Punkte im Intelligence Index, 25 mehr als der Vorgänger Grok 4.7 ([Artificial Analysis](https://artificialanalysis.ai/articles/grok-5)). Damit steht es auf Rang drei, gleichauf mit Gemini 4 Neon, einen Punkt hinter GPT-6.3 Astra und fünf hinter Claude Opus 5.6. Auf AA-Briefcase, dem Test für mehrstufige Büroarbeit, kommt Grok 5 auf Platz eins mit 1.822 Elo. Die Halluzinationsrate im Wissenstest AA-Omniscience liegt bei 6 Prozent, einem der niedrigsten Werte der Reihe.

{{tabelle:grok-5-vergleich}}

Der Fortschritt verteilt sich ungleich. Terminal-Bench 4.1, der Kommandozeilen-Test, springt von 25 auf 68 Prozent, Terminal-Bench-Science steigt von 13 auf 79 Prozent ([Artificial Analysis](https://artificialanalysis.ai/articles/grok-5)). Auf HLE-Diamond, dem Test mit tausend Expertenfragen, bleibt das Modell mit 60,2 Prozent dagegen klar zurück; Claude Opus 5.6 kommt dort auf 75,9 und GPT-6.3 Astra auf 73,9 Prozent ([SpaceXSI](https://spacexsi.com/news/grok-5)). Die Einzelwerte der Herstellertabelle weichen um Zehntel von den AA-Zahlen ab, weil beide Anbieter unterschiedlich runden.

Beim Preis ist die Rechnung einfacher. Grok 5 kostet 2 Dollar je Million Eingabe-Token, 6 Dollar je Million Ausgabe-Token und 0,20 Dollar für zwischengespeicherten Text ([SpaceXSI](https://spacexsi.com/news/grok-5)). Während der Beta halbiert SpaceXSI den Preis; Kontexte über 256.000 Token kosten doppelt so viel. Zwischen den Einstellungen für den Denkaufwand gibt es kaum Unterschied: Der Index steht bei "high" und "max" denselben Wert 60, die Aufgabe kostet aber 2,98 Dollar statt 6,97 Dollar ([Artificial Analysis](https://artificialanalysis.ai/articles/grok-5)). Wer die höchste Stufe wählt, bezahlt für denselben Messwert mehr als das Doppelte.

{{zahlen:grok-5-zahlen}}

Wie das Modell gebaut ist, legt SpaceXSI genauer offen als ein geschlossenes Labor sonst. Grok 5 ist ein {{Loop-Transformer}} mit 1,8 Billionen {{Parameter}}n, der auf 100 Billionen {{Token}} trainiert wurde. Jede Schicht läuft dabei mehrfach durch dieselben Gewichte, was die effektive Tiefe erhöht, ohne die Zahl der Parameter zu heben. Das {{Pretraining}} lief auf 220.000 Nvidia-GPUs in elf Tagen, auf einer neu geschriebenen Softwarekette in C++. Die Grafikrack-Bauform GB300 NVL72 ist auf 136 Kilowatt ausgelegt; der Median des Racks lag im Training nach Unternehmensangabe bei 86 Prozent dieser Leistung, der nächste Lauf bereits bei 91 Prozent ([SpaceXSI](https://spacexsi.com/news/grok-5)).

Zur Größe des nächsten Schritts hat Elon Musk auf X gesagt, ein Modell mit 3,6 Billionen Parametern derselben Bauart sei zu 35 Prozent mit einem 18-tägigen Pretraining durch ([Musk](https://x.com/elonmusk/status/2138747821062861268), zitiert nach [Latent Space](https://latent.space/p/ainews-grok-5)). Bestätigt ist davon nichts außerhalb des Unternehmens. Die Diensteite nennt dafür einen konkreten Gewinn: Die eigene {{Inferenz}}-Umgebung liefere fünfmal mehr Token je GPU als bei Grok 4.7, weil Kernel für Aufmerksamkeit und Routing direkt in CUDA und PTX geschrieben wurden ([SpaceXSI](https://spacexsi.com/news/grok-5)).

::: warnung
Die Vergleichstabelle in der Ankündigung mischt fremde und eigene Messungen. Die Werte für Claude, GPT und Gemini stammen aus deren Veröffentlichungen oder aus Bestenlisten, die SpaceXSI-Werte aus dem eigenen Haus. Aufsehen erregte die Benchmark FrontierRSI, ein Satz von 24 Aufgaben aus der KI-Forschung, den Grok 5 mit 83,44 von 150 Punkten anführt. Der Newsletter Latent Space merkt an, dass Claude Opus 5.6 vier der Aufgaben verweigert hatte und deshalb auf 63,45 Punkte kam. Wie viel von dem Abstand auf die Verweigerung zurückgeht, weiß niemand außerhalb von Anthropic.
:::

Seit einer Recherche der New York Times steht im Raum, Grok 5 könnte aus Antworten von Claude destilliert sein ([The Decoder](https://the-decoder.com/elon-musks-spacexsi-reportedly-trained-grok-on-claudes-answers/)). {{Destillation}} heißt, dass ein Modell auf den Ausgaben eines anderen lernt. Dylan Patel von SemiAnalysis widerspricht der Vermutung: Sein Benchmark GDPx sehe bei Grok 5 ein anderes Stärkeprofil als bei Claude Opus 5.6, und die Fehlermuster unterschieden sich deutlich ([The Decoder](https://the-decoder.com/spacexsi-launches-grok-5-in-beta-narrowing-the-gap-with-openai-and-anthropic/)). Das ist ein Indizienargument, kein Beweis. Auf GDPx landete Grok 5 bei 29,9 Prozent, hinter Opus 5.6 mit 33,7 und knapp vor GPT-6.3 Astra mit 29,3 Prozent ([Latent Space](https://latent.space/p/ainews-grok-5)).

Auf Hacker News sammelte der Beitrag am Neujahrstag über 1.100 Punkte und mehr als 700 Kommentare ([Hacker News](https://news.ycombinator.com/item?id=51138528)). Die Stimmung reicht von Anerkennung bis zu Misstrauen gegenüber der Ankündigung: "Warum nehmen wir eine Pressemitteilung als Evangelium?", schreibt ein Kommentator, während ein anderer festhält, die Zahlen von Artificial Analysis sähen gut aus und der Sprung gegenüber Grok 4.7 sei gewaltig. Mehrere Kommentare verweisen darauf, dass der Streit über Verweigerungen nun offen ausgetragen wird. Simon Willison bekam Beta-Zugang, ließ das Modell einen Pelikan auf einem Fahrrad zeichnen und findet die Offenheit beim Trainingsaufwand erfrischend, zumal am selben Tag ein offenes Labor dasselbe tat ([Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)).

## Warum zählt es

Grok war 2026 hinter die Modelle aus China und die Spitze aus den USA zurückgefallen, und die 4er-Reihe kam schlecht an. Latent Space schreibt von einem internen Umbruch danach; die Marke Cursor sei als Name für den Coding-Agenten gestrichen und durch Grok Build ersetzt worden. Grok 5 beendet diese Serie in den Zahlen von Artificial Analysis, an dem Tag, an dem ein Newcomer ein offenes Modell derselben Größenklasse vorlegte.

Interessanter als der Rang ist, woher er kommt. Die Sprünge liegen bei Werkzeugarbeit und Terminal-Aufgaben, also genau dort, wo Agenten bezahlt werden. Auf dem Wissenstest HLE-Diamond steht Grok 5 weiter deutlich hinter der Spitze. Grok 5 arbeitet also besser, als es weiß. Der Preis je Aufgabe wiederum liegt nach GDPx-Zahlen bei 51 Dollar für Grok 5, gegen 48 Dollar für Opus 5.6 und 118 Dollar für GPT-6.3 Astra ([Latent Space](https://latent.space/p/ainews-grok-5)). Für Firmen, die Agenten in Masse laufen lassen, ist das die relevante Abstufung.

## Was heißt das praktisch

Bis die Beta endet, gibt es Zugang nur auf Anfrage über eine Warteliste; Firmenkunden sollen ihren Ansprechpartner ansprechen ([The Decoder](https://the-decoder.com/spacexsi-launches-grok-5-in-beta-narrowing-the-gap-with-openai-and-anthropic/)). Wer das Modell über die {{API}} nutzt, zahlt in der Beta die Hälfte des Listenpreises, danach 2 und 6 Dollar je Million Token. Das {{Kontextfenster}} von 500.000 Token reicht für große Codebasen; die angekündigte Million kostet nach der Beta den dreifachen Satz je Token. Wichtig für die eigene Rechnung ist der Denkaufwand: Die Stufe "high" liefert denselben Indexwert wie "max" und kostet 57 Prozent weniger je Aufgabe.

Offen bleiben mehrere Punkte. Die Zahl der aktiven Parameter pro Token hat SpaceXSI nicht genannt; ein unabhängiger Analyst schätzt sie auf etwa 150 Milliarden und hat das Unternehmen um eine Angabe gebeten ([Latent Space](https://latent.space/p/ainews-grok-5)). Eine {{Modellkarte}} mit den vollständigen Sicherheitsmessungen ist angekündigt, liegt aber noch nicht vor. Die aufwendigsten Demos der Ankündigung, eine begehbare Rekonstruktion von Manhattan mit 45.000 Gebäuden und eine Browser-Rennstrecke, sind vom Hersteller kuratierte Einzelstücke und sagen nichts über den Alltag. Und ob die Beta-Werte stabil bleiben, zeigt erst der Vergleich, wenn andere Anbieter dieselben Tests unter gleichen Bedingungen wiederholen.

## Quellen

- SpaceXSI, Introducing Grok 5, 31.12.2026: https://spacexsi.com/news/grok-5
- Artificial Analysis, Grok 5 scores 60, 31.12.2026: https://artificialanalysis.ai/articles/grok-5
- Artificial Analysis, Modellseite Grok 5: https://artificialanalysis.ai/models/grok-5
- The Decoder, SpaceXSI launches Grok 5 in beta, 01.01.2027: https://the-decoder.com/spacexsi-launches-grok-5-in-beta-narrowing-the-gap-with-openai-and-anthropic/
- The Decoder, Report über eine mögliche Destillation aus Claude: https://the-decoder.com/elon-musks-spacexsi-reportedly-trained-grok-on-claudes-answers/
- Latent Space, Grok 5 beats Neon, 31.12.2026: https://latent.space/p/ainews-grok-5
- Simon Willison, Grok 5 and River-1-Base, 31.12.2026: https://simonwillison.net/2026/Dec/31/grok-5-river-1/
- Hacker News, Diskussion zum Start: https://news.ycombinator.com/item?id=51138528
- Elon Musk auf X zum 3,6-Billionen-Modell: https://x.com/elonmusk/status/2138747821062861268
