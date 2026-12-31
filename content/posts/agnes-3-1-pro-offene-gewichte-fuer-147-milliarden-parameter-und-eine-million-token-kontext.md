---
title: "Agnes 3.1 Pro: Offene Gewichte für 147 Milliarden Parameter und eine Million Token Kontext"
slug: "agnes-3-1-pro-offene-gewichte-fuer-147-milliarden-parameter-und-eine-million-token-kontext"
date: 2026-12-31
time: "10:50"
status: published
tags: [news, open-weights, modelle, llm]
summary: "Agnes AI hat Agnes 3.1 Pro und Flash auf Hugging Face veröffentlicht: 147 Milliarden Sprachparameter, 8,3 Milliarden je Token aktiv, 345 Gigabyte Grafikkartenspeicher in BF16. Pro steht unter der Qwen Community License 1.0, Flash unter Apache 2.0. Die Vergleichszahlen sind eigene Messungen; auf Terminal-Bench 4.1 steht Pro auf dem letzten Platz."
source_url: "https://huggingface.co/Agnes-AI/Agnes-3.1-Pro"
source_name: "Agnes AI"
lang: de
---

## TL;DR

- Agnes AI hat am Donnerstag die Gewichte von Agnes 3.1 Pro und Agnes 3.1 Flash auf Hugging Face gestellt. Pro bringt rund 147 Milliarden Sprachparameter, von denen 8,3 Milliarden je Token rechnen; mit Bildencoder und einer N-Gramm-Tabelle sind es etwa 198 Milliarden.
- Die Modellkarte nennt ein {{Kontextfenster}} von einer Million Token, Text-, Bild- und Videoeingabe und 396 Gigabyte Gewichte in BF16. Für den Betrieb verlangt sie 345 Gigabyte Grafikkartenspeicher und rund 100 Gigabyte Arbeitsspeicher für die N-Gramm-Tabelle.
- Pro steht unter der Qwen Community License 1.0: Wer das Modell als Dienst anbietet, braucht eine Erlaubnis von Qwen. Flash steht unter Apache 2.0. Ein Trainingsbericht oder Paper fehlt bei beiden.
- Die Vergleichszahlen sind eine eigene Messung von Agnes AI. DeepSWE 1.1 nennt 79,6 Punkte und Platz eins vor Kimi K3.1 Pro, Terminal-Bench 4.1 nennt 50,8 Punkte und Platz sechs von sechs.
- In r/LocalLLaMA steht der Pro-Thread bei 387 Punkten. Die ersten Antworten schwanken zwischen „Big if true" und „Too good to be true".

## Was ist passiert

Am Donnerstagmorgen hat die Organisation Agnes AI auf Hugging Face die Modellkarten von Agnes 3.1 Pro und Agnes 3.1 Flash freigeschaltet. Die Pro-Seite steht dort seit 10:50 Uhr mitteleuropäischer Zeit, die Flash-Seite seit 10:49 ([Agnes 3.1 Pro](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro), [Agnes 3.1 Flash](https://huggingface.co/Agnes-AI/Agnes-3.1-Flash)). Beide Modelle liegen als BF16-{{Modellgewichte}} zum direkten Download, ohne Antrag. Die Organisation ist nicht neu: Auf ihrem Profil liegen seit August mehrere Modelle, darunter Agnes 3.0 Flash und Agnes 2.5 Pro Theta.

Agnes 3.1 Pro ist ein {{Mixture-of-Experts}} mit 56 Textschichten. Jeder Block wählt aus 512 Experten zehn aus, dazu kommt ein geteilter Experte. Eine Gruppe mittlerer Schichten wird je Token mehrfach durchlaufen, die Karte nennt das „looped depth"; der Loop steckt im Checkpoint, jede Runde hat eigenen Cache-Zustand. Je vier Schichten bilden eine Gruppe: drei lineare Aufmerksamkeitsschichten mit konstantem Zustand und eine dünne {{Sparse Attention}} mit einem Indexer, der je Abfrage 2.048 Token auswählt. Dazu kommt eine N-Gramm-Tabelle mit 20 Millionen Bigramm- und Trigramm-Einträgen und 51 Milliarden Parametern, die eine frühe Schicht speist und beim Betrieb im Arbeitsspeicher liegt. Der Bildencoder hat 27 Schichten und 0,45 Milliarden Parameter. Die Kontextgrenze steht in der Konfiguration bei einer Million Token, erreicht über YaRN mit Faktor 4 über einem Grundfenster von 262.144 Token.

Die kleinere Fassung ist anders geschnitten. Agnes 3.1 Flash hat 42 Milliarden Parameter, von denen 4,4 Milliarden je Token aktiv sind. Dazu kommen 48 Schichten, 256 Experten mit Top-8-Auswahl, eine N-Gramm-Tabelle mit 20 Milliarden Parametern und ein 0,9 Milliarden Parameter großes Modul für Multi-Token-Vorhersage. Als Kontext nennt die Karte 1.048.576 Token. Das Gewichtspaket ist 127,2 Gigabyte groß und liegt in 37 Dateien.

Der Unterschied steckt auch im Kleingedruckten. Pro trägt die Qwen Community License 1.0 mit dem Copyright-Vermerk Qwen 2026. Wer darauf ein „Model as a Service" oder einen „AI Work Assistant" aufbauen will, braucht eine eigene Erlaubnis von Qwen. Ab 100 Millionen monatlichen Nutzern oder 20 Millionen Dollar Monatsumsatz muss der Modellname in der Oberfläche stehen ([Lizenz](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/blob/main/LICENSE)). Flash steht unter Apache 2.0. Die Lizenz aus dem Qwen-Haus passt zum Auslieferungsweg. Das mitgelieferte Plugin für vLLM schreibt die Konfiguration auf den Modelltyp qwen4_exp und die Architektur Qwen4ExpForConditionalGeneration um und lässt den Checkpoint im eingebauten Qwen4-Exp-Pfad von vLLM laufen ([Plugin](https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/blob/main/vllm_plugin/agnes_pro_vllm_plugin/__init__.py)). Auf welchem Basismodell trainiert wurde, sagt die Karte nicht.

Eine Zeile im Chat-Template weicht von der Karte ab. Jede Konversation beginnt mit einem festen Systemblock, der das Modell als „Agnes 3.1 Pro, a language model developed by Sapiens AI" vorstellt. Die Hugging-Face-Organisation heißt Agnes AI, ihr X-Konto agnesai_sapiens.

{{zahlen:agnes-31-zahlen}}

Bei den Zahlen steht Pro auf DeepSWE 1.1 vorn: 79,6 Punkte gegen 75,5 für Kimi K3.1 Pro und 74,2 für Claude Opus 5.5. Auf OfficeQA Pro v2 nennt die Karte 64,44 gegen 64,4 für Kimi und 62,2 für Opus 5.5, auf GPQA-Diamond 94,42 gegen 96,6 für GPT-6.3 Astra. Auf Terminal-Bench 4.1 steht das Modell mit 50,8 Punkten auf dem letzten Platz der sechs genannten Vergleichsmodelle, Kimi K3.1 Pro kommt auf 68,2, Claude Opus 5.5 auf 66,4. Auf HLE-Diamond sind es 40,7 gegen 73,9 für Astra und 67,9 für Opus 5.5. Flash steht auf DeepSWE 1.1 bei 73,45 gegen 66,6 für GPT-6 Luna und auf GPQA-Diamond bei 85,86 gegen 92,0 für Claude Opus 4.8. Beim Wissensmaß AA-Omniscience nennt die Karte eine Trefferquote von 39,33 Prozent und einen Netto-Score von minus 4,33.

::: warnung
Die Tabelle ist eine eigene Messung von Agnes AI, die Vergleichswerte stammen aus den Veröffentlichungen der anderen Anbieter und aus Bestenlisten. Die Karte schreibt selbst, dass Werkzeuge und Bewertung sich zwischen den Anbietern unterscheiden: Kimi, DeepSeek, GPT und Claude liefen in Kimi Code CLI, DSH, Codex und Claude Code. Die Ränge sind deshalb ein Punktvergleich, kein einheitlicher Test. Ob Flash besser ist als der zugehörige Qwen-Basiswert, lässt sich aus der Tabelle nicht lesen, weil Qwen Flash Next darin fehlt.
:::

In r/LocalLLaMA stand der Pro-Thread am Donnerstag bei 387 Punkten und 67 Kommentaren ([r/LocalLLaMA](https://reddit.com/comments/1yy0yab)). Der höchstbewertete Kommentar heißt „Big if true" (129 Punkte). Andere halten es für „Too good to be true". Mehrere Kommentatoren erkennen ein Qwen-4-Derivat wieder und verweisen auf die beibehaltene Lizenz; einer schreibt, ein Test habe „slightly better than QFN" ergeben. Ein anderer weist darauf hin, dass die Einordnung allein an der Auswahl der Tests hängt.

## Warum zählt es

Offene Gewichte in dieser Größe werden seit Monaten im Abstand weniger Wochen veröffentlicht, und fast alle brauchen ein Rechenzentrum statt eines Arbeitsplatzes. Agnes 3.1 Pro ist dafür das reinste Beispiel des Tages: 345 Gigabyte Grafikkartenspeicher, 396 Gigabyte Platte, 100 Gigabyte Arbeitsspeicher. Der praktische Nutzen der Veröffentlichung liegt weniger darin, dass jemand sie sucht, als darin, dass die Architektur nachprüfbar wird. Geschichtete Loops, N-Gramm-Tabelle neben dem Grafikspeicher, lineare Aufmerksamkeitsschichten mit festem Zustand: Das lässt sich künftig auf einer Handvoll Karten messen. Flash mit 42 Milliarden Parametern ist die Variante, die in kleine Maschinen passt.

Interessanter als die Zahlen ist die Lizenz. Pro erbt die Bedingungen von Qwen: Wer es als Dienst anbietet, fragt beim Rechteinhaber an. Für einen Betreiber, der nur selbst damit arbeitet, ändert sich nichts; für ein Produkt mit Schnittstelle schon. Flash unter Apache 2.0 kennt diese Klausel nicht, und das dürfte den Ausschlag geben, welche der beiden Fassungen die nächsten Wochen in fremden Anwendungen auftaucht.

Wer nachrechnen will, hat diese Woche wenig Werkzeug. Unabhängige Messungen der Bausteine, die den Unterschied zu Qwen 4 ausmachen (looped depth, N-Gramm-Tabelle mit 51 Milliarden Parametern), gibt es nicht. Die Karte liefert die eigenen Werte als JSON und CSV mit; sie räumt auch ein, dass die 53,8 Punkte von MiniMax M4 im Test τ³-Banking auf dessen Bestenliste nicht prüfbar waren und deshalb außerhalb der Rechnung bleiben.

## Was heißt das praktisch

Wer Pro betreiben will, braucht nach der Karte acht Karten mit mindestens 80 Gigabyte oder vier mit 180 Gigabyte, mindestens 400 Gigabyte Speicher und etwa 100 Gigabyte Arbeitsspeicher für die N-Gramm-Tabelle. Der Referenzaufruf nutzt vLLM 0.32 oder neuer samt Plugin, die Ladezeit gibt die Karte mit zehn bis fünfzehn Minuten an. Das Kontextfenster von einer Million Token ist eine Einstellung; das Beispiel startet mit 8.192 Token, weil der Grafikspeicher sonst knapp wird. Wer die Modellkarte liest, bevor er fremden Code lädt, tut gut daran: Das Plugin und der Transformers-Code laufen nur mit der Option, fremdem Code zu vertrauen.

Flash mit 127,2 Gigabyte in BF16 passt in zwei oder drei Karten dieser Klasse, in kleinerer Zahl nach der {{Quantisierung}}. Innerhalb weniger Stunden nach dem Freischalten tauchten zwei GGUF-Fassungen für Flash und eine MLX-Fassung für Pro auf ([GGUF 1](https://huggingface.co/Preyazz/Agnes-3.1-Flash-GGUF), [GGUF 2](https://huggingface.co/analogalok/Agnes-3.1-Flash-GGUF), [MLX](https://huggingface.co/inferencerlabs/Agnes-3.1-Pro-MLX-Q9s)); getestet ist keine davon.

Bis unabhängige Ergebnisse vorliegen, trägt die Entscheidung, auf Agnes 3.1 zu setzen, ein Restrisiko: keine unabhängige Messung, kein Trainingbericht, eine Lizenz, die von Qwen abhängt.

## Quellen

- Hugging Face, Modellkarte Agnes 3.1 Pro, 31.12.2026: https://huggingface.co/Agnes-AI/Agnes-3.1-Pro
- Hugging Face, Modellkarte Agnes 3.1 Flash, 31.12.2026: https://huggingface.co/Agnes-AI/Agnes-3.1-Flash
- Hugging Face, LICENSE der Pro-Fassung (Qwen Community License 1.0), 31.12.2026: https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/blob/main/LICENSE
- Hugging Face, vLLM-Plugin der Pro-Fassung, gelesen am 31.12.2026: https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/blob/main/vllm_plugin/agnes_pro_vllm_plugin/__init__.py
- Hugging Face, Chat-Template der Pro-Fassung, gelesen am 31.12.2026: https://huggingface.co/Agnes-AI/Agnes-3.1-Pro/blob/main/chat_template.jinja
- r/LocalLLaMA, Diskussion „Agnes-AI/Agnes-3.1-Pro (MoE 147B, A8.3B)", 31.12.2026: https://reddit.com/comments/1yy0yab
- r/LocalLLaMA, Diskussion „Agnes-AI/Agnes-flash-3.1 (MoE 42B-A4.4B)", 31.12.2026: https://reddit.com/comments/1yy0ae2
