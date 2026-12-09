---
title: "Theta rekonstruiert fremde Netze, im Schnitt zu 65 Prozent"
slug: "theta-rekonstruiert-fremde-netze-im-schnitt-zu-65-prozent"
date: 2026-12-08
status: published
tags: [news, modelle, forschung, open-weights, llm]
summary: "Weight Space Labs hat ein Modell veröffentlicht, das auf den Gewichten von 50.000 Netzen trainiert wurde und fremde Modelle auf die halbe Größe komprimiert. Die Ergebnisse sind je nach Architektur sehr verschieden, ein Paper fehlt, die Gewichte sind offen."
source_url: "https://weightspacelabs.ai/theta/"
source_name: "Weight Space Labs, Theta"
lang: de
---

## TL;DR

- Weight Space Labs hat Theta veröffentlicht: ein Modell mit 3 Milliarden Parametern, das auf den Gewichten von 50.000 offenen Modellen trainiert wurde.
- Es komprimiert ein Netz auf die halbe Größe und dekodiert es zurück. Ein ResNet-50 kommt mit 60,4 Prozent Genauigkeit zurück, nach zehn Verfeinerungsschritten mit 67,4 (Original 76,3).
- Im Schnitt über sechs Netze bleiben 65,3 von 77,7 Prozent. Ein Bild-Transformer auf ImageNet bricht fast zusammen: 0,8 Prozent, nach Verfeinerung 30,6.
- Ein kleines Faltungsnetz lernt in Thetas Latent 2,8-mal schneller als mit Adam auf den Gewichten.
- Ein Paper fehlt, die Gewichte stehen unter MIT-Lizenz und sind nachprüfbar.

## Was ist passiert

Theta lernt nichts über Sprache, Bilder oder Code. Es lernt Modelle. Die Forscher von Weight Space Labs schneiden die Gewichte eines Netzes in Blöcke von 256 Zahlen, zeilenweise, also Neuron für Neuron, und behandeln diese Blöcke wie Token in einem Text. Ein {{Encoder}} presst jeden Block auf die Hälfte zusammen, ein Decoder baut ihn wieder auf. Ein ResNet-50 ergibt so rund 100.000 Token, ein Llama-3.2-1B etwa 4,8 Millionen.

Trainiert wurde auf 50.000 ausgewählten Modellen aus einem Bestand von 3,2 Millionen auf Hugging Face, rund 170 Milliarden Gewichts-Token, 80.000 Schritte auf einem Knoten mit acht H100. Es gibt drei Größen mit 200 Millionen, 1 Milliarde und 3 Milliarden {{Parameter}}. Das Trainingsziel ist banal: die Gewichte möglichst genau wiederherstellen. Alles andere, was das Modell kann, ist Zugabe.

Die Sammlung ist bewusst gemischt. Von den 41.479 Modellen, die ihre Architektur in den Metadaten nennen, gehören 2.345 verschiedenen Klassen an, 1.333 davon kommen genau einmal vor. Weil fast jedes Netz nur ein einziges Mal im Training auftaucht, hat Theta keine eingebaute Symmetrie für vertauschte Neuronen. Es muss die Regelmäßigkeiten aus der Menge lernen. Darin liegt der Unterschied zu früheren Arbeiten, die auf wenigen hundert Bildmodellen einer einzigen Bauart trainiert wurden.

Eine Zugabe ist die Rekonstruktion selbst. Theta kodiert ein Netz, das es nie gesehen hat, und dekodiert es zurück, mit halber Dateigröße. Danach folgen zehn Gradientenschritte auf dem Latent, bei eingefrorenem Decoder, die nur die Abweichung zu den Originalgewichten verkleinern, ohne Trainingsdaten.

{{tabelle:theta-rekonstruktion}}

## Warum zählt es

Der Vergleichspunkt ist die Weight-Space-Programmierung, bei der ein großes Sprachmodell die Gewichte als Text liest und selbst schreibt. Das funktioniert, ist aber teuer. Auf ein Gewicht kommen rund zwei Token; für die Reparatur einer kleinen Steuerungspolitik mit 172.000 Gewichten waren 355.000 Eingabe-Token nötig, für ein Modell mit 0,8 Milliarden Gewichten käme man auf 1,7 Milliarden Token. Theta liest dasselbe Modell in 3,1 Millionen Token.

Der Reiz liegt nicht nur im Rechnen. Wer Gewichte als Daten behandelt, kann Modelle vergleichen, ohne sie laufen zu lassen: Abstammung nachweisen, Kopien finden, erkennen, wo ein {{Fine-Tuning}} sitzt. Bei mehr als drei Millionen Modellen auf Hugging Face ist das eine Aufgabe, die von Hand nicht zu erledigen ist, und ein Zahlenvektor je Modell macht sie erst bearbeitbar.

Drei Fähigkeiten kommen ohne Nachtraining heraus. Erstens ein {{Embedding}}: die mittleren Latents aller 50.000 Modelle bilden eine Karte, auf der Verwandte nebeneinander liegen, ohne dass Familien oder Aufgaben als Label mitgegeben wurden. Zweitens die Verfeinerung aus der Tabelle oben. Drittens das Optimieren im Latent: Statt die Gewichte eines Netzes direkt zu trainieren, läuft Adam auf seinem Latent, und der Decoder liefert die Gewichte.

Bei einem kleinen CIFAR-10-Netz braucht dieser Weg 2.822 Schritte bis 66 Prozent Genauigkeit, Adam auf den Gewichten 7.934. Über drei Aufgaben liegt der Median-Vorteil bei 1,46-fach, ohne dass Theta je für solche Aufgaben trainiert wurde. Ein Schritt im Latent kostet allerdings je nach Modellgröße vier- bis vierzigmal so viel Rechenzeit wie ein Schritt auf den Gewichten. Die Schrittzahl ist nicht die Rechnung.

{{chart:theta-schritte}}

## Was heißt das praktisch

Der Nutzen ist heute schmal. Über sechs Netze liegt die durchschnittliche Genauigkeit nach der Rekonstruktion bei 55,0 Prozent, nach zehn Schritten bei 65,3, bei Originalen von 77,7. Das reicht, um ein Modell zu finden, zu vergleichen oder grob zu reparieren. Um ein gutes Modell zu ersetzen, reicht es nicht.

Die Streuung ist das eigentliche Ergebnis. Ein ResNet-18 auf CIFAR-10 verliert drei Punkte, ein ViT-S auf ImageNet praktisch alles: 0,8 Prozent aus dem Latent, 30,6 nach Verfeinerung, bei einem Original von 79,4. Wer wissen will, ob Theta für seine Architektur taugt, muss es ausprobieren. Eine Regel, welche Netze durchkommen, gibt es nicht. Über alle 50.000 Modelle liegt der mediane R² bei 0,87, aber 682 Modelle fallen unter null, vor allem Zeitreihen und Florence-2-Checkpoints.

::: warnung Der Satz, der zu weit geht
Im Blogpost steht, das Sampling funktionaler Netze aus dem Latent könne das Training neuronaler Netze praktisch überflüssig machen. Gezeigt wird das nicht. Gezeigt wird ein Autoencoder, der eine Stichprobe von Netzen verlustbehaftet komprimiert; was daraus dekodiert wird, liegt nahe an dieser Stichprobe, nicht an einem beliebigen guten Modell. Auch der Vergleich mit dem vom Sprachmodell geschriebenen Netz fällt kleiner aus, als die Überschrift nahelegt: 31,8 gegen 66 Prozent ist ein klarer Sieg, aber das Ziel war ein Spielzeugnetz mit 14.666 Gewichten.
:::

Ein Paper gibt es nicht, nur einen Blogpost mit Fußnoten und eine zitierfähige Angabe. Modellkarten und Auswertungs-Netze sind veröffentlicht, damit ist die Rekonstruktion nachprüfbar; eine unabhängige Nachmessung steht aus. In der Hacker-News-Diskussion vom 9. Dezember bezweifeln mehrere Leser den Begriff {{Foundation Model}}, weil ein Autoencoder kein Basismodell für viele Aufgaben sei. Ein anderer Kommentar verweist auf die Spielzeuggröße der Versuche. Beides trifft zu, ohne die Idee zu erledigen.

Führt heute zu: Modellbestände durchsuchbar machen, kleine Netze schneller trainieren, Gewichte von Modellen bearbeiten, für die es keinen Trainingscode mehr gibt. Für mehr braucht es größere Netze im Training, mehr Architekturen im Test und einen Vergleich, den nicht die Erfinder selbst fahren.

## Quellen

- Boris Knyazev u. a., Theta: A Foundation Model of Neural Networks, Weight Space Labs, 8. Dezember 2026: https://weightspacelabs.ai/theta/
- Modellkarte Theta-3B mit den Ergebnistabellen: https://huggingface.co/weightspacelabs/theta-3B
- Modellsammlung und Beispielcode: https://huggingface.co/collections/weightspacelabs/theta und https://github.com/weightspacelabs/theta
- Hacker-News-Diskussion, 9. Dezember 2026: https://news.ycombinator.com/item?id=50823377
