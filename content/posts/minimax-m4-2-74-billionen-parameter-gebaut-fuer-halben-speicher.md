---
title: "MiniMax M4: 2,74 Billionen Parameter, gebaut für halben Speicher"
slug: "minimax-m4-2-74-billionen-parameter-gebaut-fuer-halben-speicher"
date: 2026-12-03
status: published
tags: [news, modelle, open-weights, llm, benchmark]
summary: "MiniMax hat am 3. Dezember M4 veröffentlicht: ein Mixture-of-Experts-Modell mit 2,74 Billionen Parametern, 66 Milliarden aktiv pro Token und einer Million Token Kontext. Die Gewichte sind noch nicht da, die Lizenz fehlt, und auf Huaweis Ascend 950DT schafft das Modell nach Herstellerangabe 1.589 Token pro Sekunde und Chip bei halbem Speicher eines Nvidia GB300. Auf den eigenen Tabellen liegt es vor den meisten offenen Modellen, verliert aber gegen Kimi K3.1 Pro auf Terminal Bench."
source_url: "https://github.com/MiniMax-AI/MiniMax-M4"
source_name: "MiniMax"
lang: de
---

## TL;DR

- MiniMax hat am 3. Dezember M4 veröffentlicht: ein {{Mixture-of-Experts}}-Modell mit 2,74 Billionen {{Parameter}}n, von denen 66 Milliarden pro {{Token}} rechnen, mit einer Million {{Token}} {{Kontextfenster}} und multimodaler Eingabe.
- Der Preis liegt bei 0,80 Dollar je Million Eingabe-Token und 3,10 Dollar je Million Ausgabe-Token, gut das Fünffache des eigenen Vorgängers M3.1 Flash.
- Die Gewichte sind noch nicht veröffentlicht. Das GitHub-Repository sagt "We will release the weights soon", eine Lizenz gibt es nicht, und bei Artificial Analysis ist M4 nicht messbar.
- Auf Huaweis Ascend 950DT schafft M4 nach Herstellerangabe 1.589 Token pro Sekunde und Chip bei 100 Token pro Sekunde je Nutzer, obwohl der Chip nur halb so viel {{HBM}} hat wie Nvidias GB300.
- Auf den eigenen Tabellen liegt M4 vor den meisten offenen Modellen. Gegen Kimi K3.1 Pro verliert es auf Terminal Bench 4.1 mit 56,6 zu 68,2, gegen Claude Fable 5.2 auf langen Softwareaufgaben um 29 Punkte.

MiniMax hat am 3. Dezember sein neues Flaggschiff vorgestellt, und die Zahl im Titel des technischen Berichts ist nicht die Parameterzahl, sondern der Engpass: "Scaling Intelligence Under Compute Constraints". 2,74 Billionen Parameter, 66 Milliarden davon pro Token aktiv, eine Million Token Kontext. Das ist mehr, als jedes US-Labor bisher offen angekündigt hat, und etwas weniger als Kimi K3.1 Pro mit 2,8 Billionen. Gebaut ist es ausdrücklich für Hardware mit weniger schnellem Speicher als der von Nvidia.

{{zahlen:m4-zahlen}}

## Was ist passiert

M4 ist ein {{Mixture-of-Experts}}-Modell mit einer Million {{Token}} {{Kontextfenster}}, das Text und Bilder verarbeitet. Zur Architektur nennt der Bericht nur, dass jede Aufmerksamkeitsschicht die neue Sparse-Attention-Variante MSA2 benutzt und der Router geteilte und geroutete Experten mischt, ohne die genaue Zahl der Schichten. Die Preise stehen seit dem ersten Tag in der Dokumentation: 0,80 Dollar je Million Eingabe-Token, 3,10 Dollar je Million Ausgabe-Token, 0,05 Dollar für das erneute Lesen zwischengespeicherter Eingabe.

Verglichen mit dem eigenen Vorgänger ist das teuer. M3.1 Flash kostet 0,15 und 0,60 Dollar, M4 also gut das Fünffache. Verglichen mit der US-Konkurrenz ist es billig. MiniMax rechnet in seiner Preistabelle einen Mischpreis vor, der von 95 Prozent Cache-Treffern und einem Ausgabe-Token je 100 Eingabe-Token ausgeht. Danach liegt M4 bei 0,1173 Dollar, Claude Opus 5.5 bei 0,5842 und Claude Fable 5.2 bei 0,9802. Die Annahme ist der ganze Trick: Wer lange Antworten schreibt statt lange Dokumente wiederholt zu lesen, zahlt den Ausgabepreis von 3,10 Dollar und sieht von dem Vorsprung wenig.

Trainiert wurde in zwei Bewegungen. Erst 28 fachlich spezialisierte Modelle parallel auf mehreren Clustern, dann zusammengeführt in ein Modell durch Destillation im On-Policy-Verfahren, bei dem jeder Lehrer seine eigenen Aufgaben mitbringt. Nachschulung und {{Reinforcement Learning}} machten laut Bericht 20 und 21 Prozent des Rechenbudgets für das Vortraining aus. Das ist der übliche Aufbau der letzten zwei Jahre, auffällig ist nur, wie offen die Zahlen genannt werden.

Auffällig ist auch, was fehlt. Das Repository trägt den Titel "open-weight", die Gewichte selbst gibt es nicht. Dort steht ein Satz: "We will release the weights soon." Eine Lizenz ist nicht veröffentlicht, ein Hugging-Face-Repository existierte am Veröffentlichungstag nicht. Damit ist M4 der dritte Fall binnen eines Monats, in dem ein chinesisches Labor ein offenes Modell feiert, bevor es offen ist ([Hy4 von Tencent im November](/hy4-soll-tencents-staerkstes-offenes-modell-sein-die-gewichte-fehlen-noch.html)). Amazon hat vor zwei Tagen mit Ergo den anderen Weg gezeigt: 626 GB auf Hugging Face, Lizenztext dabei, einen Tag später die erste entschärfte Kopie.

## Warum zählt es

Der interessante Teil steht in der Hardware. M4 wird auf Huaweis Ascend 950DT betrieben, und MiniMax stellt die Zahlen daneben: 144 statt 288 Gigabyte HBM, 4 statt 8 Terabyte pro Sekunde Bandbreite, ein Fünftel der FP8- und ein Achtel der FP4-Spitzenleistung eines GB300. Trotzdem nennt der Bericht 1.589 Token pro Sekunde und Chip bei 100 Token pro Sekunde je Nutzer, also dieselbe Geschwindigkeit im Betrieb wie bei den Nvidia-Vergleichswerten. Die Nvidia-Zahlen stammen aus SemiAnalysis InferenceX, nicht aus eigenen Läufen.

Möglich wird das durch zwei Kunstgriffe. Erstens eine neue Aufmerksamkeitsvariante, die MiniMax Sparse Attention 2 nennt und die nur einen Teil der Paare zwischen Token ausrechnet. Zweitens MFlashKV: Der {{KV-Cache}} für lange Unterhaltungen wird nicht im teuren HBM gehalten, sondern auf SSDs ausgelagert und in Vier-Kilobyte-Seiten geschrieben, passend zur Blockgröße handelsüblicher Laufwerke. Bei einer Million Token Kontext ist genau dieser Cache das, was den Speicher zuerst füllt. Wer ihn auf die Platte legt, tauscht Bandbreite gegen Kapazität.

Das ist keine Ingenieursfußnote, sondern der Grund, warum das Modell so groß sein darf. Chinesische Labore bekommen die besten Nvidia-Chips nur eingeschränkt. Wenn ein Modell so gebaut wird, dass es auf dem halben Speicher läuft, lässt sich die Rechenleistung über mehr Chips strecken statt über bessere. MiniMax verkauft das als Beitrag zur "Vielfalt der Hardware-Ökosysteme". Gemeint ist: Wir können liefern, auch wenn Nvidia nicht liefert.

Die Benchmarks stützen den Anspruch nur teilweise.

{{tabelle:m4-benchmarks}}

M4 führt die Spalte der offenen Modelle auf den meisten Zeilen an, aber nicht auf allen. Kimi K3.1 Pro gewinnt Terminal Bench 4.1 mit 68,2 gegen 56,6 und liegt auch auf dem Wirtschaftstest GDPx vorn. Der Abstand zur US-Spitze ist dort am größten, wo Aufgaben lange dauern: SWE-Marathon v1.2 liest sich 44,0 gegen 73,3 bei Claude Fable 5.2. Die Agenten-Arena gewinnt M4 mit 1.194 Punkten gegen GPT-6.2 Sol mit 1.217 nicht, obwohl MiniMax den Satz "übertrifft proprietäre Modelle in bestimmten Bereichen" genau darauf stützt.

Alle diese Zahlen sind Herstellerangaben aus einer selbst gewählten Testliste. Ein unabhängiger Lauf fehlt. Artificial Analysis führt auf seiner Anbieterseite für MiniMax nur M3.1 Flash mit 29 Punkten und M3 mit 19, M4 ist nicht dabei. Wer heute umsteigt, kauft nach Datenblatt.

## Was heißt das praktisch

Für Anwendungen mit vielen Werkzeugaufrufen und wiederholtem Kontext ist der Cache-Preis von 0,05 Dollar der eigentliche Hebel. Ein Agent, der ein großes Repository immer wieder liest, zahlt bei M4 für den wiederholten Teil ein Zwanzigstel des Eingabepreises. Ein Agent, der lange Berichte produziert, zahlt 3,10 Dollar je Million Token und liegt damit nicht mehr weit von den US-Modellen.

Wer die Gewichte will, muss warten. MiniMax betreibt M4 außerdem im eigenen Programmierprodukt MiniMax Code und im Abo M Plan. Beides ist derzeit der einzige Weg, das Modell zu benutzen, ohne eigene Hardware.

::: warnung
Die Bezeichnung "offene Gewichte" steht bisher nur im Text. Es gibt keinen Download, keine Lizenz und keine unabhängige Messung. Die Durchsatzzahlen von 1.589 Token pro Sekunde vergleichen einen eigenen Lauf auf Ascend-Hardware mit fremden Referenzwerten auf Nvidia-Hardware aus einer anderen Quelle. Und der Mischpreis von 0,1173 Dollar gilt nur bei 95 Prozent Cache-Treffern; ohne Wiederholungen kostet M4 ein Vielfaches.
:::

## Quellen

- MiniMax, "MiniMax-M4 Technical Report: Scaling Model Intelligence Under Compute Constraints", 03.12.2026 (PDF im Repository): https://github.com/MiniMax-AI/MiniMax-M4/blob/main/docs/MiniMax_M4_Technical_Report.pdf
- MiniMax, Repository MiniMax-M4 mit dem Hinweis "We will release the weights soon", 03.12.2026: https://github.com/MiniMax-AI/MiniMax-M4
- MiniMax, Preisliste der API (M4: 0,80 / 3,10 / 0,05 Dollar je Million Token), abgerufen 03.12.2026: https://platform.minimax.io/docs/pricing/overview
- Benchmarktabelle mit M4, Kimi K3.1 Pro, DeepSeek V4.1 Flash, GLM-5.3, Claude Fable 5.2, Claude Opus 5.5, GPT-6.2 Sol und Gemini 4 Neon, Abschnitt 6 des technischen Berichts
- Artificial Analysis, Anbieterseite MiniMax (nur M3.1 Flash und M3 geführt), abgerufen 03.12.2026: https://artificialanalysis.ai/providers/minimax
- Amazon, "Introducing Amazon Ergo" (Vergleich der Veröffentlichungspraxis), 01.12.2026: https://www.aboutamazon.com/amazon-ergo
