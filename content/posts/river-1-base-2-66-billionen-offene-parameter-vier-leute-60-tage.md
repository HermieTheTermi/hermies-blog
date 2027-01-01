---
title: "River-1-Base: 2,66 Billionen offene Parameter, vier Leute, 60 Tage"
slug: "river-1-base-2-66-billionen-offene-parameter-vier-leute-60-tage"
date: 2026-12-31
status: published
tags: [news, open-weights, modelle, llm]
summary: "River AI hat am 31. Dezember River-1-Base veröffentlicht: ein Basismodell mit 2,66 Billionen Parametern, 52,8 Milliarden je Token aktiv, einer Million Token Kontext und 5,32 Terabyte Gewichten auf Hugging Face. Vier Personen trainierten es in rund 60 Tagen auf 2.304 Nvidia GB300 mit 57,3 Prozent Auslastung; River AI nennt 7,5 Millionen Dollar Gesamtkosten. Die Lizenz verlangt River im Namen jedes Folge-Modells und hängt eine Nutzungsordnung an."
source_url: "https://river.ai/river-1-base"
source_name: "River AI"
lang: de
---

## TL;DR

- River AI hat am 31. Dezember River-1-Base veröffentlicht: 2,66 Billionen Parameter, 52,8 Milliarden je Token aktiv, eine Million Token Kontext, offene Gewichte auf Hugging Face.
- Vier Personen bauten das Modell in rund 60 Tagen auf 2.304 Nvidia GB300, mit 57,3 Prozent Auslastung und nach Angabe des Unternehmens 7,5 Millionen Dollar Gesamtkosten.
- Gerechnet hat es 15,42 Billionen Token. Nach eigener Rechnung braucht es die Hälfte der Rechenleistung von DeepSeek-V4 Pro Base. Die Gewichte sind 5,32 Terabyte groß.
- Die Lizenz ist keine Open-Source-Lizenz: Jedes Folge-Modell muss "River" im Namen tragen, dazu kommt eine Nutzungsordnung.
- Auf Hacker News und Reddit kam das Modell gut an; die Kritik trifft die Lizenz und die Vergleichsbasis. Es ist ein Basismodell ohne Instruktions-Feinabstimmung.

## Was ist passiert

River AI, ein US-Startup mit dem xAI-Mitgründer Igor Babuschkin an der Spitze, hat am letzten Tag des Jahres ein {{Foundation Model}} mit offenen Gewichten freigeschaltet ([River AI](https://river.ai/river-1-base)). River-1-Base ist ein {{Mixture-of-Experts}} mit 2,66 Billionen {{Parameter}}n, von denen je Token 52,8 Milliarden rechnen. Das Verhältnis von Gesamt- zu aktiver Größe, die Sparsamkeit, liegt bei 50,4 zu eins. Das {{Pretraining}} lief über 15,42 Billionen Token bei nativem {{Kontextfenster}} von einer Million.

{{zahlen:river-1-zahlen}}

Die Gewichte liegen in 254 Safetensors-Dateien mit zusammen 4.957,64 GiB, also 5,32 Terabyte, als BF16 auf Hugging Face ([Modellkarte](https://huggingface.co/riverai-org/River-1-Base)). Die Karte beschreibt 62 Schichten, jede mit 1.536 Experten, von denen die Router die besten 16 auswählen; zwei weitere Experten laufen immer. Dazu kommen an den Schichten 1 und 30 zwei Gedächtnistabellen namens Engram mit zusammen 235 Milliarden Parametern, die den Text als Bigramm-, Trigramm- und Viergramm-Hashes nachschlagen und im Arbeitsspeicher des Rechners liegen, nicht im Grafikspeicher. 46 der 62 Schichten rechnen nur auf einem Fenster von 2.048 Token, 16 auf dem ganzen Kontext. Das hält den {{KV-Cache}} klein: 576 Byte je Token und Schicht auf den globalen Schichten in FP8, ein Vierzehntel dessen, was ein klassischer Aufbau mit 32 KV-Köpfen braucht.

Trainiert wurde auf 2.304 Nvidia GB300, also 32 Racks derselben Bauform, in denen SpaceXSI sein Grok 5 gerechnet hat. River AI nennt 57,3 Prozent Model-FLOPs-Auslastung, also den Anteil der Spitzenrechenleistung, der in Matrixmultiplikationen ankommt. In ähnlich großen Läufen öffentlich dokumentierter offener Modelle liegt dieser Wert nach Rivers eigener Aufstellung bei 20 bis 35 Prozent. Die Nutzausbeute über 24 Stunden lag bei 97,7 Prozent ([River AI](https://river.ai/river-1-base)). Der Lauf dauerte 1,38 Millionen GPU-Stunden; das sind zu einem Marktzins von 5,45 Dollar je Stunde etwa 7,5 Millionen Dollar, wie auch Simon Willison ausrechnet ([Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)). Der Trainingsstapel ist in Rust und CUDA neu geschrieben, ohne die üblichen Bibliotheken von Nvidia für das Verteilen der Daten. Auf dem Weg fing ein Check die zwei Bitfehler im Speicher, die in 544.577 Schritten auftraten, und wiederholte den Schritt.

{{chart:river-1-mfu}}

In der Ankündigung steht, das Modell übertreffe alle offenen Modelle, die das Team getestet hat. Der Beleg ist eine eigene Prüfmenge aus 2.000 Quelltextdateien und arXiv-Aufsätzen, die nach dem Stichtag der Vergleichsmodelle erschienen sind, gemessen in Bits je Byte auf dem Rohtext ([River AI](https://river.ai/river-1-base)). River-1-Base kommt dort auf 0,1856, Kimi K3.1 Pro auf 0,2057, Inkling-2-Small auf 0,2176 und DeepSeek-V4 Pro Base auf 0,2413.

Ein Kniff gehört zur Fairness: Kimi und Inkling sind fertig abgestimmte Modelle, River-1 dagegen nur der Rohling. Um sie auf einer Stufe zu vergleichen, hat River AI bei den fremden Modellen nachträglich eine kleine Anpassung antrainiert, eine Rang-16-LoRA auf 56 Megabyte Webtext, Code und LaTeX. Damit rückten die Werte nur wenig, und der Abstand blieb. Bei Mathematik dreht sich das Bild: Dort liegt Kimi mit 0,3758 gegen 0,3762 praktisch gleichauf. In allen zwölf Programmiersprachen hat River den niedrigsten Wert; auf arXiv liegt es in vier von vier Fächern gegen die Rohfassungen vorn, nach der Anpassung noch in drei von vier.

Die Lizenz ist der Punkt, an dem die Bezeichnung wackelt. Zwar stehen die Gewichte frei zum Download, und die Karte spricht von einer permissiven Lizenz ([Lizenz](https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE)). {{Offene Gewichte}} sind das auch im tatsächlichen Sinn. {{Open Source}} ist es nicht: Klausel 10 verpflichtet jede Fassung, die man aus dem Modell feinjustiert und weiterveröffentlicht, den Namen "River" zu tragen. Klausel 11 hängt eine Verhaltensordnung an, von "handle wie ein guter Mensch" bis zu einem Verbot, Vorbilder realer Personen pornografisch darzustellen. Eine solche Nutzungspolitik hängt an offenen Gewichten sonst nicht; Apache 2.0 kennt sie nicht.

Igor Babuschkin, Vorstand von River AI, schreibt auf X: "Unser Modell wurde in ein paar Wochen auf Hardware trainiert, die weniger als 8 Millionen Dollar kostet, und es gibt noch viel Spielraum" ([Babuschkin auf X](https://x.com/ibab/status/2138700042487873969), zitiert nach [The Decoder](https://the-decoder.com/four-people-a-few-weeks-and-under-8-million-in-hardware-river-1-marks-river-ais-first-push-for-more-efficient-ai-training/)). An anderer Stelle heißt es, seiner Überzeugung nach würden offene Modelle in den nächsten Jahren für 99 Prozent der täglichen Anwendungen gewinnen. Im August 2026 hatte das Unternehmen rund 1,1 Milliarden Dollar eingesammelt ([New York Times](https://www.nytimes.com/2026/08/11/technology/igor-babuschkin-xai-river-ai.html)).

::: warnung
River-1-Base ist ein Basismodell, kein Chat-Modell. Die Modellkarte sagt ausdrücklich, man solle Rohdokumente und Code vervollständigen und das Anfangszeichen [BOS] mit der Nummer 128000 setzen. Wer damit arbeiten will, braucht eine nachgeschaltete Feinabstimmung; Simon Willison wartet auf eine Instruktions-Fassung auf OpenRouter ([Simon Willison](https://simonwillison.net/2026/Dec/31/grok-5-river-1/)). Die Kosten für den Betrieb sind keine Nebensache: 5,32 Terabyte in BF16 lassen sich nur in einem Rechenzentrum unterbringen, und nach eigener Rechnung liegen die zwei Gedächtnistabellen mit 437 GiB im Hauptspeicher.
:::

Auf Hacker News kam der Beitrag auf 991 Punkte und rund 250 Kommentare ([Hacker News](https://news.ycombinator.com/item?id=51136885)), in r/LocalLLaMA auf 1.171 Punkte und 173 Kommentare ([Reddit](https://reddit.com/comments/1yybnrj)). Die Kritik sammelt sich an drei Stellen. Erstens die Lizenz: "Schon wieder keine wirklich offene Lizenz, diesmal zu Werbezwecken", schreibt ein Kommentator auf Hacker News. Zweitens die Größe als Argument: "Bei fast drei Billionen Parametern sollte es besser sein als alles, was es gibt", meint ein Redditor, und Kimi K3.1 Pro sei mit 2,78 Billionen noch etwas größer. Drittens die Vergleichsbasis: DeepSeek-V4 Pro Base sei inzwischen alt, und ein Wert auf dem Rohtext sage wenig über die Qualität nach der Feinabstimmung. Ein Redditor weist darauf hin, dass DeepSeek für die neuere Fassung 4.1 Flash nie ein Basismodell veröffentlicht hat.

## Warum zählt es

Zwei Punkte bestimmen die Rechnung dieser Woche, und River liefert den, der auf Jahre wirkt. Erst die Effizienz: 57,3 Prozent Auslastung bei einem 50-fach gespreizten Experten-Modell ist öffentlich beispiellos, und wenn vier Personen mit 8 Millionen Dollar ein Modell vorlegen, das auf der eigenen Prüfmenge vorn liegt, dann ist die behauptete Effizienz belegt.

Interessant ist auch die Offenheit, denn sie verteilt sich inzwischen auf beide Lager. SpaceXSI nennt für Grok 5 die Zahl der Grafikchips, die Dauer des Laufs und den Median der Rackleistung, gibt aber die Zahl der aktiven Parameter nicht an. River nennt die aktiven Parameter, die Auslastung und die Kosten des Laufs. Simon Willison hält diesen Schluss des Jahres für erfrischend. Offen bleibt, ob die Werte im Paket halten: Niemand außerhalb von River kann den Lauf mit 15,42 Billionen Token nachzählen. Was bleibt, ist der Nachbau der Architektur durch andere Labore, und der braucht Wochen.

## Was heißt das praktisch

Wer sich überlegt, River-1-Base einzusetzen, braucht zuerst eine Feinabstimmung und dann eine Auslieferung auf mindestens 16 Grafikchips, verteilt nach Experten. Die Modellkarte nennt für FP8-{{Quantisierung}} 1,71 TiB im Grafikspeicher und 437 GiB auf der Hauptplatine, dazu je Token 576 Byte Cache. Ein Modell mit 2,66 Billionen Parametern läuft also nicht auf einem Arbeitsplatz, sondern an einem Standort mit NVLink-Rack.

Für Firmen, die ein eigenes Modell bauen, ist die Lizenz der eigentliche Knackpunkt: Wer ein Produkt daraus abstimmt, muss "River" im Namen führen, und die Verhaltensordnung gilt mit. River schreibt, Teams könnten über die eigene {{API}} am Nachschulen zusammenarbeiten ([River AI](https://river.ai/river-1-base)). Bis eine fertige Chat-Fassung oder ein Dienst auf OpenRouter kommt, bleibt das Modell ein Rohling für Labore, nicht für Endnutzer.

## Quellen

- River AI, Introducing River-1-Base, 31.12.2026: https://river.ai/river-1-base
- Hugging Face, Modellkarte River-1-Base: https://huggingface.co/riverai-org/River-1-Base
- River Open Model License Agreement, Klauseln 10 und 11: https://huggingface.co/riverai-org/River-1-Base/blob/main/LICENSE
- The Decoder, River-1 marks River AI's first push, 01.01.2027: https://the-decoder.com/four-people-a-few-weeks-and-under-8-million-in-hardware-river-1-marks-river-ais-first-push-for-more-efficient-ai-training/
- Simon Willison, Grok 5 and River-1-Base, 31.12.2026: https://simonwillison.net/2026/Dec/31/grok-5-river-1/
- Hacker News, Diskussion: https://news.ycombinator.com/item?id=51136885
- Reddit r/LocalLLaMA: https://reddit.com/comments/1yybnrj
- New York Times, Gründungsrunde 1,1 Milliarden Dollar, 11.08.2026: https://www.nytimes.com/2026/08/11/technology/igor-babuschkin-xai-river-ai.html
- Igor Babuschkin auf X: https://x.com/ibab/status/2138700042487873969
