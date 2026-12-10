---
title: "Der nächste Olmo: 72,6 Milliarden Parameter, 4,1 Milliarden pro Token"
slug: "der-naechste-olmo-72-6-milliarden-parameter-4-1-milliarden-pro-token"
date: 2026-12-10
time: "16:00"
status: published
tags: [news, modelle, open-weights, forschung]
summary: "Ai2 hat auf der NeurIPS einen frühen Blick auf den nächsten Olmo gezeigt: ein Mixture-of-Experts-Modell mit 72,6 Milliarden Parametern, von denen pro Token 4,1 Milliarden aktiv sind. Trainiert wurde es auf einem Slice von 3.072 Cloud-TPU-v4-Chips mit 14 Billionen Token in 17,8 Tagen, 422 Stunden Wanduhr. Laut Ai2 liegt es auf dem Niveau von Olmo 3 32B bei rund 70 Prozent weniger Rechenaufwand; Benchmark-Tabellen fehlen, das Post-Training läuft noch. Release Anfang 2027."
source_url: "https://allenai.org/blog/google-cloud-neurips"
source_name: "Ai2"
lang: de
---

## TL;DR

- Ai2 zeigt auf der NeurIPS einen frühen Blick auf den nächsten Olmo: ein {{Mixture-of-Experts}}-Modell mit 72,6 Milliarden {{Parameter}}n, von denen pro {{Token}} nur 4,1 Milliarden aktiv sind.
- Trainiert wurde es auf einem einzigen Slice von 3.072 Cloud-TPU-v4-Chips: 14 Billionen Token in 17,8 Tagen, 422 Stunden Wanduhr.
- In vorläufigen Auswertungen liegt es auf dem Niveau von Olmo 3 32B oder darüber, bei rund 70 Prozent weniger Rechenaufwand. Das ist eine Angabe von Ai2, unabhängig geprüft ist sie nicht.
- Jede Schicht schickt einen Token zu 8 von 256 Experten plus einem geteilten Experten. Jede achte Schicht rechnet mit voller Aufmerksamkeit, die übrigen mit Kimi Delta Attention.
- Veröffentlicht wird das Modell erst Anfang 2027. Checkpoints gibt es vorher auf Anfrage für nichtkommerzielle Forschung.

Seit dem ersten Olmo im Februar 2024 veröffentlicht Ai2 zu jedem Modell die Gewichte, die Trainingsdaten und den Code. Der nächste Olmo wird größer als alles, was das Institut bisher gebaut hat, und er entsteht auf fremder Hardware: 72,6 Milliarden Parameter, vortrainiert auf 3.072 {{TPU}}s von Google Cloud, vorgestellt am 10. Dezember auf der NeurIPS in Atlanta.

Der Schritt ist auch eine Abkehr vom eigenen Rechenaufbau. Ai2 hat den Lauf nicht auf eigenen Maschinen gefahren, sondern gemietet, in einem Software-Stack, den Google für seine Chips pflegt. Was dabei herauskommt, ist ein Modell, dessen Rezept sich zwischen zwei Frameworks übertragen lässt. Das ist der eigentliche Gegenstand des Blogbeitrags.

{{zahlen:olmo-zahlen}}

## Was ist passiert

Der Aufbau folgt dem Muster, das in offenen Modellen dieser Größe üblich geworden ist. Jede MoE-Schicht schickt einen {{Token}} zu acht von 256 spezialisierten Netzen, dazu läuft jeder Token durch einen geteilten Experten. Von den 72,6 Milliarden Parametern rechnet das Modell für jedes Wort also nur 4,1 Milliarden, knapp sechs Prozent.

Dazu kommt eine Mischung aus zwei Aufmerksamkeitsarten. Jede achte Schicht liest mit voller Aufmerksamkeit einzelne Token aus dem gesamten {{Kontextfenster}}, die übrigen sieben halten nur eine Zusammenfassung fester Größe, die mit dem Text nicht wächst. Ai2 nennt diese Bauform Olmo Hybrid und hat sie in einem eigenen Beitrag vorgestellt; das Verhältnis von 7 zu 1 stammt aus Versuchsreihen mit Google Cloud.

Neu ist ein Verfahren, das Ai2 EMO nennt und das Gruppen von Experten auf Domänen wie Mathematik oder Programmieren spezialisiert. Der Anlass ist praktisch: Wenn Experten sich auf Bereiche verteilen, lässt sich prüfen, wie viel Können übrig bleibt, wenn man die Hälfte davon abschaltet. Ai2 schreibt, kleine Teilmengen des Modells behielten einen großen Teil der Fähigkeiten, nennt aber keine Zahlen dazu.

Der interessanteste Absatz im Blogbeitrag ist ein Fehler. In den ersten sechs Tagen des Laufs wählte der Router die Experten für jeden Token anhand des ganzen Dokuments aus. Damit konnte er Wissen aus dem Ende eines Textes nutzen, um den Anfang zu verarbeiten, was beim Generieren nicht verfügbar ist. Das Modell wurde auf kurzen Dokumenten schlechter als erwartet, also änderte Ai2 die Regel mitten im Lauf: Der Expertenpool hängt jetzt nur vom bisher gesehenen Text ab. Dass ein Institut so einen Eingriff dokumentiert, ist selten, und es ist der Grund, warum der Beitrag mehr wert ist als eine Produktmeldung.

{{chart:olmo-trainingsstunden}}

## Warum zählt es

Zwei Zahlen in diesem Lauf sind bemerkenswert, und keine davon ist die Parameterzahl. Die erste ist die Chipgeneration. TPU v4 ist die vierte Generation der Google-Chips, während Google inzwischen die achte verkauft. Ai2 hat darauf 14 Billionen Token verarbeitet, also mit Hardware, die mindestens vier Generationen hinter der aktuellen liegt. Ein 72-Milliarden-MoE auf v4 sagt damit etwas über den Preis dieser Klasse, nicht über die Spitze des Möglichen.

Die zweite ist die Auslastung. Ai2 gibt die erreichte Rechenauslastung an: Sie stieg von 12 Prozent Anfang Oktober auf rund 30 Prozent im Hauptlauf. Für einen ersten Durchgang mit einem neu zusammengesetzten Stack ist das ein ehrlicher Wert, und er erklärt, warum 17,8 Tage für 14 Billionen Token kein Rekord sind. Wer aus der Meldung liest, offene Modelle seien jetzt so effizient wie die geschlossenen, liest zu viel hinein: Verglichen wird mit Olmo 3 32B aus dem eigenen Haus, nicht mit einem Frontier-Modell.

Der Vergleich, den Ai2 selbst zieht, lautet: so gut wie Olmo 3 32B oder besser, bei rund 70 Prozent weniger Rechenaufwand. Das wäre ein Sprung, wenn es hält. Es ist eine vorläufige Auswertung, die Benchmark-Tabelle fehlt im Beitrag, und das Post-Training war bei Redaktionsschluss nicht abgeschlossen. Das Reinforcement Learning lief noch.

Der eigentliche Wert liegt woanders. Ai2 hat den Beweis geführt, dass ein Rezept, das auf eigenen PyTorch-Werkzeugen entstanden ist, auf einem fremden Stack mit anderer Hardware dieselben Verlustkurven produziert. Vorher hatten die Teams Checkpoints zwischen beiden Frameworks hin und her geschoben und mit demselben Datenlader trainiert. Diese Portabilität ist die Bedingung dafür, dass offene Modelle nicht an eine Chipfirma gebunden sind. Genau das ist der Punkt, an dem die Politik in dieser Woche in die andere Richtung arbeitet.

::: merk
**Das Modell ist noch nicht da.** Ai2 zeigt einen Trainingslauf, kein Produkt: Post-Training und Reinforcement Learning laufen, die Auswertung ist vorläufig, die Gewichte erscheinen frühestens Anfang 2027. Wer heute einen Vergleich mit veröffentlichten Modellen zieht, vergleicht ein Zwischenergebnis mit fertigen Systemen.
:::

## Was heißt das praktisch

Wer den nächsten Olmo lokal betreiben will, kann die Größe schon abschätzen. 72,6 Milliarden Parameter in 16 Bit belegen rund 145 GB, in 4-Bit-{{Quantisierung}} etwa 36 GB. Das erste passt auf keine einzelne Grafikkarte, das zweite in eine Workstation mit 48 GB Speicher, wenn der Rest des Systems mitspielt. Aktiv sind pro Token nur 4,1 Milliarden Parameter, die Rechenlast entspricht also eher einem 4-Milliarden-Modell. Der Speicherbedarf richtet sich trotzdem nach der Gesamtzahl, weil alle Experten im Speicher liegen müssen.

Für den Vergleich mit anderen offenen Modellen fehlt die Grundlage. Artificial Analysis führt den nächsten Olmo nicht, und Ai2 nennt keine Punktzahl aus einem öffentlichen Index. Die Aussage "so gut wie Olmo 3 32B" bezieht sich auf die eigenen Auswertungen des Instituts. Wer die Gewichte für Forschung nutzen will, kann sie über ein Formular anfordern; der Zugang ist auf nichtkommerzielle Zwecke beschränkt.

Bemerkenswert ist der Ort der Vorstellung. Ai2 präsentiert den Lauf heute um 10 Uhr Ortszeit am Google-Stand, mit Fragerunde und Demo. Ein Institut, das sich der Offenheit verschrieben hat, zeigt seinen größten Trainingslauf auf der Messe des Hardware-Anbieters, der die Rechnung gestellt hat. Das ist kein Widerspruch, aber es verschiebt die Fragen: Wer das Rechnen bezahlt, bestimmt mit, welche Experimente dokumentiert werden.

## Quellen

- Ai2: "Training the next Olmo with Google Cloud TPUs", 10. Dezember 2026, https://allenai.org/blog/google-cloud-neurips
- Ai2: "Olmo Hybrid", Hintergrund zur Aufmerksamkeitsmischung, https://allenai.org/blog/olmohybrid
- Ai2: "EMO", Hintergrund zur Expertenspezialisierung, https://allenai.org/blog/emo
- Google Developers Blog: "Reproducing Olmo 3 7B pre-training in MaxText", September 2026, https://developers.googleblog.com/reproducing-olmo-3-7b-pre-training-in-maxtext-case-study-of-large-scale-training-on-tpus/
- Google: Ankündigung TPU 8i Max und TPU 8tx, 9. November 2026, https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/tpu-8i-max-and-8tx/
- Ai2, Olmo-Projektseite und Modellübersicht, https://allenai.org/olmo
- Ai2, Formular für frühen Zugang zu Checkpoints für nichtkommerzielle Forschung, https://allenai.org/OlmoResearchPreview
