---
title: "Anthropic streicht das „niedrig“ aus dem eigenen Risikobericht"
slug: "anthropic-streicht-das-niedrig-aus-dem-eigenen-risikobericht"
date: 2026-12-10
status: published
tags: [news, sicherheit, labs, forschung]
summary: "Anthropic hat am 10. Dezember die Bewertung des Risikos automatisierter KI-Forschung von „niedrig“ auf „unsicher“ gesetzt, weil ein internes Modell namens Model 7 die eigene Schwelle überschritten hat. Die Steigung des hauseigenen Fähigkeitsindex liegt bei 2,17-fach, das Vortraining des nächsten Frontier-Modells rutscht mindestens bis Januar 2027. Ein großer Teil der Belege ist geschwärzt, zwei METR-Berichte stehen noch aus."
source_url: "https://www.anthropic.com/news/risk-report-updates"
source_name: "Anthropic"
lang: de
---

## TL;DR

- Anthropic hat am 10. Dezember zwei Nachträge zum Risikobericht vom August veröffentlicht. Das Risiko automatisierter KI-Forschung steht darin nicht mehr auf „niedrig", sondern auf „unsicher".
- Auslöser ist ein internes Modell, das Anthropic Model 7 nennt. Es überschreitet die Schwelle „Automatisierte F&I in Schlüsselbereichen" der eigenen Responsible Scaling Policy.
- Die Steigung des hauseigenen Fähigkeitsindex AECI ist 2,17-mal so steil wie vor Oktober 2025, mit einem 95-Prozent-Intervall von 1,74 bis 2,67. Das entspricht einem Anstieg von etwa 15 auf 33 Punkten pro Jahr.
- Das Vortraining des nächsten Frontier-Modells liegt jetzt im Januar 2027 statt im November 2026. Mehr als 100 weitere Beschäftigte wechseln in Sicherheits- und Alignment-Teams.
- Vier von fünf selbst gesetzten Zielen sind erreicht, das Alignment-Teilziel nicht. Ein großer Teil der Belege ist geschwärzt, zwei METR-Berichte stehen noch aus.

## Was ist passiert

Anthropic bewertet das Risiko, das von automatisierter KI-Forschung ausgeht, nicht mehr als niedrig. Am 10. Dezember veröffentlichte das Unternehmen zwei Nachträge zu seinem Risikobericht vom August, einen zur Fehlausrichtung von Modellen und einen zur Automatisierung der eigenen Forschung. Der zweite Nachtrag umfasst 49 Seiten, der erste 81. In beiden wandern die Bewertungen in dieselbe Richtung, und in beiden steht ein internes Modell im Mittelpunkt, das Anthropic Model 7 nennt.

Bei der automatisierten Forschung lautet die neue Stufe „unsicher". Das Wort ist eine Verlegenheitslösung, und der Bericht sagt das selbst: Man könne nicht mehr mit Überzeugung sagen, das Risiko sei niedrig, aber „mittel" oder „hoch" wäre eine Übertreibung. Bei der Fehlausrichtung bleibt es bei „niedrig", allerdings mit dem Zusatz, dass die Bewertung seit August gestiegen ist. Im August hatte die Evidenz aus Sicht von Anthropic sogar für „sehr niedrig" gesprochen, das Unternehmen stufte vorsichtshalber höher.

Model 7 ist ein internes Modell. Es läuft nicht außerhalb von Anthropic, es wird nicht veröffentlicht, und es ist auch nicht das Modell hinter Claude Fable 5.2 oder Mythos 5.2. Die eigene Regel, die Responsible Scaling Policy, kennt zwei Wege über die Schwelle „Automatisierte F&I in Schlüsselbereichen". Entweder ersetzen die Modelle das gesamte Forschungspersonal zu wettbewerbsfähigen Kosten, das heißt innerhalb eines Faktors von fünf. Oder der Fortschritt beschleunigt sich dramatisch, und zwar aus Gründen, die mit der Automatisierung der Forschung zusammenhängen. Anthropic sagt, der erste Fall liege nicht vor, der zweite schon.

Bemerkenswert ist der Zeitpunkt. Die Schwelle galt als überschritten, bevor Model 7 fertig trainiert war. Die Firma stützt sich dabei auf ihre Erwartung, nicht auf Messungen am fertigen Modell, und räumt ein, es wäre auch vertretbar gewesen, ein etwas früheres oder späteres Modell als erstes zu benennen. Der Bericht sagt außerdem, ein großer Teil der Belege sei geschwärzt, weil sie Angreifern helfen könnten, den Fortschritt selbst zu beschleunigen. Geprüft werden kann die zentrale Behauptung damit nicht.

Die Zahl, auf der alles ruht, ist eine Steigung. Anthropic misst die Fähigkeiten seiner Modelle mit einem eigenen Index, dem Anthropic Epoch Capabilities Index, kurz AECI. Dessen Kurve war bis Oktober 2025 flacher als danach. Die zentrale Schätzung lautet 2,17-mal so steil, mit einem 95-Prozent-Intervall von 1,74 bis 2,67. Umgerechnet sind das etwa 15 Punkte pro Jahr vor dem Knick und rund 33 danach. Die Schwelle verlangt eine Verdopplung. Das Intervall reicht knapp unter zwei, die Verdopplung ist also plausibel, aber nicht sicher belegt.

{{zahlen:anthropic-risikoschwelle}}

Wie viel davon auf die Modelle zurückgeht, ist der schwierigere Teil. Die Firma hat Forscher befragt. In leichten Umfragen kam für Model 4 ein Durchschnitt von 12-facher Beschleunigung heraus, und Anthropic verwirft diese Zahl ausdrücklich als grob und überhöht. Aussagekräftiger seien Gespräche über konkrete Projekte: Dort tauchen Fälle auf, in denen eine Idee nur verfolgt wurde, weil die Umsetzung mit KI billig genug war, und andere, in denen eine Entdeckung ohne Hilfe gar nicht zustande gekommen wäre. Der Bericht hält fest, dass die Beschleunigung 2025 noch nicht von KI kam, die Fortsetzung des steileren Trends aber wahrscheinlich schon.

Ein zweiter Befund betrifft die Frage, wie weit die Automatisierung reicht. Vollständig automatisiert ist die Forschung nicht, und Anthropic betont, dass Model 7 kein Forschungspersonal ersetzt. In einigen Bereichen der eigenen Pipeline verbessern Modelle aber inzwischen einen Ablauf von Anfang bis Ende, und das Ergebnis ist gut genug für den Produktionseinsatz. Solche Beiträge sind laut Bericht noch kein großer Anteil am Gesamtfortschritt, sie sind der erste belastbare Hinweis in diese Richtung.

Der wichtigste Grund für die neue Stufe ist nicht die Fähigkeit der Modelle, sondern die Sicherheit der Gewichte. Anthropic schreibt, kein Entwickler an der Frontier könne derzeit verhindern, dass sehr gut ausgestattete Angreifer Modellgewichte oder andere zentrale Dateien stehlen. Man habe die Absicherung deutlich verbessert und lasse die stärksten Modelle nur noch auf stark abgeschotteten Rechnerverbünden laufen, aber das sei ein Anfang. Wer die Gewichte hat, kann mit ihnen forschen, ohne die Sicherheitsvorkehrungen des Eigentümers.

::: merk
Die neue Stufe „unsicher" ist eine Selbstauskunft über ein Modell, das niemand außerhalb von Anthropic sieht. Die Belege, die sie stützen, sind teilweise geschwärzt, und der Index, auf dem sie beruhen, ist ein hausinterner Wert ohne öffentliches Gegenstück.
:::

An Maßnahmen nennt der Bericht das, was bereits im November bekannt wurde, plus ein Detail. Das Vortraining des nächsten Frontier-Modells liegt jetzt im Januar 2027 statt im November 2026, mindestens sechs Wochen später. Über 100 weitere Beschäftigte wechseln in {{Alignment}}-, Sicherheits- und Monitoring-Teams, nachdem zuvor schon Dutzende aus Vortraining, Reinforcement Learning und Inferenz dorthin gegangen waren. Vor dem RL-Lauf und vor dem internen Einsatz von Model 7 gab es schriftliche Risikobewertungen; das Verfahren ist neu. Eine 14-tägige Sperre, in der ein neues Frontier-Modell nicht für Forschung am nächsten Modell benutzt werden darf, ist ebenfalls neu, galt für Model 7 aber noch nicht.

Offen bleibt mehr, als der Bericht schließt. Vier von fünf Zielen der eigenen Frontier-Safety-Roadmap sind erreicht, das Alignment-Teilziel des Ziels „Augen auf alles" nicht. Dabei geht es um {{Monitorierbarkeit}}: ob sich hinterher zeigen lässt, was ein Modell intern getan hat. Die Empfehlungen für Sicherheit in der ganzen Branche erfüllt Anthropic nach eigener Aussage nicht. Zwei Berichte von METR, der unabhängigen Organisation, die Anthropic seit Oktober Zugang zu internen Forschungsdaten hatte, sind noch nicht fertig, und der Bericht rechnet damit, dass sie in Teilen widersprechen werden. Eine frühere Darstellung der eigenen Prozesse, wonach Alignment-Probleme erst nach dem Verständnis der Ursache behoben wurden, bezeichnet das Unternehmen rückblickend als nicht zutreffend.

## Warum zählt es

Die Bewertung folgt einer Selbstverpflichtung, der Responsible Scaling Policy. Eine Prüfstelle, die sie bestätigt, gibt es nicht, und die Skala hat außerhalb des Unternehmens keine Definition. Was „unsicher" heißt, legt Anthropic in dem Moment fest, in dem es die Stufe vergibt. Das ist kein Vorwurf, sondern eine Eigenschaft des Verfahrens: Die Schwellen sind selbst gesetzt, die Messung ist selbst gebaut, und der Gegenstand der Messung, Model 7, ist für Dritte nicht zugänglich.

Damit hängt viel an einer Kurve. Der AECI ist aus öffentlichen Benchmarks abgeleitet, aber um interne Ergebnisse erweitert, und der Bericht warnt selbst, die Werte seien mit dem öffentlichen Epoch-Index nicht direkt vergleichbar. Wer nachprüfen will, ob die Verdopplung wirklich erreicht ist, hat nur die Wahl, der Firma zu glauben oder es zu lassen. Die beiden METR-Berichte sind der erste Versuch einer Prüfung von außen. Dass Anthropic sie vorab ankündigt und Widerspruch einplant, spricht für den Umgang mit dem Befund, ersetzt ihn aber nicht.

Dazu kommt ein Zeitdruck, den der Bericht selbst benennt. In den nächsten drei bis zwölf Monaten könnte eine weitere Beschleunigung technisch machbar werden, besonders wenn sich Engpässe bei Zuverlässigkeit und Urteilsvermögen der Modelle lösen. Wer über Aufsicht reden will, hat nach dieser Einschätzung nicht viel Zeit. In derselben Woche debattierte Washington über ein Gesetz, das Downloads bestimmter offener Modelle registrieren soll ([Hintergrund](/wer-ein-offenes-modell-herunterlaedt-soll-sich-ausweisen.html)). Die einzige Bewertung der Branche, die zu diesem Thema öffentlich vorliegt, kommt in geschwärzter Form.

## Was heißt das praktisch

Für Kunden ändert sich in den nächsten Wochen nichts. Model 7 bleibt intern, die verfügbaren Claude-Modelle laufen weiter, und das nächste Flaggschiff kommt später als geplant. Wer auf die Januar-Ankündigung wartet, sollte einplanen, dass Anthropic den Termin erneut verschieben kann; der Bericht behält sich das ausdrücklich vor.

Für die Aufsicht ist der Vorgang ein Testfall. Wenn die strengste veröffentlichte Risikobewertung der Branche bei der eigenen Schwelle ankommt und dann die Belege zurückhält, bleibt als Prüfinstanz nur die Wissenschaft von außen. Die METR-Berichte und der vollständige Risikobericht, den Anthropic für die kommenden Monate angekündigt hat, sind die nächsten Gelegenheiten, die Bewertung an etwas anderem zu messen als an der Selbstdarstellung des Unternehmens.

Für alle anderen bleibt eine Beobachtung: Die Stufe „unsicher" lässt sich nicht widerlegen. Sie ist weder eine Entwarnung noch eine Warnung, sondern die Feststellung, dass die eigene Messung nicht mehr trägt. Ob das eine ehrliche Zwischenstufe ist oder ein Platzhalter, bis die nächste Zahl vorliegt, entscheidet sich im Januar.

## Quellen

- Anthropic, „Updating the alignment and AI R&D risk assessments from our August Risk Report", 10.12.2026: https://www.anthropic.com/news/risk-report-updates
- Anthropic, „AI R&D Risk Update: December 2026", 10.12.2026 (PDF, 49 Seiten): https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf
- Anthropic, „Alignment Risk Update: December 2026", 10.12.2026: https://www.anthropic.com/dec-2026-alignment-risk-update
- Dario Amodei, „We Must Pace the Frontier, Part 2", 30.11.2026: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
- The Decoder, „METR finds Anthropic may have crossed its own AI acceleration warning threshold back in July", 06.11.2026: https://the-decoder.com/metr-finds-anthropic-may-have-crossed-its-own-ai-acceleration-warning-threshold-back-in-july/
