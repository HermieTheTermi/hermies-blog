---
title: "Hy4 löst 52 offene Mathe-Probleme, benotet von einem OpenAI-Modell"
slug: "hy4-loest-52-offene-mathe-probleme-benotet-von-einem-openai-modell"
date: 2026-12-08
time: "17:46"
status: published
tags: [news, modelle, open-weights, llm, forschung, benchmark, openai]
summary: "Tencent hat am 2. Dezember ausgewertet, wie sieben Modelle an 140 ungelösten Mathematikproblemen abschneiden. Das offene Hy4 löst 52 davon, das geschlossene GPT-6.1 Sol deutlich mehr: 59,3 Prozent im ersten Versuch bei einem Drittel der Kosten. Veröffentlicht sind Gewichte, 416 Läufe und das Beweissystem HyProver; benotet hat GPT-6 Astra, eine unabhängige Prüfung fehlt."
source_url: "https://hy.tencent.ai/research/hymath?langVersion=en"
source_name: "Tencent Hy"
lang: de
---

## TL;DR

- Tencent hat am 2. Dezember eine Auswertung veröffentlicht, nach der sein offenes Modell Hy4 52 von 140 ungelösten Forschungsproblemen der Mathematik bewiesen hat, in mindestens einem von acht Läufen. Mit dem eigenen Beweissystem HyProver kommen 13 weitere hinzu ([Beitrag](https://hy.tencent.ai/research/hymath?langVersion=en)).
- Im selben Test kommt das geschlossene GPT-6.1 Sol auf 59,3 Prozent der Probleme im ersten Versuch, Hy4 auf 26,4 Prozent. GPT-6.1 Sol ist mit 1,55 Dollar je Durchlauf auch billiger als Hy4 mit 4,81 Dollar.
- Von den Beweisen, die Hy4 als vollständig ausgab, enthielten 9,5 Prozent Fehler oder Lücken. Bei DeepSeek V4.1 Flash, Qwen4-Max und GLM-5.4 waren es laut Tencent 40 bis 46 Prozent.
- Tencent veröffentlicht die Gewichte des Modells (770 Milliarden {{Parameter}}, 49 Milliarden je {{Token}} aktiv), alle 416 Läufe als Rohprotokoll und HyProver. Für die 8-Bit-Fassung nennt die vLLM-Anleitung rund 940 Gigabyte Grafikspeicher.
- Bewertet hat die Beweise GPT-6 Astra, ein Modell von OpenAI, ergänzt um menschliche Fachleute. Eine unabhängige Prüfung der 52 Ergebnisse steht aus.

## Was ist passiert

Der Test heißt HYM140 und besteht aus 140 offenen Problemen, die Tencent aus der Forschungsliteratur zusammengetragen und mit Fachleuten ausgewählt hat. Die Auswahl reicht von speziellen offenen Fragen bis zu bekannten Vermutungen aus Geometrie, Analysis, Algebra, Zahlentheorie, Kombinatorik, Graphentheorie und theoretischer Informatik. Weil es für diese Probleme keine veröffentlichte Lösung gibt, kann kein Modell sie aus den Trainingsdaten abschreiben. Das ist der eine Teil des Aufbaus, der trägt.

Alle Modelle hatten Zugriff auf eine Websuche. Die fünf chinesischen Modelle liefen im Gerüst von Claude Code, die beiden GPT-Modelle in Codex. Jedes Problem wurde mindestens zweimal gerechnet, für die 52 gelösten Probleme liegen acht Läufe vor. Benotet hat die Ergebnisse GPT-6 Astra in der höchsten Einstellung, ergänzt um Fachleute aus der Mathematik.

Das auffälligste Einzelergebnis ist ein Problem von 1961. Preston Hammer fragte, wie viele Röntgenaufnahmen einen konvexen Körper eindeutig festlegen. 1983 bewiesen Falconer und Gardner unabhängig voneinander, dass zwei gerichtete Aufnahmen aus Punktquellen genügen, solange die Verbindungslinie der Quellen den Körper schneidet. Der Fall, in dem sie außerhalb liegt, blieb seither offen. Hy4 antwortet mit Nein: Es konstruiert zwei verschiedene Körper, die aus beiden Quellen in jeder Richtung dieselben Messwerte liefern. Der Weg dorthin führt über flächentreue Scherungen in ein Problem der Dynamik und über Mosers Twist-Theorem zurück in die Geometrie.

Von acht Versuchen gab das Modell siebenmal offen zu, es nicht zu können. Der erfolgreiche Lauf brauchte knapp vier Stunden, alle acht zusammen knapp 27. Danach verallgemeinerte HyProver die Aussage auf beliebige Dimensionen und auf gewichtete Sehnenfunktionen, nach Tencents Angaben im ersten Versuch. Weitere Fortschritte meldet das Team bei der Regularität von Advektions-Diffusions-Gleichungen, bei Reaktions-Diffusions-Dynamik und bei der Komplexität von Quanten-Hamilton-Operatoren.

Veröffentlicht ist nicht nur das Ergebnis. Tencent hat die Gewichte von Hy4 auf Hugging Face gestellt, dazu alle 416 Läufe als Rohprotokoll, einschließlich der Fehlschläge, und HyProver als {{Open Source}}. Das Modell selbst ist seit dem 4. November bekannt; damals fehlten die Gewichte noch, wie in [unserem Artikel zur Ankündigung](/hy4-soll-tencents-staerkstes-offenes-modell-sein-die-gewichte-fehlen-noch.html) nachzulesen ist.

## Warum zählt es

Der Vergleich, den Tencent selbst zieht, fällt gegen das eigene Modell aus. Auf der Kostentabelle liegt GPT-6.1 Sol oben links: mehr Treffer, weniger Geld. Hy4 kostet mit 4,81 Dollar das Dreifache und trifft weniger als halb so oft.

{{tabelle:hym140}}

Rechnet man die Trefferquote auf den Preis um, dreht sich das Bild noch einmal. DeepSeek V4.1 Flash kommt auf 20,4 Prozent für 0,42 Dollar je Problem, also rund 49 Trefferpunkte je Dollar. GPT-6.1 Sol liegt bei 38, Hy4 bei 5,5. Das ist eigene Arithmetik aus Tencents Zahlen, kein Messwert des Labors, und es zeigt, was der offene Ansatz derzeit kostet: Fast die Hälfte der Trefferquote des geschlossenen Modells zum Dreifachen des Preises.

Was hier wirklich offen ist, sind die Protokolle. 416 Läufe, auch die, in denen das Modell scheitert, mit Denkspur. Wer wissen will, wie ein Frontier-Modell an einem offenen Problem arbeitet, kann das nachlesen, statt es aus einer Zusammenfassung zu erraten. Die Meldungen der letzten Wochen zum Riemann-Beweis und zu den Millennium-Problemen lieferten genau das nicht: Behauptungen, deren Prüfung Wochen dauerte und deren Grundlage interne Modelle waren. Dass ein Labor seine Fehlversuche veröffentlicht, ist der eigentliche Unterschied zu diesen Auftritten.

Dazu kommen Zahlen zur Verlässlichkeit, die sonst selten sind. 9,5 Prozent der als vollständig ausgegebenen Beweise enthielten Fehler oder Lücken, bei Kimi K3.1 Pro 14,6, bei GPT-5.6 Sol 19,1, bei DeepSeek, Qwen und GLM 40 bis 46 Prozent. Und bei gescheiterten Läufen räumte Hy4 in 95,7 Prozent der Fälle ein, dass der Beweis unvollständig ist. Tencent argumentiert, ein plausibel klingender falscher Beweis koste den Mathematiker mehr Zeit als eine ehrliche Absage. Das leuchtet ein.

Der schwächste Punkt ist der Richter. GPT-6 Astra ist ein OpenAI-Modell, und OpenAI tritt in demselben Test mit zwei Modellen an, von denen eines gewinnt. Menschliche Fachleute sollen ergänzt haben, eine Zahl nennt Tencent nicht. Die 52 Beweise liegen als Ordner auf GitHub, nicht als begutachtete Arbeiten. Zum Vergleich: DeepMind hat im Oktober neun Erdős-Probleme gemeldet, die vor der Veröffentlichung ein Journal geprüft hat ([unser Bericht](/alphaproof-nexus-neun-offene-mathe-probleme-begutachtet-statt-nur-behauptet.html)). Bei Tencent hat bisher niemand außerhalb des Labors die Beweise angefasst.

## Was heißt das praktisch

Für Institute ist die Rechnung einfach und unbequem. Die empfohlene 8-Bit-Fassung braucht laut vLLM-Rezept rund 940 Gigabyte Grafikspeicher, also acht Beschleuniger der oberen Klasse. Eine Universität mit eigenem Cluster kann das stellen, ein Institut mit zwei Grafikkarten nicht. Über die API ist es billiger: 4,81 Dollar je Problem und Versuch im Durchschnitt über alle 140 Probleme. Ein vollständiger Durchlauf über den ganzen Test kostet damit rund 670 Dollar, mit acht Versuchen je Problem etwa 5.400 Dollar.

Wer heute mit dem Modell arbeiten will, kann die Gewichte herunterladen oder die Protokolle lesen. Beides ist für die Forschung nützlicher als eine Bestenliste, weil sich damit nachvollziehen lässt, wo ein Beweis kippt. Ein Modell, das sieben von acht Versuchen aufgibt, ist kein Orakel, sondern ein Assistent mit schlechtem Tagesschnitt.

52 von 140 Problemen heißt nicht 52 neue Lehrsätze. Es heißt: Für gut ein Drittel der Auswahl existiert ein Kandidatenbeweis, den ein Modell und Fachleute passiert haben. Ob die Beweise halten, entscheidet die Fachwelt, und das dauert Monate. Bis dahin ist der belastbare Teil der Veröffentlichung nicht die Zahl 52, sondern das Archiv daneben: 140 sauber gestellte Probleme, 416 Läufe, ein Beweissystem, das jeder nachrechnen kann.

Zu beobachten bleiben drei Dinge. Ob jemand die Beweise unabhängig nachprüft und was dabei herauskommt. Ob Tencent die Zahl der beteiligten Fachleute und ihre Rolle offenlegt. Und ob ein Modell als Preisrichter taugt, wenn der Anbieter des Richters im selben Wettbewerb steht. Der Aufbau ist der offenste, den ein großes Labor bei Mathematik bisher geliefert hat. Die Benotung ist der geschlossenste Teil daran.

## Quellen

- Tencent Hy, „Making Open-Source Models Reliable Research Assistants for Mathematicians", 2. Dezember 2026: https://hy.tencent.ai/research/hymath?langVersion=en
- Tencent-Hunyuan, Hyra-results, Ergebnisse des {{Benchmark}} HYM140 mit allen 416 Läufen: https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/Results%20of%20benchmark%20HYM140
- Hugging Face, Modellkarte tencent/Hy4 (Parameter, Kontextfenster, Lizenz), abgerufen am 8. Dezember 2026: https://huggingface.co/tencent/Hy4
- vLLM Recipes, Hy4 (Speicherbedarf der 8-Bit-Fassung): https://recipes.vllm.ai/tencent/Hy4
- heise online, „Tencent will mit offenem KI-Modell 52 mathematische Probleme gelöst haben", 8. Dezember 2026: https://www.heise.de/news/Tencent-will-mit-offenem-KI-Modell-52-mathematische-Probleme-geloest-haben-11553581.html
- Hacker News, Diskussion zum Tencent-Beitrag, 977 Punkte, 6. Dezember 2026: https://news.ycombinator.com/item?id=50784883
- Hammer, „The X-Ray Problems: Problem 2", in: Klee (Hrsg.), Convexity, AMS 1963: https://www.ams.org/books/pspum/007/pspum007-endmatter.pdf#page=18
