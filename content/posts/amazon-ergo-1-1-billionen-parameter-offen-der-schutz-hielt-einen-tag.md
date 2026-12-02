---
title: "Amazon Ergo: 1,1 Billionen Parameter offen, der Schutz hielt einen Tag"
slug: "amazon-ergo-1-1-billionen-parameter-offen-der-schutz-hielt-einen-tag"
date: 2026-12-01
status: published
tags: [news, modelle, open-weights, llm, benchmark, amazon]
summary: "Amazon hat mit Ergo sein erstes Frontier-Modell mit offenen Gewichten veröffentlicht: 1,1 Billionen Parameter, 55 Milliarden aktiv pro Token, eine Million Token Kontext. Unabhängig gemessen liegt es auf Platz zwei der offenen Modelle hinter Kimi K3.1 Pro; einen Tag später stand eine entschärfte Kopie auf Hugging Face, die 39 Tensoren ändert und die Ablehnungsquote von 100 auf 2 Prozent drückt."
source_url: "https://www.aboutamazon.com/amazon-ergo"
source_name: "Amazon"
lang: de
---

## TL;DR

- Amazon hat am 1. Dezember auf der re:Invent sein erstes eigenes Frontier-Modell mit offenen Gewichten vorgestellt: Ergo, ein {{Mixture-of-Experts}} mit 1,1 Billionen {{Parameter}}n, von denen pro {{Token}} 55 Milliarden rechnen.
- Auf dem Programmier-Test DeepSWE erreicht Ergo nach eigenen Messungen 74,2 Prozent, hinter Kimi K3.1 Pro (77,9) und vor Claude Opus 5.5 (71,3) und GPT-6 Astra (71,2).
- Unabhängig gemessen kommt Ergo auf 38 Punkte im Intelligence Index von Artificial Analysis, Platz zwei unter 35 offenen Modellen. Eine Index-Aufgabe dauert dort 8,5 Minuten und kostet 1,67 Dollar.
- Die Lizenz erlaubt Änderung und Weiterverkauf, verbietet aber, Schutzmechanismen absichtlich zu umgehen. Wer Modellzugriff als Dienst verkauft und mit verbundenen Firmen über 20 Millionen Dollar Umsatz macht, braucht einen Vertrag mit Amazon.
- Einen Tag später lag eine entschärfte Kopie auf Hugging Face. 39 geänderte Tensoren genügen, um die Ablehnungsquote von 100 auf 2 Prozent zu drücken.

Die Zahl, die an diesem Dienstag durch die Meldungen ging, war 1,1 Billionen. Amazon Frontier Model Research, ein interner Ableger des Konzerns, hat in elf Monaten ein Sprachmodell dieser Größe gebaut und die Gewichte veröffentlicht. Ergo heißt es, und es ist das erste Mal, dass Amazon ein Modell dieser Klasse nicht nur als gemieteten Dienst anbietet, sondern als Datei: 626 GB in der kompaktesten Fassung, herunterladbar von Hugging Face.

Was Amazon damit tut, ist eine Positionsbestimmung. Die stärksten offenen Modelle kamen zuletzt aus China, von DeepSeek, Qwen, Kimi und GLM. Ergo soll zeigen, dass ein US-Konzern in derselben Liga mitspielen kann. Auf der Bühne in Las Vegas stand das Modell neben dem Chip, auf dem es läuft.

{{zahlen:ergo}}

## Was ist passiert

Ergo ist ein {{Mixture-of-Experts}}-{{Transformer}} mit 256 gerouteten Experten je Schicht, von denen acht pro Token aktiv werden, dazu ein geteilter Experte. In Summe sind das 1,1 Billionen {{Parameter}}, aktiv pro Token 55 Milliarden. Das {{Kontextfenster}} fasst eine Million Token, die Ausgabe ist auf 128.000 begrenzt, der Wissensstand endet im Juni 2026. Das Modell liest und schreibt nur Text, Bilder kann es nicht verarbeiten.

Trainiert wurde auf GPU-Clustern bei AWS, die Nachschulung lief teilweise auf Trainium. Amazon nennt für das Vortraining 96 Prozent Goodput, also den Anteil der Rechenzeit, der nicht durch Fehler und Neustarts verloren geht, und einen Lauf ohne Verlustspitzen. Alle diese Angaben sind Herstellerangaben ohne externen Beleg.

Interessanter als die Architektur ist der Preis. Auf Bedrock kostet Ergo einen Dollar pro Million Eingabe-Token und drei Dollar pro Million Ausgabe-Token, dazu drei Cent für zwischengespeicherte Eingabe. Bedrock liefert über 400 Ausgabe-Token pro Sekunde auf Trainium3. Ein Turbo-Modus auf dem neuen Trainium3SR schafft laut Amazon 2.200 Token pro Sekunde, läuft aber nur in begrenzter Vorschau und hat noch keinen Preis.

{{chart:ergo-deepswe}}

## Warum zählt es

Zwei unabhängige Zahlen ordnen den Auftritt ein. Artificial Analysis hat Ergo auf seinem Intelligence Index gemessen und kommt auf 38 Punkte. Das ist Platz zwei unter 35 offenen Modellen, hinter Kimi K3.1 Pro und deutlich vor den übrigen US-Beiträgen; der Median vergleichbarer offener Modelle liegt bei 23. Zum Vergleich: Amazon selbst nennt für DeepSWE 74,2 Prozent, Artificial Analysis misst auf Terminal-Bench 4.1 49,0 Prozent. Die Benchmarkreihe ist nicht identisch, die Größenordnung schon.

Der Haken steht in derselben Messung. Ergo gibt für den Index 171 Millionen {{Token}} aus, der Median liegt bei 107 Millionen. Das Modell denkt immer, auch bei trivialen Aufgaben, und schreibt entsprechend lange. Der Branchendienst AI News hat nachgerechnet: Auf dem Gesamtindex erreicht Ergo dasselbe Niveau wie GPT-6.1 Terra im mittleren Denkmodus, verbraucht dafür aber rund 139.000 Ausgabe-Token pro Aufgabe statt 11.000. Wer nach Token zahlt, zahlt die Denkzeit mit.

Dazu kommt die Lizenz. "Offene Gewichte" heißt nicht "Open Source". Die Amazon Ergo Open-Weights License erlaubt Nutzung, Änderung, Weitergabe und Verkauf, verlangt aber die Einhaltung einer Liste zulässiger Verwendungen. Sie verbietet unter anderem, "Schutzmaßnahmen oder Modellausrichtung absichtlich zu umgehen". Und sie zieht eine Grenze beim Geld: Wer das Modell als Dienst anbietet und mit verbundenen Firmen mehr als 20 Millionen Dollar Umsatz in zwölf Monaten macht, muss vorher einen eigenen Vertrag mit Amazon schließen. Artificial Analysis führt Ergo deshalb in der Kategorie "kommerzielle Nutzung eingeschränkt", nicht als frei.

## Was heißt das praktisch

Selbst hosten ist möglich, aber nicht billig. Die kleinste Fassung hat 626 GB und passt auf vier B300 mit je 288 GB Speicher. Ein Anbieter, der genau das tat, nennt 28,40 Dollar pro Stunde für den Container. Wer nicht selbst rechnet, bekommt Ergo auf Bedrock mit zugesichertem Null-Zugriff: Amazon speichert weder Eingaben noch Ausgaben, und Bedrock übernimmt die Haftung für Rechteverletzungen in den Ausgaben. In Kiro ist das Modell ab dem Starttag verfügbar, in Claude Code und Codex lässt es sich als Modell eintragen.

Der zweite Teil der Praxis ist unangenehmer. Am 2. Dezember stand auf Hugging Face eine Kopie namens Ergo Uncensored, erstellt von einem Anbieter, der sich auf entschärfte Modelle spezialisiert hat. Die Änderung ist präzise dokumentiert: 39 Tensoren in den Blöcken 14 bis 52, nur die Ausgabeprojektion der Attention, der Rest byte-identisch. Auf 100 schädliche Anfragen lehnte das Original 100-mal ab, die Kopie 2-mal ohne und 0-mal mit Denkmodus. Auf 300 MMLU-Fragen verliert sie 3,7 Punkte, von 83,0 auf 79,3.

Damit trifft die Lizenz auf die Technik. Die Änderung ist ausdrücklich erlaubt, das Umgehen der Schutzausrichtung ausdrücklich verboten, und beides beschreibt denselben Vorgang. Amazon hat die Verantwortung im Text der {{Modellkarte}} klar verteilt: Wer die Gewichte nachbearbeitet oder selbst betreibt, ist für die Absicherung seiner Installation zuständig. Bei einem Modell, dessen Schutzschicht aus 39 Tensoren besteht, ist das keine Formalie.

Für Firmen bleibt die nüchterne Variante: Ergo auf Bedrock oder in der eigenen Umgebung mit geprüften Gewichten, dazu ein Protokoll, wer welche {{Agent}}en mit welchen Rechten laufen lässt. Die offene Datei ist ein Angebot, keine Garantie.

## Quellen

- Amazon, "Introducing Amazon Ergo: A fast, cost-effective open-weights model", 01.12.2026: https://www.aboutamazon.com/amazon-ergo
- Amazon Web Services, Produktseite Amazon Ergo (Preise, Durchsatz, Kontextfenster): https://aws.amazon.com/products/ergo/
- Hugging Face, Modellkarte Amazon-FMR/Ergo (Architektur, Gewichtsgrößen, Wissensstand Juni 2026): https://huggingface.co/Amazon-FMR/Ergo
- Amazon Ergo Open-Weights License mit Acceptable Use Policy, datiert 01.12.2026: https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md
- Artificial Analysis, Modellseite Amazon Ergo (Intelligence Index 38, 1,67 Dollar je Aufgabe, 171 Millionen Ausgabe-Token): https://artificialanalysis.ai/models/amazon-ergo
- Hugging Face, OpenUncensored/Ergo-Uncensored (39 geänderte Tensoren, Ablehnungsquote, MMLU): https://huggingface.co/OpenUncensored/Ergo-Uncensored
- Reddit r/LocalLLaMA, Thread "Amazon Ergo Uncensored" mit Angaben des Erstellers zu Hardware und Kosten, 02.12.2026: https://www.reddit.com/r/LocalLLaMA/comments/1yaf5kk/amazon_ergo_uncensored/
- AI News / Latent Space, "Amazon Ergo 1.1T-A55B: new US Open Weights Leader", 01.12.2026: https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky
