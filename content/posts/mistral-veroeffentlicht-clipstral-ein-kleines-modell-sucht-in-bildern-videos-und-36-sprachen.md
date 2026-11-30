---
title: "Mistral veröffentlicht Clipstral: ein kleines Modell sucht in Bildern, Videos und 36 Sprachen"
slug: "mistral-veroeffentlicht-clipstral-ein-kleines-modell-sucht-in-bildern-videos-und-36-sprachen"
date: 2026-11-30
status: published
tags: [news, modelle, open-weights, benchmark]
summary: "Mistral hat Clipstral vorgestellt, ein offenes Modell mit 1,24 Milliarden Parametern, das Bilder, Videos und Text in einen gemeinsamen Vektorraum einbettet, unter Apache 2.0. Nach eigenen Messungen führt es bei der Bild- und Videosuche unter den offenen Modellen bis 4 Milliarden Parameter; auffällig ist vor allem der Vorsprung außerhalb des Englischen, wo englisch trainierte Vergleichsmodelle auf Zufallsniveau fallen. Im neuen Detailtest V*-classification bleibt das Modell dagegen bei 40,3 Prozent, Menschen erreichen 98,6."
source_url: "https://mistral.ai/news/mistral-multimodal-embed/"
source_name: "Mistral News"
lang: de
---

## TL;DR

- Mistral hat Clipstral veröffentlicht, ein offenes Modell mit 1,24 Milliarden Parametern, das Bilder, Videos und Text in einen gemeinsamen Vektorraum einbettet. Lizenz: Apache 2.0, Gewichte und Inferenzcode liegen auf Hugging Face.
- Auf 37 Bild- und Video-Benchmarks führt es das Feld der offenen Modelle bis 4 Milliarden Parameter beim Wiederfinden an: 80,2 mittlere R@1 beim Bild-Retrieval, vor Qwen3-VL-Embedding-2B mit 77,5.
- Der eigentliche Vorsprung liegt bei den Sprachen. Auf XM3600, einem Test mit Bildunterschriften in 36 Sprachen, erreicht Clipstral 59,7 R@1. Zwei rein englisch trainierte Modelle im selben Vergleich kommen auf 14,8 und 5,2.
- Die Schwäche ist das Detail. Im neuen Test `V*-classification` erkennt es kleine Unterschiede in hochauflösenden Bildern mit 40,3 Prozent, der Zufall liegt bei 36,0, Menschen erreichen 98,6 Prozent.
- Das Modell läuft auf einer einzelnen H100 oder H200 und ist damit für den Betrieb im eigenen Rechenzentrum gedacht, nicht als Cloud-Dienst.

## Was Mistral veröffentlicht hat

Mistral hat am Montag Mistral Multimodal Embed vorgestellt, intern Clipstral genannt. Das Modell bettet Bilder, Videos und Text in einen gemeinsamen Raum mit 1.024 Dimensionen ein. Wer ein Bild sucht, kann es mit einem Satz beschreiben, mit einem anderen Bild oder mit einem Videoausschnitt als Anfrage. Klassifikation ohne Trainingsdaten und das Aufräumen großer Sammlungen laufen über dieselbe Funktion: Ähnlichkeit im Vektorraum.

Die Gewichte stehen unter Apache 2.0 auf Hugging Face, zusammen mit Tokenizer, Bildprozessor und Inferenzcode. Dazu gibt es einen technischen Bericht und eine Demonstration auf GitHub. Für Mistral ist das der zweite offene Beitrag in diesem Monat nach dem Zeitreihenmodell Timestral, und beide Male geht es um Zuarbeit für andere Anwendungen statt um einen Chat-Assistenten.

Die Aufteilung der 1,24 Milliarden {{Parameter}} ist ungewöhnlich schief: 409 Millionen stecken im Bildmodell, 50 Millionen im Videoteil, 783 Millionen im Textteil. Der Textencoder ist damit fast doppelt so groß wie der visuelle Teil. Mistral begründet das mit den langen, mehrsprachigen Beschreibungen, die das Modell verarbeiten soll.

## Ein Bildpfad, zwei Betriebsarten

Der Bildteil ist ein Vision Transformer, der Bilder in ihrer natürlichen Auflösung und im natürlichen Seitenverhältnis liest, ohne sie auf ein festes Quadrat zu stauchen. Die Patches werden am Ende zu einem einzigen Vektor zusammengefasst. Für Video laufen die 16 Einzelbilder eines Ausschnitts getrennt durch dasselbe Netz, danach setzt ein vierlagiger Transformer die Patches aller Bilder zueinander in Beziehung. Jede Stelle in einem Bild kann also mit jeder Stelle in einem anderen Bild interagieren, ohne dass die volle Aufmerksamkeit über alle Bilder laufen muss. Meta geht bei seinem Perception Encoder den einfacheren Weg und mittelt acht gleichmäßig gezogene Einzelbilder.

Der Textteil hat einen mehrsprachigen Tokenizer mit 131.000 Einträgen und keine feste Obergrenze für die Länge. Viele offene Bildmodelle schneiden Beschreibungen nach 32 bis 77 {{Token}} ab, was bei Produktdatenblättern oder Absatzbeschreibungen sofort reißt.

## Wo es vorn liegt

Mistral vergleicht Clipstral mit 13 offenen Modellen bis 4 Milliarden Parameter, dazu Qwen3-VL-Embedding-8B als größere Referenz. Alle laufen durch dasselbe Protokoll: 37 Benchmarks aus sechs Aufgaben zum Bild-Wiederfinden, 18 zur Bildklassifikation, fünf zum Video-Wiederfinden und acht zur Videoklassifikation, jeweils bei vier Auflösungen und drei Vorverarbeitungen. Gewertet wird der beste Wert je Datensatz.

Beim Bild-Retrieval liegt Clipstral mit 80,2 mittlerer R@1 vorn, vor Qwen3-VL-Embedding-2B (77,5), EmbeddingGemma 2 (75,8), C-RADIOv4-H (75,6) und MetaCLIP 2-bigG (75,5). Beim Video-Retrieval sind es 64,0 gegen 61,9 für Qwen und 58,5 für VideoPrism. Bei den Klassifikationsaufgaben wird es jeweils Zweiter, hinter Modellen, die 1,7- bis zweimal so groß sind.

{{chart:clipstral-sprachen}}

Die Zahlen zur Länge sind ähnlich deutlich. Über die vier Tests für lange Beschreibungen (DOCCI, ActivityNet, PVD, DiDeMo) kommt Clipstral auf 71,2 mittlere R@1, der nächste Vergleichswert liegt bei 69,8. Und die Genauigkeit bleibt zwischen 224 und 1036 Pixeln Kantenlänge stabil, während mehrere Vergleichsmodelle an einem der beiden Enden verlieren.

## Die Sprachlücke ist der eigentliche Punkt

Der auffälligste Wert steht im Mehrsprachigkeitstest XM3600, und er ist kein Detail. Clipstral erreicht dort 59,7 R@1 über alle 36 Sprachen und 59,7 in den 35 nicht-englischen Sprachen bei 57,8 im Englischen. Das Modell ist also außerhalb des Englischen nicht schlechter als darin. Im Englischen allein liegt es sogar nur auf Platz vier des Vergleichs.

Die Konkurrenz fällt auseinander. MetaCLIP 2-bigG kommt auf 56,6 über alle Sprachen, Qwen3-VL-Embedding-2B auf 55,0 und EmbeddingGemma 2 auf 53,7. Zwei Modelle, die auf englische Bild-Text-Paare optimiert wurden, brechen ein: PE-Core-G erreicht 14,8, TIPSv2-L nur 5,2. Wer eine Sammlung mit deutschen, französischen oder japanischen Beschreibungen durchsucht, bekommt mit diesen Modellen praktisch Zufallsergebnisse.

Für Suche in Unternehmen ist das der Punkt, an dem sich die Auswahl entscheidet. Eine Bilddatenbank mit deutschen Produkttexten war mit den bisherigen offenen Modellen nur über Umwege zu erschließen, etwa durch Übersetzung aller Beschreibungen vor dem Indexieren. Ein Modell, das die Sprachen selbst abdeckt, spart diesen Schritt und die Fehler, die dabei entstehen.

## Wo es scheitert

Mistral legt im selben Bericht einen neuen Test vor, der die Grenze zeigt. `V*-classification` nimmt 191 hochauflösende Bilder mit durchschnittlich 2246 mal 1583 Pixeln. Zu jedem Bild gibt es eine richtige Beschreibung und mehrere falsche, die die Szene gleich lassen und nur das entscheidende Detail ändern. Das Modell muss per Ähnlichkeit die richtige wählen.

Clipstral kommt auf 40,3 Prozent. Der Zufallswert liegt bei 36,0 Prozent, weil es mehrere Antwortmöglichkeiten gibt. Menschen erreichen 98,6 Prozent. Schneidet man den Bildausschnitt mit dem gesuchten Detail vorher zu, steigt der Wert auf 67,5 Prozent, aber dann muss das Modell die Stelle nicht mehr finden. Mistral schreibt selbst, native Auflösung allein löse das Problem kleiner Details nicht. Für die Suche nach einem bestimmten Bauteil auf einem Foto vom Fließband ist das eine relevante Einschränkung.

## Was heißt das praktisch

Das Modell passt auf eine einzelne H100 oder H200 und lässt sich damit im eigenen Rechenzentrum betreiben. Für Firmen, deren Bild- und Videoarchive das Haus nicht verlassen dürfen, ist das der eigentliche Verkaufsargument: Indexierung und Suche laufen neben den Daten, nicht bei einem Anbieter.

Mistral bietet daneben Fine-Tuning über den Dienst Forge an, mit dem sich das Modell auf eigene Produkte, Defekte oder Fachbegriffe ziehen lässt. Wer nur die Gewichte will, nimmt sie unter Apache 2.0 und trainiert selbst weiter. Typische Aufgaben sind die Suche in Videos nach einer beschriebenen Szene, das Vorsortieren eingehender Bilder nach Kategorien, die als Text definiert werden, und das Aussortieren von Bild-Text-Paaren, deren Beschreibung nicht zum Bild passt.

Für {{RAG}}-Aufbauten mit Bildern ist Clipstral damit eine Alternative zu reinen Textmodellen, die Bilder nur über vorgeschaltete Bildbeschreibungen erreichen. Ein multimodales {{Embedding}} aus einem Modell vermeidet die Kette aus Beschreiben und erneut Einbetten. Ob das in der Praxis besser ist, hängt am Einzelfall und lässt sich nur mit den eigenen Daten prüfen.

## Grenzen der Messung

Alle Zahlen stammen von Mistral, erhoben nach einem Protokoll, das Mistral selbst festgelegt hat. Eine unabhängige Nachmessung gibt es noch nicht. Das Protokoll ist fair angelegt, weil jedes Modell bei jeder Auflösung und Vorverarbeitung antreten darf und der beste Wert zählt. Es bleibt aber ein Vergleich unter Bedingungen, die der Hersteller des Testsiegers gewählt hat.

Zwei Einschränkungen stehen im Bericht selbst. Die Klassifikationsaufgaben gewinnt Clipstral nicht, dort liegen größere Modelle vorn. Und der Vergleich ist bei 4 Milliarden Parametern gedeckelt, Qwen3-VL-Embedding-8B erreicht beim Bild-Retrieval mehr. Der Satz, den Mistral als Ergebnis formuliert, ist deshalb präzise: das stärkste offene Modell bis 4 Milliarden Parameter, nicht das stärkste offene Modell.

## Quellen

- Mistral, „Introducing Mistral Multimodal Embed“, 30.11.2026: https://mistral.ai/news/mistral-multimodal-embed/
- Modellkarte und Ergebnistabelle auf Hugging Face: https://huggingface.co/mistralai/Mistral-Multimodal-Embed
- Technischer Bericht, „Clipstral: Image, Video, and Multilingual Text Embedder“, eingereicht am 30.11.2026: https://www.alphaxiv.org/abs/2611.clipstral-mistral-multimodal-embed-1b
- XM3600-Benchmark (Thapliyal et al., 2022): https://arxiv.org/abs/2209.06611
- V-Bench (dort V*), Grundlage des neuen Detailtests: https://arxiv.org/abs/2312.14135
- Meta Perception Encoder (Vergleich der Videopfade): https://www.alphaxiv.org/abs/2504.13181
