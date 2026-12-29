---
title: "MiniCPM-o 5.5: Ein 35-Milliarden-Modell, das beim Zuhören Werkzeuge aufruft"
slug: "minicpm-o-5-5-ein-35-milliarden-modell-das-beim-zuhoeren-werkzeuge-aufruft"
date: 2026-12-29
status: published
tags: [news, open-weights, modelle, llm, agenten]
summary: "OpenBMB hat die Gewichte von MiniCPM-o 5.5 veröffentlicht: 35B-A3B, Apache 2.0, ein Full-Duplex-Modell, das Video und Ton in Echtzeit verarbeitet, spricht und dabei Werkzeuge aufruft. Die Herstellerzahlen nennen 76,6 auf Omni-StreamingEval, 86,4 auf FDB v1.5 und 60,0 auf FDB v3; im eigenen Agententest werden 37,0 Prozent der Aufgaben vollständig gelöst."
source_url: "https://github.com/OpenBMB/MiniCPM-o"
source_name: "OpenBMB"
lang: de
---

## TL;DR

- OpenBMB hat am Dienstag die Gewichte von MiniCPM-o 5.5 veröffentlicht. Das Modell hat 35 Milliarden Parameter, von denen je Token 3 Milliarden rechnen, und steht unter Apache 2.0, als BF16 sowie in GGUF, GPTQ und AWQ. Eine Schnittstelle gab es schon seit dem 23. Dezember; einen Preis für das neue Modell nennt die Plattform bislang nicht.
- Das Unternehmen nennt es das erste "native full-duplex omni-modale Agentenmodell": Es sieht und hört in Echtzeit zu, spricht weiter und ruft dabei Werkzeuge auf. Das ist eine Herstellerangabe.
- Die eigenen Zahlen lauten 76,6 auf Omni-StreamingEval, 86,4 auf FDB v1.5 und 60,0 auf FDB v3, verglichen mit 61,5 für Doubao-Seed-Realtime-1.0, 80,1 für GPT-Live-1 und 59,0 für Gemini 4 Live. Drei Tests, drei Vergleichsmodelle, alles vom Hersteller.
- Im eigenen Agententest OmniLiveAct bestehen 42,8 Prozent der erwarteten Werkzeugaufrufe, 37,0 Prozent der Aufgaben werden vollständig gelöst. Diese Zahlen stehen im Blog der vLLM-Entwickler, nicht im Modellkarten-Text.
- Auf einem M4-iPad soll der Speicherbedarf von 42,4 auf 7,58 GiB sinken und die P95-Latenz je Entscheidung von 2,28 auf 0,88 Sekunden fallen. Belege von außen gibt es für diese Werte nicht.

## Was ist passiert

Die Arbeitsgruppe hinter MiniCPM, ein Verbund der Tsinghua-Universität und des Unternehmens ModelBest, hat am Dienstag die Gewichte von MiniCPM-o 5.5 zum Download gestellt ([OpenBMB auf GitHub](https://github.com/OpenBMB/MiniCPM-o)). Im Änderungsprotokoll des Projekts steht der 29. Dezember. Die Schnittstelle über die Plattform von ModelBest war schon am 23. Dezember an den Start gegangen; deren Preisseite, zuletzt am 12. November aktualisiert, führt MiniCPM-o 5.5 nicht, nur den Vorgänger MiniCPM-o 4.5 Realtime mit 3 und 9 Credits je Million Token ([Models and pricing](https://platform.modelbest.ai/console/docs/models)). Die Gewichte liegen auf Hugging Face und ModelScope als BF16, dort mit 36 Milliarden Parametern ausgewiesen, dazu kommen GGUF-, GPTQ- und AWQ-Fassungen für {{Quantisierung}}. Code und Gewichte stehen unter Apache 2.0, also {{Offene Gewichte}}.

Das Modell ist ein {{Mixture-of-Experts}} mit 35 Milliarden Parametern und 3 Milliarden, die je Token aktiv sind. Nach der Beschreibung der vLLM-Entwickler, die die Aufrufkette aus der Konfigurationsdatei nachgebaut haben, steckt unter der Haube ein Qwen3.5-35B-A3B als Sprachkern, dazu der Bildencoder aus MiniCPM-V 4.7 und ein {{Multimodal}}er Audioteil, der als streamender Whisper-Encoder arbeitet ([vLLM-Blog](https://blog.vllm.ai/2026/12/29/minicpm-o-5-5.html)). Der Sprachkern hat 40 Schichten. Eine Sekunde Ton bei 16 kHz ergibt 100 Mel-Frames, die nach zwei Rechenschritten zu 10 Einbettungen werden.

Der Unterschied zu gewöhnlichen Sprachassistenten liegt im Takt. {{Full-Duplex}} heißt, dass das Modell weiter zuhört, während es spricht, und dass neue Eingaben die Antwort im Lauf ändern können. OpenBMB nennt sein Verfahren OmniAgent-Flow. Jede Eingabeeinheit, egal ob ein Abschnitt Video oder ein Vielfaches einer Sekunde Ton, wird dabei in zwei Slots aufgeteilt. Erst füllt der Sprachkern den gesprochenen Slot mit Text oder mit der Entscheidung, still zu bleiben. Danach füllt er einen nicht gesprochenen Slot mit Nachdenken und Werkzeugaufrufen. An den Sprachgenerator gehen nur der gesprochene Text und seine verborgenen Zustände, die Aufrufe gehen an die Anwendung.

Das Besondere ist, wie die Aufrufe mit dem Ton verwoben sind. Ein Werkzeugaufruf kann über drei aufeinanderfolgende Einheiten laufen, und das Modell hört währenddessen weiter. Die Entwickler der vLLM-Software beschreiben den Ablauf an drei aufeinanderfolgenden Einheiten. In der ersten entscheidet der Sprachkern zu schweigen und beginnt einen Aufruf, dessen Text nicht in das Budget von 45 Token im nicht gesprochenen Slot passt. In der zweiten wird das Fragment weitergereicht. Erst die dritte Einheit enthält eine gesprochene Antwort und einen neuen Aufruf ([vLLM-Blog](https://blog.vllm.ai/2026/12/29/minicpm-o-5-5.html)). Kommt das Ergebnis eines Aufrufs später, als die nächste Einheit beginnt, sieht das Modell nur den Startvermerk und zieht das Ergebnis in der folgenden Einheit nach.

{{zahlen:minicpm-o-55-zahlen}}

Die Vergleichszahlen der Modellkarte sind vollständig. Auf dem Test Omni-StreamingEval steht das Modell bei 76,6 Punkten und damit über Doubao-Seed-Realtime-1.0 mit 61,5. Auf FDB v1.5 sind es 86,4 gegen 80,1 für GPT-Live-1, auf FDB v3 60,0 gegen 59,0 für Gemini 4 Live ([Modellkarte](https://huggingface.co/openbmb/MiniCPM-o-5_5)). Es sind drei verschiedene Tests gegen drei verschiedene Wettbewerber, jeweils der Optik halber in derselben Zeile genannt; in einem einzelnen Test treten die drei Wettbewerber nicht gegeneinander an. Für die Herstellerangabe "Bestwert unter Modellen unter 100 Milliarden Parameter" fehlt eine unabhängige Messung.

Der Agententest, der am ehesten zeigt, was das Modell wirklich kann, steht im vLLM-Blog. OpenBMB misst darin mit dem eigenen Test OmniLiveAct, ob ein Werkzeugaufruf innerhalb von zwei Sekunden nach dem Zielereignis eintrifft, ob der Name exakt stimmt und ob die Argumente mindestens vier von fünf Punkten für Sinnhaftigkeit erreichen. Über 100 Aufgaben und drei Durchläufe bleiben 42,8 Prozent der erwarteten Aufrufe übrig (Action Pass@1) und 37,0 Prozent vollständig gelöste Aufgaben (Task Pass@1). Zehn der Aufgaben enthalten eine Änderung der Vorgabe mitten im Ablauf.

In r/LocalLLaMA stand der Beitrag bis Dienstagabend bei 270 Punkten, 41 Kommentare hingen daran ([r/LocalLLaMA](https://reddit.com/comments/1ywik73)). Die Stimmung ist freundlich: "Full duplex is the future of local", schreibt einer. Andere fragen, wann die GGUF-Fassungen kommen, wie man so ein Modell tatsächlich im Alltag anspricht, und einer hält fest, dass der echte Test der Unterbrechungen sei: wie schnell das Modell den Mund hält, wenn man hineinredet.

## Warum zählt es

Echtzeit-Assistenten mit Unterbrechungen gab es 2026 bei mehreren Anbietern, aber nur als gehostete Dienste über Schnittstellen: Gemini 4 Live, GPT-Live, Doubao-Seed-Realtime. MiniCPM-o 5.5 ist der erste Versuch, ein solches Modell komplett zum Download anzubieten. Mit Apache 2.0 dürfen andere es umbauen, feinabstimmen und vertreiben. Für Anbieter von Sprachdiensten und für alle, die so etwas nur gegen Datenweitergabe bekommen hätten, ändert das die Rechnung.

Die Größe ist der zweite Punkt. 35 Milliarden Parameter bei 3 Milliarden aktiven Werten je Token sind die Bauart, die dieses Jahr zur Standardgröße für Modelle wurde, die noch auf Hochschulrechnern und neueren Laptops laufen. OpenBMB nennt für den eigenen Beschleuniger Latenzen auf einem M4-iPad; harte Messungen auf anderen Geräten gibt es noch nicht.

Was die Zahlen nicht sagen. Der Agententest mit 37 Prozent vollständig gelösten Aufgaben zeigt, dass das Modell beim mehrschrittigen Werkzeugeinsatz noch nicht fertig ist, und das ist die eigene Messung des Herstellers. Wer die drei Duplex-Werte liest, sollte wissen, dass die Gegenmodelle auf jeweils anderen Tests stehen. Die Zahlen vergleichen deshalb nicht Modelle, sondern Testaufbauten.

## Was heißt das praktisch

Wer es selbst betreiben will, lädt die GGUF- oder AWQ-Fassung herunter und startet sie über llama.cpp-omni, vLLM oder vLLM-Omni; die Entwickler haben für das Realtime-Verfahren eine WebSocket-Schnittstelle an der Adresse /v1/realtime beschrieben, mit einem Tool-Runner, der Werkzeugaufrufe an eigene Programme verteilt ([vLLM-Blog](https://blog.vllm.ai/2026/12/29/minicpm-o-5-5.html)). Wer nichts installieren will, kann die Schnittstelle bei ModelBest nutzen, die seit dem 23. Dezember offen ist.

Wer es testet, sollte das prüfen, was in dem Reddit-Thread bezweifelt wird: ob das Modell beim Hineinreden wirklich stehenbleibt, wie viel Verzögerung zwischen Rede und Antwort liegt und ob die Werkzeugaufrufe stimmen, wenn man sie nicht in einem Labor, sondern an einem Küchentisch ansagt. Bis dahin gelten die Latenz- und Speicherwerte als Herstellerversprechen.

## Quellen

- OpenBMB, MiniCPM-o … on GitHub, Änderungsprotokoll 23.12. und 29.12.2026: https://github.com/OpenBMB/MiniCPM-o
- Hugging Face, Modellkarte MiniCPM-o 5.5: https://huggingface.co/openbmb/MiniCPM-o-5_5
- vLLM, "Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni", 29.12.2026: https://blog.vllm.ai/2026/12/29/minicpm-o-5-5.html
- OpenBMB, Testbeschreibung OmniLiveAct: https://github.com/OpenBMB/MiniCPM-o/blob/main/docs/OmniLiveAct.md
- r/LocalLLaMA, Diskussion "MiniCPM-o 5.5 just dropped", 29.12.2026: https://reddit.com/comments/1ywik73
