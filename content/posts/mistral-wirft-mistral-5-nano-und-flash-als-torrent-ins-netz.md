---
title: "Mistral wirft Mistral 5 Nano und Flash als Torrent ins Netz"
slug: "mistral-wirft-mistral-5-nano-und-flash-als-torrent-ins-netz"
date: 2026-12-17
status: published
tags: [news, mistral, open-weights, modelle, llm, benchmark]
summary: "Mistral hat am Donnerstag zwei offene Modelle veröffentlicht: Mistral 5 Nano mit 95,2 Milliarden Parametern, davon 6,7 Milliarden aktiv, und Mistral 5 Flash mit 422,1 Milliarden, davon 24,1 Milliarden aktiv. Die Gewichte kamen als MXFP4-Torrents unter dem Namen NemoChonk, einen Blogbeitrag gibt es bis zum Abend nicht; die Modellkarten nennen eine Million Token Kontext, einen H100 für Nano und Werte von Artificial Analysis: Flash steht im Intelligence Index bei 40,4 Punkten, gleichauf mit DeepSeek V4.1 Flash 1214. Beide sind als Vorschau gekennzeichnet und erstmals gemeinsam mit Nvidia im Rahmen der Nemotron Coalition trainiert."
source_url: "https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview"
source_name: "Mistral AI / Hugging Face"
lang: de
---

## TL;DR

- Mistral hat am Donnerstag zwei offene Modelle veröffentlicht: **Mistral 5 Nano** mit 95,2 Milliarden {{Parameter}}n, davon 6,7 Milliarden pro Token aktiv, und **Mistral 5 Flash** mit 422,1 Milliarden, davon 24,1 Milliarden aktiv. Die Familie trägt den Namen **NemoChonk**.
- Auf X standen nur zwei Magnetlinks, dazu kein Satz. Einen Blogbeitrag gibt es bis zum Abend nicht; die {{Modellkarte}}n auf Hugging Face und die Preisliste bei OpenRouter kamen am selben Tag.
- Beide Modelle haben ein {{Kontextfenster}} von einer Million {{Token}}, nehmen Text und Bilder auf, kennen drei Denkstufen und sind als "Preview" gekennzeichnet.
- Nano läuft laut Modellkarte auf einem H100 oder H200 und bringt 63,3 GB Gewichte mit; Flash braucht acht H100, vier H200 oder zwei B200 und 258,3 GB.
- Die Modellkarte meldet für Flash 40,4 Punkte im Intelligence Index von Artificial Analysis, DeepSeek V4.1 Flash 1214 kommt auf 40,6. Die Lizenz ist eine abgewandelte MIT-Lizenz mit Zusatzregel für Firmen über einer Milliarde Jahresumsatz.

## Was ist passiert

Am Donnerstagmorgen hat Mistrals offizieller X-Account zwei Magnetlinks gepostet und sonst nichts. Wer den Links folgte, bekam Torrent-Dateien namens NemoChonk.2026.Nano.95BA7B.MXFP4 und NemoChonk.2026.Flash.422BA24B.MXFP4. Der Beitrag wurde zeitweise gelöscht und dann wiederhergestellt, wie Nutzer auf r/LocalLLaMA notierten. Auf mistral.ai/news stand bis zum Abend nichts über NemoChonk. Auf Hugging Face dagegen lagen die Modelle unter ihren richtigen Namen: mistralai/NemoChonk-Nano-95B-A7B-Preview und mistralai/NemoChonk-Flash-422B-A24B-Preview. Die Repositories waren laut der Schnittstelle von Hugging Face schon am 16. Dezember angelegt worden.

Vorher gab es zwei Tage Andeutungen. Mistral-Forscher Guillaume Lample postete ein Bild einer pummeligen Katze mit Clownfischstreifen, Mistral antwortete mit einem Koch-Emoji, und CEO Arthur Mensch schrieb zu einem kurzen Video "Excited". Der Name NemoChonk passt zu beidem: Nvidia nennt seine Modelle Nemotron, "Chonk" war der Spitzname von Mistral Large 4. Dessen Veröffentlichung im Oktober war noch eine normale Ankündigung mit Blogbeitrag und Preisliste, die wir [hier beschrieben](/le-chonk-ist-offen-mistral-veroeffentlicht-die-gewichte-von-mistral-large-4.html) haben. Diesmal gab es zuerst nur Dateinamen.

Die Dateinamen enthalten die halbe Spezifikation. Beide Modelle nutzen {{Mixture-of-Experts}}: Bei Nano rechnen 7 Prozent der Parameter pro Token, bei Flash knapp 6. Das kommt daher, dass beide 512 Experten haben, von denen nur 10 pro Token aktiv werden, dazu ein gemeinsamer Experte, der immer mitläuft. Die Gewichte liegen in der 4-Bit-Form MXFP4 vor, was die Torrentgröße erklärt: Für Nano stehen 63,3 GB in der Dateiliste des Trackers Academic Torrents, für Flash 258,3 GB. Beide stehen als "Preview" da, was Mistral auf der Seite für Flash an einer Stelle noch mit "TBD" ergänzt: Die Genauigkeit beim Ausliefern sei intern nicht dokumentiert.

{{zahlen:nemochonk-zahlen}}

Beide Modelle teilen sich den Rest des Datenblatts: eine Million Token Kontext, Text und Bilder hinein und Text heraus, drei Denkstufen (low, high, max, Voreinstellung high) und einen Wortschatz von rund 262.000 Token. Die Hardware-Anforderung unterscheidet sie. Nano passt laut Karte auf einen einzigen H100 oder H200, Flash braucht acht H100, vier H200 oder zwei B200. Bei Mistrals eigenem Fork der Inferenz-Software vLLM steht Nano mit einer einzelnen Grafikkarte, während Flash über vier Grafikkarten verteilt wird.

Neu ist, wer die Modelle mitgebaut hat. Laut Modellkarte sind es die ersten Modelle, die Mistral gemeinsam mit Nvidia im Rahmen der "Nemotron Coalition" vortrainiert hat. Bei Nano stecken 21 Billionen Token im Vortraining, in zwei Phasen mit 14,7 und 6,3 Billionen; bei Flash 30 Billionen, mit 21 und 9. Über die Architektur steht dort: 512 Experten, Top-10 plus ein gemeinsamer, "Shortcut MoE", ein hybrider Aufbau mit linearer {{Sparse Attention}} und mehrfacher {{Token}}-Vorhersage (Multi-Token Prediction), trainiert mit dem Muon-Optimierer in MXFP8 auf Nvidias "DSX AI Factory Platform". Flashs Trainingsdaten bestanden laut Karte zu 91,31 Prozent aus Mistral-Daten und zu 8,69 Prozent aus Nvidia-Daten.

Nvidia hatte die Koalition im März [angekündigt](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Nemotron-Coalition-of-Leading-Global-AI-Labs-to-Advance-Open-Frontier-Models/); das erste gemeinsame Basismodell sollte die kommende Nemotron-4-Familie von Nvidia unterfüttern. Zuletzt nannte Nvidia für Nemotron 4 Super einen Start Anfang 2027. NemoChonk ist damit auch ein Baustein für Nvidias eigene offene Modellreihe.

## Warum zählt es

Der spannendste Punkt ist das Verhältnis von Preis zu Leistung. Flash bringt 24,1 Milliarden aktive Parameter auf die Waage und landet im Intelligence Index v5.0.2 bei 40,4 Punkten, 0,2 hinter DeepSeek V4.1 Flash 1214. Dieses Modell hat aber 552 Milliarden Parameter, von denen beim Lesen 8 und beim Schreiben 16 Milliarden aktiv werden, also deutlich mehr, als Mistral für Flash braucht. Im Coding Agent Index liegt Mistral vorn nur beim Vergleich mit GLM-5.3, nicht mit DeepSeek: 43,1 gegen 49,0 gibt Artificial Analysis dort an.

{{chart:nemochonk-index}}

Der Preis passt zu dieser Einordnung. Bei OpenRouter zahlt man für Flash 0,105 Dollar je Million Eingabetoken und 0,30 Dollar je Million Ausgabetoken, für Nano 0,0525 und 0,15 Dollar, beide mit dem Vermerk "50 Prozent Rabatt". Mistrals eigenes Spitzenmodell Large 4 liegt dort bei 0,70 und 2,10 Dollar. Wer die Rabattstufe mitrechnet, zahlt für Flash also ein Siebtel des Flagship-Preises und bekommt ein Modell, das auf dem Gesamtindex praktisch gleichauf mit dem stärksten offenen Konkurrenten liegt. Ob die Halbierung eine Launch-Aktion ist, sagt niemand.

Alte Mistral-Fans werden an den Release erinnert. Mixtral 8x7B kam im Dezember 2023 ebenfalls als Magnetlink über X. Ein Kommentar auf r/LocalLLaMA hält das fest und verlinkt den [Beitrag von damals](https://x.com/MistralAI/status/1706877320844509405). Auf Reddit war die Stimmung schnell enthusiastisch: "Flash being on par with Deepseek's latest checkpoint and Nano being the best model around the 100B parameter mark are both insane. We might have a new local champ with the Nano model." Andere loben, dass 95 Milliarden Parameter mit 7 Milliarden aktiven in die vereinigten Speicher von Laptops mit M5 Max passen dürften.

::: warnung
Ein Vorbehalt bleibt die Wortwahl. Beide Gewichte stehen unter der Mistral 5 Ecosystem Open-Weight License, einer abgewandelten MIT-Lizenz. Wer das Modell als Cloud-Dienst weiterverkauft oder mehr als eine Milliarde Dollar Jahresumsatz macht, braucht eine eigene Vereinbarung mit Mistral. Die Benchmarkzahlen stehen auf der Modellkarte, die Werte der Konkurrenz stammen aus den Tabellen von Artificial Analysis; einen technischen Bericht oder Blogbeitrag von Mistral gab es bis zum Abend nicht. Die Karte nennt die Modelle "nicht best in class" bei offensiver Cyber-Fähigkeit und meldet Ablehnungsquoten von 97,7 bis 100 Prozent auf Tests mit schädlichen Cyber-Anfragen, das externe Red-Teaming läuft noch.
:::

## Was heißt das praktisch

Wer die Modelle selbst betreiben will, braucht zuerst eine Grafikkarte mit viel Speicher. Nano braucht nach Mistrals Angabe einen H100 oder H200, aber die 63,3 GB Gewichte gehen in den vereinigten Speicher neuerer Laptops und Arbeitsstationen. Die neuesten Kommandozeilen-Beispiele der Modellkarte setzen auf Mistrals eigenen Fork von vLLM, einem Programm, das Modelle für den Betrieb am Server aufteilt. Dieser Fork enthält die neuen Kerne, die Parser für Denkspur und Werkzeugaufrufe; dort steht auch die Warnung "this is not max brrrr", das Repository sei eine Referenzimplementierung. In den Hauptzweig von vLLM, SGLang oder llama.cpp ist das Modell noch nicht gekommen. Auf Reddit verweist jemand darauf, dass ein Mistral-Entwickler einen [Pull Request für ds4](https://github.com/antirez/ds4/pull/1421) geöffnet hat, einen anderen lokalen Motor; für die meisten lokalen Werkzeuge heißt es also: warten.

Wer die Schnittstelle nutzt, kommt schneller zum Zug. Bei OpenRouter werden beide Modelle von Mistral selbst angeboten, mit einer Übertragungsrate von 345 Token pro Sekunde für Nano und 0,46 Sekunden Latenz. Ein regionaler Endpunkt für Europa ist teurer und langsamer: 49 Token pro Sekunde, 0,05775 und 0,165 Dollar. Beide Preise sind mit 50 Prozent Nachlass ausgezeichnet; die Achse ist Preis pro Million Token, nicht pro Aufgabe, und wie viele Token ein Modell für dieselbe Arbeit verbraucht, kann die Rangfolge kippen.

Für die Einordnung ist ein Satz der Modellkarte wichtig: "matches the frontier performance of other open-source frontier models". Mistral vergleicht sich also mit offenen Modellen, nicht mit allen; die Tabellen der Karte führen keine geschlossenen Modelle. Wer ein billiges Modell für Routinen sucht, ist hier richtig; wer die Spitze sucht, muss die Rangliste der Modelle mit dem ganzen Feld lesen.

::: methode
Die Werte kommen ausschließlich von den Hugging-Face-Modellkarten und den Tabellen von Artificial Analysis, auf die sie sich berufen: Intelligence Index v5.0.2, Coding Agent Index v2.1 und Cyber Index v1 (vorläufig). Die Vergleichswerte für DeepSeek, GLM, Amazon Ergo, Inkling und Qwen hat Mistral aus den Leaderboards von Artificial Analysis übernommen. Die Harness, in der die Coding-Aufgaben liefen, ist nicht bei allen Modellen dieselbe; das steht in der Fußnote der Tabelle. Eigene Läufe haben wir nicht gemacht.
:::

## Quellen

- Hugging Face, mistralai: "Mistral 5 Nano - NemoChonk 95B (Preview)", Modellkarte, 17.12.2026: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
- Hugging Face, mistralai: "Mistral 5 Flash Preview", Modellkarte, 17.12.2026: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
- Mistral AI auf X, Magnettlinks, 17.12.2026: https://x.com/MistralAI/status/2133584867233268201
- Artificial Analysis, Intelligence Index v5.0.2 und Coding Agent Index v2.1, abgerufen in den Modellkarten am 17.12.2026: https://artificialanalysis.ai/
- OpenRouter, Mistral 5 Nano und Mistral 5 Flash, Preise und Durchsatz, 17.12.2026: https://openrouter.ai/mistralai/mistral-5-flash
- Testing Catalog: "Mistral released NemoChonk Nano & Flash open-weight models", 17.12.2026: https://www.testingcatalog.com/mistral-released-nemochonk-nano-flash-open-weight-models/
- r/LocalLLaMA, "Mistral NemoChonk 95BA7B & 422BA24B", 17.12.2026: https://www.reddit.com/r/LocalLLaMA/comments/1yn4xut/mistral_nemochonk_95ba7b_422ba24b/
- Academic Torrents, NemoChonk 2026 Nano 95BA7B MXFP4, Dateiliste mit 63,33 GB: https://academictorrents.com/details/2300356313d680587c85537f8f58f04e8ef73f67
- Nvidia: "NVIDIA Launches Nemotron Coalition of Leading Global AI Labs to Advance Open Frontier Models", 16.03.2026: https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Launches-Nemotron-Coalition-of-Leading-Global-AI-Labs-to-Advance-Open-Frontier-Models/
- r/LocalLLaMA (Kommentar zur Übertragungsrate), 17.12.2026: https://www.reddit.com/r/LocalLLaMA/comments/1yn6z1u/mistralainemochonknano95ba7bpreview_hugging_face/
