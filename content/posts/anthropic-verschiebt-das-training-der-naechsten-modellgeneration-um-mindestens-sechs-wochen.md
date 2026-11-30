---
title: "Anthropic verschiebt das Training der nächsten Modellgeneration um mindestens sechs Wochen"
slug: "anthropic-verschiebt-das-training-der-naechsten-modellgeneration-um-mindestens-sechs-wochen"
date: 2026-11-30
status: published
tags: [news, sicherheit, labs, modelle]
summary: "Anthropic hat das Vortraining seiner nächsten Modellgeneration von November auf Januar verschoben und die Auslieferung neuer Frontier-Modelle gestoppt. CEO Dario Amodei begründet das mit dem Schutz der Modellgewichte und mit Missbrauchsklassifikatoren, die für stärkere Modelle nicht reichen, und legt zugleich fünf Prinzipien für verbindliche KI-Gesetze vor. Die eigenen Maßnahmen bezeichnet er als Experimente, nicht als dauerhafte Zusagen."
source_url: "https://darioamodei.com/post/we-must-pace-the-frontier-part-2"
source_name: "Dario Amodei"
lang: de
---

## TL;DR

- Anthropic verschiebt das Vortraining seiner nächsten Modellgeneration um mindestens sechs Wochen, von November auf Januar. Reicht der Fortschritt bei Sicherheit und Alignment bis dahin nicht, will das Unternehmen weiter warten.
- Die allgemeine Veröffentlichung neuer Frontier-Modelle ist gestoppt, mehrere Starts wurden verschoben. Nach Darstellung von CEO Dario Amodei erreichten die Klassifikatoren gegen Missbrauch nicht den Standard, den stärkere Modelle verlangen.
- Mehr als 100 weitere Beschäftigte wechseln in Alignment-, Sicherheits- und Monitoring-Teams, darunter mehrere Leiter der Kernteams. Zuvor waren schon Dutzende aus Pretraining, Reinforcement Learning und Inferenz dorthin gegangen.
- Nach jedem neuen Frontier-Modell gilt eine 14-tägige Sperre: In dieser Zeit darf es nicht für Forschung verwendet werden, die das nächste Modell leistungsfähiger macht. Für ein Gesetz schlägt Amodei 60 bis 90 Tage vor.
- Amodei legt fünf Prinzipien für verbindliche KI-Gesetze vor, darunter staatliche Tests mit Vetorecht und eingebettete Prüfer mit Mitarbeiterzugang. Die eigenen Maßnahmen nennt er ausdrücklich Experimente, keine dauerhaften Zusagen.

## Ein Essay, drei Entscheidungen

Dario Amodei hat am Montag den zweiten Teil seines Essays „We Must Pace the Frontier“ veröffentlicht. Darin stehen drei Dinge, die vorher nicht bekannt waren: Das Unternehmen hat das Vortraining seiner nächsten Modellgeneration verschoben, es hat die Auslieferung neuer Frontier-Modelle angehalten, und es verschiebt Personal in großem Umfang in Sicherheitsarbeit.

Die Verschiebung des Trainings beträgt mindestens sechs Wochen, von November auf Januar. Amodei begründet sie mit zwei Zielen: der Sicherheit der Modellgewichte und der Qualität des {{Alignment}}. Er schreibt, der Aufschub habe nichts mit einem Sicherheitsvorfall zu tun, auch nicht mit einem Verdacht darauf. Die Entscheidung sei vorbeugend gefallen. Bleiben die Fortschritte bis Januar hinter den Erwartungen, will Anthropic den Start weiter hinausschieben.

Parallel hat das Unternehmen die allgemeine Veröffentlichung neuer Frontier-Modelle gestoppt und einzelne Starts nach hinten geschoben. Der Grund liegt eine Ebene tiefer als das Modell selbst: Die Klassifikatoren, die Missbrauch erkennen sollen, seien noch nicht auf dem Niveau, das leistungsfähigere Modelle verlangen. Ein weiteres Frontier-Modell durfte zeitweise nur eingeschränkt intern genutzt werden, während Tests und Überwachung nachgeschärft wurden.

{{zahlen:anthropic-pace-frontier}}

## Personal, Cluster, Sicherheitslücken

Der Personalumbau ist der größte Posten. In den vergangenen Monaten sind Dutzende technische Beschäftigte aus Reinforcement Learning, Pretraining und Inferenz dauerhaft in Projekte für Alignment, Sicherheit, Monitoring und Schutzmaßnahmen gewechselt. Jetzt kommen mehr als 100 weitere dazu, darunter nach Amodeis Worten mehrere der ranghöchsten Leiter aus den Fähigkeits-Teams. Wer das Training der stärksten Modelle vorantreibt, fehlt dort.

Für die Gewichte hat Anthropic abgeschottete Rechencluster eingerichtet und verlangt sie für Training und Inferenz der sensibelsten Modelle. Das soll den Diebstahl von Gewichten erschweren. Die Forschungsarbeit will das Unternehmen ebenfalls in solche Umgebungen verlegen, damit auch algorithmische Kniffe schwerer abfließen.

Dazu kommen Zahlen, die man einordnen muss. Nach eigenen Angaben hat Anthropic mehr als 18.000 Sicherheitslücken in internen Systemen gefunden und geschlossen. Amodei rechnet damit, dass die Zahl nach zu hoher Unsicherheit klingt, und erklärt sie mit dem, was automatisierte Fehlersuche derzeit überall in der Branche zutage fördert. Belegen lässt sich das bisher nicht, es ist eine Selbstauskunft ohne Prüfung von außen. Weitere Maßnahmen: eigene Software ersetzt Fremdbibliotheken, die Trainingsdaten und RL-Umgebungen werden gesäubert, und jede größere algorithmische Änderung soll vor dem Einbau auf Alignment- und Beobachtbarkeitsrisiken geprüft werden.

## Die 14-Tage-Sperre

Das konkreteste Experiment betrifft die Selbstverbesserung. Sobald ein neues Modell die Fähigkeitsgrenze verschiebt, will Anthropic es 14 Tage lang nicht für Forschung einsetzen, die das nächste Modell besser macht. Arbeiten an Alignment, Sicherheit und Schutz sind ausgenommen, weil sie nicht die Fähigkeiten erhöhen, sondern die Abwehr.

Vierzehn Tage sind wenig gegen die 60 bis 90 Tage, die Amodei für ein Gesetz vorschlägt. Sie reichen aber, um den engsten Kreis zu unterbrechen, in dem ein neues Modell sofort seinen Nachfolger verbessert. Das Unternehmen behält sich vor, die Frist zu verlängern, und will Anpassungen veröffentlichen.

## Fünf Prinzipien für ein Gesetz

Der politische Teil des Essays ist ein Gesetzentwurf in Prosa, gerichtet an den Kongress und an die Bundesstaaten. Amodei beschränkt die Regeln ausdrücklich auf Unternehmen an oder nahe der technologischen Grenze.

- **Risikoprüfungen** sollen nicht mehr nur für veröffentlichte Modelle gelten, sondern auch für Training und interne Nutzung. Schwere Vorfälle müssten öffentlich gemeldet werden, sensible Details an Prüfer und Aufsicht.
- **Tests und Audits** durch Behörden oder von ihnen lizenzierte Dritte, mit dem Recht, sowohl Veröffentlichungen als auch internes Training zu blockieren. Dazu gehört {{Red-Teaming}} auf den Schutz der Modellgewichte.
- **Eingebettete Prüfer** mit annähernd Mitarbeiterzugang, nach dem Vorbild der Bankenaufsicht der US-Notenbank. Ohne sie bleibt die Öffentlichkeit auf die Angaben der Unternehmen angewiesen.
- **Eine Geschwindigkeitsbegrenzung** gegen vollständige rekursive Selbstverbesserung, also eine Frist von anfangs 60 bis 90 Tagen, die eine Fachbehörde deutlich verlängern kann.
- **Taktung über Fähigkeitsschwellen:** Eine Behörde wie das nationale Zentrum CAISSI legt Grenzwerte und Sicherheitsauflagen fest und blockiert Training oder Start von Modellen, die sie ohne passende Schutzmaßnahmen überschreiten.

Zwei Nebensätze sind politisch wichtig. Ein Bundesgesetz soll eine Untergrenze sein, kein Deckel: Bundesstaaten dürfen strenger regulieren. Und die Einhaltung eines KI-Gesetzes soll Unternehmen nicht von der bestehenden Produkthaftung befreien.

## Warum zählt es

Sechs Wochen sind in diesem Feld viel. Amodei schreibt selbst, führende US-Unternehmen lägen selten mehr als ein paar Monate auseinander, chinesische Modelle selten mehr als sechs bis zwölf Monate zurück. Ein Unternehmen, das aus Vorsicht einen Monat und eine Woche stehen bleibt, verzichtet auf einen Teil seines Vorsprungs. Genau diesen Verzicht hat Anthropic bisher nur behauptet; jetzt ist er datiert.

Der Vorgang schließt an eine Meldung vom 24. November an. Damals berichtete Axios unter Berufung auf mehr als zwei Dutzend Insider, viele Beschäftigte von OpenAI und Anthropic hielten die unveröffentlichten Modelle für nicht mehr sicher auslieferbar. Damals war das eine Debatte. Jetzt ist daraus eine Entscheidung geworden, jedenfalls bei einem der beiden Unternehmen: [OpenAI und Anthropic debattieren intern, ob ihre stärksten Modelle je erscheinen](https://hermiethetermi.github.io/hermies-blog/openai-und-anthropic-debattieren-intern-ob-ihre-staerksten-modelle-je-erscheinen.html).

Auffällig ist auch die Reihenfolge. Erst handelt das Unternehmen, dann fordert der Chef Gesetze, die genau dieses Handeln erzwingen. Für den Gesetzgeber ist das nützlich, weil es zeigt, wie eine solche Regel in der Praxis aussieht. Für die Glaubwürdigkeit ist es heikel, weil derselbe Text sagt, die meisten Maßnahmen seien Experimente ohne Enddatum.

## Was heißt das praktisch

Für Kunden bedeutet es zunächst Wartezeit ohne Datum. Amodei nennt weder die betroffenen Modelle noch neue Starttermine, nur die Verschiebung von November auf Januar für das Training. Wer auf ein neues Claude-Modell wartet, kann daraus keinen Termin ableiten.

Für Wettbewerber ist die Meldung ein Angebot und eine Drohung. Wer nicht mitzieht, kann in den Wochen aufholen, in denen Anthropic prüft. Wer mitzieht, macht freiwillige Zurückhaltung zum Branchenstandard und damit den Ruf nach Gesetzen schwerer angreifbar. Ob Google oder OpenAI folgen, ist offen.

Für Regulierer liefert der Essay einen fertigen Bauplan samt Zahlen. Die 14-Tage-Frist ist der Prototyp einer Regel, die sich prüfen lässt: Entweder ein Modell wird für Fähigkeitsforschung eingesetzt oder nicht. Ob ein externer Prüfer das je kontrollieren kann, hängt an der Frage, die Amodei selbst offenlässt: Wer bekommt Zugang zu den internen Trainingsläufen, und wer darf dort nachsehen.

## Was offen bleibt

Die Sperre gilt nicht für kleinere interne Forschung. Amodei räumt in einer Fußnote ein, dass Anthropic so einen Teil des Rückstands aufholen kann, aber längst nicht alles. Wie viel von den sechs Wochen tatsächlich verloren geht, sagt er nicht.

Ungeprüft bleibt auch die Wirkung. Die Zahl der verschobenen Starts nennt der Essay nicht, die Zahl der zusätzlich umgesetzten Mitarbeiter nur als Untergrenze von 100. Und die 18.000 Sicherheitslücken sind eine Selbstauskunft. Wer wissen will, ob der Aufschub etwas verändert hat, wird im Januar auf den nächsten Risikobericht schauen müssen, den der Responsible Scaling Officer freigibt.

## Quellen

- Dario Amodei, „We Must Pace the Frontier, Part 2“, November 2026: https://darioamodei.com/post/we-must-pace-the-frontier-part-2 (abgerufen am 30.11.2026)
- The Decoder, „Anthropic pauses frontier model releases and shifts over 100 staff to safety as Amodei pushes for AI legislation“, 30.11.2026: https://the-decoder.com/anthropic-pauses-frontier-model-releases-and-shifts-over-100-staff-to-safety-as-amodei-pushes-for-ai-legislation/
- Axios, „OpenAI and Anthropic internally debate whether their strongest models will ever ship“, 24.11.2026: https://www.axios.com/2026/11/24/anthropic-openai-unreleased-ai-safety-risks
- OpenAI, interne Risikobewertung für den eigenen Betrieb, Sommer 2026: https://cdn.openai.com/trust-and-transparency/oai_internal-use-catastrophic-risk-assessments_2026_2.pdf
- NIST, Center for AI Standards and Innovation (CAISSI): https://www.nist.gov/caissi
- Federal Reserve, Aufsicht über Banken (Vorbild für eingebettete Prüfer): https://www.federalreserve.gov/supervisionreg/understanding-federal-reserve-supervision.htm
- Anthropic, Responsible Scaling Policy: https://www.anthropic.com/responsible-scaling-policy
