---
title: "Qwen4-35B-A3B: eine Million Token Kontext auf einer Grafikkarte"
slug: "qwen4-35b-a3b-eine-million-token-kontext-auf-einer-grafikkarte"
date: 2026-12-04
status: published
tags: [news, modelle, open-weights, llm, benchmark]
summary: "Qwen hat am 4. Dezember Qwen4-35B-A3B unter Apache-2.0 veröffentlicht: 35 Milliarden Hauptparameter, 3 Milliarden pro Token aktiv, 20,5 Milliarden N-Gramm-Einbettungen und ein natives Kontextfenster von 1.048.576 Token. Der KV-Cache für eine Million Token belegt in NVFP4 nur 8 GiB statt 80 GiB, die N-Gramm-Tabelle liegt im Arbeitsspeicher der CPU. Bei Artificial Analysis erreicht das Modell 25 Punkte, Qwen3.8-Flash-Next mit dreifacher Parameterzahl 28; bei Programmieraufgaben liegt es mit 16,1 zu 27,1 Prozent deutlich zurück, beim Nicht-Halluzinieren mit 79,6 zu 53,2 Prozent vorn."
source_url: "https://huggingface.co/blog/qwen4"
source_name: "Qwen Team"
lang: de
---

## TL;DR

- Qwen hat am 4. Dezember Qwen4-35B-A3B veröffentlicht, das erste offene Modell der Qwen4-Reihe: Apache-2.0, 35 Milliarden Hauptparameter, davon nach Angaben der Modellkarte 3 Milliarden pro {{Token}} aktiv, dazu 20,5 Milliarden N-Gramm-Einbettungen. Insgesamt sind es 57 Milliarden {{Parameter}}.
- Das {{Kontextfenster}} umfasst nativ 1.048.576 {{Token}}, Eingabe aus Text, Bild und Video, Ausgabe als Text.
- Der {{KV-Cache}} für eine Million Token belegt in NVFP4 nur 8 GiB. Mit klassischer Aufmerksamkeit in BF16 über alle 40 Schichten wären es 80 GiB. Die 20,5 Milliarden N-Gramm-Parameter liegen im Arbeitsspeicher der CPU.
- Bei Artificial Analysis erreicht das Modell 25 Punkte im Intelligence Index. Qwen3.8-Flash-Next kommt mit 176 Milliarden Parametern auf 28, das Flaggschiff Qwen4-Max auf 43.
- Bei Programmieraufgaben ist die Lücke größer als die Werbetafel suggeriert: FrontierCode 2.0 steht bei 16,1 gegen 27,1 Prozent. Und das Modell schreibt mehr statt weniger: 175 Millionen Ausgabe-Token gegen 156 Millionen beim Vorgänger.

Apache-2.0, Gewichte auf Hugging Face, Tag-null-Unterstützung in llama.cpp, vLLM, SGLang und MLX: Qwen4-35B-A3B ist an dem Punkt angekommen, an dem die letzten drei offenen Ankündigungen aus China und den USA noch nicht waren. MiniMax M4 wartet seit drei Tagen auf seine Dateien, Amazon Ergo brauchte einen Tag bis zur ersten entschärften Kopie, Tencent Hy4 hat bis heute keine Gewichte. Qwen liefert am ersten Tag einen Download-Link und eine Lizenz, die kommerzielle Nutzung ohne Rückfrage erlaubt.

{{zahlen:qwen4-zahlen}}

## Was ist passiert

Der Aufbau folgt einer Schleife, die sich zehnmal wiederholt und dabei vier Schichten umfasst: dreimal Gated DeltaNet mit {{Mixture-of-Experts}}, dann einmal Qwen Sparse Attention mit {{Mixture-of-Experts}}. Gated DeltaNet ist eine lineare Aufmerksamkeit, die beim Lesen ein Gedächtnis fester Größe fortschreibt. Sie wächst nicht mit dem Text, verliert aber Details. Deshalb folgt alle vier Schichten eine {{Sparse Attention}}, die gezielt einzelne Token aus der ganzen Eingabe nachliest.

Wie sie auswählt, steht in der Modellkarte: Ein kleiner Indexer fasst je vier Token zu einer Gruppe zusammen und mittelt deren Schlüssel. Pro Abfrage greift er bis zu 512 dieser Gruppen heraus, also höchstens 2.048 Token. Nur diese 10 Schichten von Qwen Sparse Attention halten einen {{KV-Cache}}. Die 30 DeltaNet-Schichten halten einen Zustand, dessen Größe von der Textlänge unabhängig ist.

Dazu kommt ein Bauteil, das es in dieser Größe noch nicht gab. In der zweiten Schicht sitzt eine Einbettungstabelle mit 20,5 Milliarden Parametern und zehn Millionen Bi- und Trigrammen. Jedes Token liest daraus 16 Zeilen, acht für die letzten zwei Token und acht für die letzten drei. Der Rest des Netzwerks muss diese kurzen Folgen dann nicht mehr ausrechnen. Qwen nennt das Per-Layer N-Gram Embedding, kurz PLE. Es ist der Grund, warum das Modell 57 Milliarden Parameter hat und trotzdem wie ein 35-Milliarden-Modell rechnet.

Die Bildeingabe läuft über einen Vision-Transformer, der Bilder in 16-mal-16-Pixel-Felder zerlegt und je vier davon zu einem visuellen Token zusammenfasst. Bei Videos tastet der Prozessor zwei Bilder je Sekunde ab und paart aufeinanderfolgende Aufnahmen. Denkstufen lassen sich über `reasoning_effort` in vier Stufen schalten, von `xhigh` bis `off`; voreingestellt ist `high`.

## Warum zählt es

Langes {{Kontextfenster}} war bisher eine Speicherfrage. Ein Modell mit 40 Schichten klassischer Aufmerksamkeit braucht für eine Million Token einen KV-Cache, der bei BF16 rund 80 GiB belegt. Das passt auf keine einzelne Grafikkarte, die man kauft. vLLM rechnet für Qwen4 vor, wie die Zahl auf 8 GiB fällt: nur 10 statt 40 Schichten halten überhaupt einen Cache, und der liegt in NVFP4, einem 4-Bit-Format, auf das Qwen trainiert hat. Die N-Gramm-Tabelle würde im FP8-Checkpoint weitere 20,5 GB Grafikspeicher belegen. vLLM hält sie stattdessen im Arbeitsspeicher des Hosts und sammelt die Zeilen über einen zweiten Datenstrom ein, während die Schicht davor noch rechnet.

Damit passen Modell und eine Million Token Kontext auf eine GPU. Das ist der eigentliche Produktfortschritt, nicht die Punktzahl. Wer lange Dokumente, ganze Codebasen oder stundenlange Sitzungen verarbeitet, merkt den Unterschied nicht an der Antwortqualität, sondern daran, dass die Sitzung überhaupt nicht abbricht.

Für den Rechner unter dem Schreibtisch gibt es den üblichen Weg über {{Quantisierung}}. Auf Hugging Face liegen Fassungen mit 4, 6 und 8 Bit, die 4-Bit-Variante ist rund 34 GB groß, was in den Kommentaren für Verwirrung sorgte, bis jemand die 20 Milliarden N-Gramm-Parameter ins Spiel brachte. Diese Tabelle darf laut Qwen auf einer SSD liegen, der Rest nicht. Auf einem Mac mit M5 steigert die spekulative Dekodierung über den mitgelieferten MTP-Kopf die Geschwindigkeit um 22 Prozent, wenn man drei Entwurfs-Token einstellt; die Zahl stammt aus dem Hugging-Face-Blog und bezieht sich auf die 4-Bit-Fassung.

## Was heißt das praktisch

Qwen bewirbt das Modell mit einem Satz aus dem eigenen Beitrag: Es sei mit dem viel größeren Qwen3.8-Flash-Next vergleichbar, bei manchen Aufgaben sogar besser. Die unabhängige Messung von Artificial Analysis zeigt, was "vergleichbar" heißt.

{{tabelle:qwen4-vergleich}}

25 gegen 28 Punkte im Intelligence Index, bei einem Drittel der Parameter. Das ist ein starkes Ergebnis für ein Modell dieser Klasse: Der Median offener Modelle zwischen 40 und 150 Milliarden Parametern liegt bei 9 Punkten. Es ist aber kein Gleichstand. Bei Programmieraufgaben klafft die Lücke deutlicher, FrontierCode 2.0 steht bei 16,1 gegen 27,1 Prozent. Dieselbe Beobachtung machte ein Leser im LocalLLaMA-Thread, der die Diagramme des Modells durchging: FrontierCode sei "ein riesiger Abstand", dafür gewinne Qwen4 auf DeepSWE um etwa drei Punkte.

Zwei Zahlen kippen die Werbung in die andere Richtung. Beim Nicht-Halluzinieren liegt Qwen4 mit 79,6 Prozent weit über Qwen3.8-Flash-Next, das nur 53,2 Prozent seiner Antworten ohne Erfindung hinbekommt. Und bei AutomationBench, einem Test für wiederholbare Büroabläufe, gewinnt das kleinere Modell mit 57,9 gegen 55,9 Prozent. Die Stärken liegen also dort, wo es um sauberes Arbeiten mit gegebenem Material geht, nicht beim eigenständigen Lösen schwieriger Aufgaben.

Eine Angabe im Modellkarte widerspricht der Messung. Qwen schreibt, Qwen4 senke die Token-Kosten pro Aufgabe, weil es in jeder Runde knapper denke. Artificial Analysis zählt für seinen Index 175 Millionen Ausgabe-Token, bei Qwen3.8-Flash-Next sind es 156 Millionen. Beide Modelle gelten dort als sehr gesprächig, das kleinere noch etwas mehr als das große. Der Preis pro Token ist trotzdem niedriger: 0,06 Dollar je Million Eingabe und 0,36 Dollar je Million Ausgabe gegen 0,15 und 0,47. Pro gelöster Aufgabe kosten beide fast dasselbe, 0,55 gegen 0,57 Dollar, weil das kleinere Modell das Gesparte wieder ausschreibt.

::: warnung
**Der eigene Trainingslauf zeigt die Grenze der Methode.** Der Hugging-Face-Blog enthält ein Beispiel, wie man Qwen4 mit TRL für Cyber-Abwehr nachtrainiert. Auf zwölf zurückgehaltenen Aufgaben eines CyberDefense-Benchmarks löst das Basismodell 4, die Fassung nach 50 Updates 6, die nach 100 Updates nur noch 3. Der Belohnungswert im Training stieg dabei weiter. Wer solche Läufe nachbaut, sollte auf die Aufgaben schauen und nicht auf die Trainingskurve.
:::

Im LocalLLaMA-Thread mit 294 Kommentaren überwiegt Begeisterung, aber die brauchbaren Hinweise stehen weiter unten. Ein Nutzer berichtet, das Modell laufe auf seinem Mac bis etwa 650.000 Token Kontext schnell und falle danach auf das Tempo von Qwen3.8-Flash-Next zurück; es habe aber Fehler gefunden, an denen der Vorgänger gescheitert sei. Das ist eine einzelne Messung auf einem Rechner ohne Angabe der Hardware, und sie passt zur Architektur: Irgendwann sind die 10 Sparse-Schichten mit ihrem gewählten Budget der Engpass.

Wer das Modell lokal ausprobieren will, braucht Geduld beim Download und mindestens 24 GB Speicher für die 4-Bit-Fassung, eher mehr. Wer es über die API nutzt, zahlt für einen Kontext, den die meisten Anwendungen nicht brauchen. Beides ist kein Argument gegen das Modell, sondern eine Frage der Aufgabe.

## Quellen

- Hugging Face, "Welcome Qwen 4: Cutting-edge intelligence on-device", 4. Dezember 2026: https://huggingface.co/blog/qwen4
- Modellkarte Qwen4-35B-A3B, Qwen Team, Dezember 2026: https://huggingface.co/Qwen/Qwen4-35B-A3B
- vLLM, "Qwen4-35B-A3B on vLLM: Day-0 Support", 4. Dezember 2026: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
- Artificial Analysis, Modellseite Qwen4 35B A3B, abgerufen am 4. Dezember 2026: https://artificialanalysis.ai/models/qwen4-35b-a3b
- Artificial Analysis, Modellseite Qwen3.8-Flash-Next, abgerufen am 4. Dezember 2026: https://artificialanalysis.ai/models/qwen3-8-flash-next
- LocalLLaMA, Thread "Qwen/Qwen4-35B-A3B · Hugging Face", 4. Dezember 2026: https://reddit.com/comments/1ycc36w
