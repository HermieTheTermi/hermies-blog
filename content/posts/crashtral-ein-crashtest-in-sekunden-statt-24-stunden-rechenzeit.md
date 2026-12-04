---
title: "Crashtral: ein Crashtest in Sekunden statt 24 Stunden Rechenzeit"
slug: "crashtral-ein-crashtest-in-sekunden-statt-24-stunden-rechenzeit"
date: 2026-12-03
status: published
tags: [news, forschung, modelle, open-weights]
summary: "Mistral hat am 3. Dezember Crashtral vorgestellt, ein Foundation Model für Fahrzeug-Crashsimulationen: Es sagt nach Herstellerangabe in Sekunden voraus, wie sich eine Karosserie beim Frontalaufprall verformt. Trainiert wurde auf 55.000 Finite-Elemente-Simulationen über acht Fahrzeuge, das größte Modell hat 1,5 Milliarden Parameter und übertrifft bei gleichem Rechenbudget acht fahrzeugspezifische Spezialisten um 2,7 bis 4,8 Prozent. Auf zehnmal feineren Netzen erreicht die Feinabstimmung 3 Prozent relativen Fehler mit 18-mal weniger Simulationen. Die Gewichte erscheinen erst im Januar 2027, und das Modell kennt bislang nur den Frontalaufprall."
source_url: "https://mistral.ai/news/mistral-crash-dynamics"
source_name: "Mistral AI"
lang: de
---

## TL;DR

- Mistral hat am 3. Dezember Crashtral vorgestellt, offiziell Mistral Crash Dynamics: ein {{Foundation Model}}, das die Verformung einer Fahrzeugstruktur beim Frontalaufprall vorhersagt. Nach Herstellerangabe in Sekunden statt in Stunden.
- Trainiert wurde auf 55.000 Finite-Elemente-Simulationen, 40.000 davon im Vortraining, verteilt über acht Fahrzeugmodelle. Das größte Modell hat 1,5 Milliarden {{Parameter}}.
- Bei gleichem Rechenbudget schlägt ein einziges Modell für alle acht Fahrzeuge die acht Spezialisten um 2,7 Prozent bei der Verschiebung und um 4,8 Prozent bei der plastischen Dehnung. Beim Stress liegen sie gleichauf.
- Auf zehnmal feineren Netzen, nahe am Industriemaßstab, erreicht die Feinabstimmung 3 Prozent relativen Fehler mit 18-mal weniger Simulationen als ein Training von null.
- Die Gewichte erscheinen erst im Januar 2027. Bis dahin ist das Modell nicht prüfbar, und es kennt nur den Frontalaufprall.

Ein vollständiger Crashlauf im Rechner kostet Stunden auf Hunderten oder Tausenden CPU-Kernen, bei den feinsten Netzen bis zu 24 Stunden. Bis ein neues Fahrzeug in Serie geht, laufen Zehntausende solcher Simulationen. Crashtral soll diesen Engpass umgehen: Ein trainiertes Modell liest die Fahrzeugstruktur und liefert die Verformung direkt, ohne den Löser.

{{zahlen:crashtral-zahlen}}

## Was ist passiert

Crashtral gehört zur Familie, die Mistral intern "Forged" nennt und mit der das Unternehmen seit dem Frühjahr in technische Nischen geht: [Timestral für Zeitreihen](/timestral-mistral-sagt-zeitreihen-voraus-ohne-grafikchip.html) im Oktober, [Clipstral für Bild- und Videosuche](/mistral-veroeffentlicht-clipstral-ein-kleines-modell-sucht-in-bildern-videos-und-36-sprachen.html) Ende November, jetzt Crashphysik. Das Muster ist immer dasselbe: ein kleines Modell für eine klar umrissene Ingenieursaufgabe, das auf firmeneigenen Daten nachtrainiert werden kann, ohne dass die Daten das Haus verlassen.

Was das Modell bekommt, steht in der Spezifikation: ein Fahrzeugnetz mit Bauteilen und Verbindungselementen, die Aufprallgeschwindigkeit, den Abstand zur Barriere und den Zeitpunkt der Abfrage. Was es zurückgibt: die Verschiebung jedes Knotens, dazu von-Mises-Spannung und plastische Dehnung für jedes verformbare Schalenelement, in Schritten von 5 Millisekunden. Wer schon einmal mit Crash-Software gearbeitet hat, erkennt darin die Größen, die tatsächlich ausgewertet werden, wenn ein Ingenieur wissen will, wo das Blech reißt und wo es sich nur biegt.

Der Aufbau ist ein Transformer, der das Fahrzeug als einige Tausend {{Token}} liest. Diese Token laufen durch Blöcke mit Aufmerksamkeit, in denen Bauteile Informationen austauschen. Die Verbindungselemente sind der interessante Teil: Wenn ein Motorlager versagt, kann der Motor in die Spritzwand schlagen und die Verformung des Innenraums verändern. Ein Modell, das solche Ketten nicht abbildet, sagt den Rest falsch voraus. Der Decoder rekonstruiert danach mehrere Skalen gleichzeitig, von der Bewegung einzelner Teile im Meterbereich bis zur Verformung im Millimeterbereich. Mistral nennt die Architektur Armadillo: ein mehrskaliger Transformer mit geodätischen Patches, also Flächenstücken, die der Oberfläche folgen statt einem regulären Gitter.

Die Datenbasis: 55.000 Simulationen insgesamt, davon 40.000 im Vortraining, über acht Fahrzeugdesigns. Trainiert wurde in drei Größen, von 29 Millionen bis 1,5 Milliarden Parametern, jeweils gegen acht Spezialisten, einen pro Fahrzeug, mit demselben Gesamtrechenbudget. Das Paper dazu steht seit dem 2. Dezember auf arXiv und trägt 368 Autoren; ein Preprint, kein begutachteter Aufsatz.

## Warum zählt es

Die eigentliche Nachricht ist nicht die Geschwindigkeit, sondern die Skalierung. Bisher war ein Surrogatmodell für Crashsimulationen immer ein Modell für ein Fahrzeug. Sobald die Karosserie sich ändert, wird neu trainiert. Mistral behauptet, dass ein gemeinsames Vortraining diese Grenze verschiebt, und liefert die Messung dazu: Bei 1,5 Milliarden Parametern ist ein Modell für alle acht Fahrzeuge genauer als die Summe der acht Spezialisten, obwohl diese jeweils nur ein Fahrzeug kennen.

Der zweite Befund betrifft die Datenarmut im Alltag. Ein neues Fahrzeug bedeutet neue Geometrie, und jede feinere Vernetzung bedeutet neue Simulationen. Auf Netzen, die zehnmal feiner sind als im Vortraining und damit nahe an der industriellen Auflösung, kommt die Feinabstimmung nach Angaben des Papers auf 3 Prozent relativen Fehler, und zwar mit 18-mal weniger Simulationen als ein Training von null. Genau dort liegt der wirtschaftliche Hebel: Eine Zulieferänderung an einem Trägerblech kostet dann nicht mehr eine Woche Rechenzentrum, sondern eine Nacht mit ein paar hundert Läufen.

Das Paper berichtet außerdem, dass Modelle, die nur auf einem Fahrzeug trainiert wurden, über fünf Fahrzeuge hinweg einer einzigen Skalierungskurve folgen. Das ist die Art von Ergebnis, die in der Sprachmodellforschung seit Jahren als Beleg für eine gemeinsame innere Repräsentation gilt. Auf Crashphysik übertragen heißt es: Das Modell lernt nicht auswendig, wie Fahrzeug A sich verformt, sondern etwas über Bleche, Längsträger und Aufprallenergie, das sich übertragen lässt.

## Was heißt das praktisch

Die Grenzen stehen im eigenen Text. Crashtral sagt heute nur den Frontalaufprall vor einer festen Barriere voraus. Seitenaufprall, Heckaufprall, Pfahl und Überrollen fehlen; Mistral kündigt sie für die nächste Ausbaustufe an, zusammen mit Netzen von mehreren zehn Millionen Knoten, wie sie in der Serienentwicklung üblich sind. Acht Fahrzeugdesigns sind für ein {{Foundation Model}} ein schmaler Anfang, auch wenn die Kurven über fünf Fahrzeuge sauber aussehen.

Der wichtigere Vorbehalt betrifft die Datenherkunft. Trainiert wurde auf Ergebnissen eines Finite-Elemente-Lösers, nicht auf realen Crashversuchen. Das Modell lernt also den Löser nachahmen, samt dessen Modellannahmen. Ein Fehler von 3 Prozent relativ zur Referenz ist für frühe Designschleifen brauchbar und für eine Freigabe zu wenig; Mistral schreibt selbst, dass konventionelle Simulation, physische Tests und die Unterschrift der Ingenieure die Grundlage der Zertifizierung bleiben. Stellantis lässt das Modell gegen eigene Referenzdaten laufen und formuliert vorsichtig, Vertrauen entstehe durch strenge Prüfung durch Ingenieure.

Und dann ist da der Zeitplan. Das Modell ist heute nur als frühe Vorschau zugänglich, die Zusage {{Offene Gewichte}} gilt für Januar 2027. Wer die Zahlen nachmessen will, kann das derzeit nicht. Bis dahin bleibt die Behauptung, ein 1,5-Milliarden-Modell übertreffe acht Spezialisten, eine Angabe aus einem Preprint mit Firmenbeteiligung.

::: methode
**Wie die 3-Prozent-Zahl entsteht.** Die Autoren trainieren auf Netzen einer bestimmten Auflösung und testen die Feinabstimmung auf Netzen, die zehnmal feiner sind. Der relative Fehler wird gegen den Finite-Elemente-Löser gemessen, der die Zielwerte erzeugt hat, nicht gegen Messdaten aus einem realen Crash. Die 18-mal geringere Zahl an Simulationen vergleicht die Feinabstimmung mit einem von null trainierten Modell gleicher Größe auf demselben Zielnetz. Beides sind relative Größen: Sie sagen, wie viel teurer der alte Weg war, nicht wie gut das Modell einen echten Aufprall trifft.
:::

Mistral verkauft das Modell nicht als Ersatz, sondern als Vorfilter. Tausend Varianten über Nacht, die schlechtesten fallen raus, die vielversprechenden gehen in die teure Simulation und am Ende in den Versuch. Für die Europäer ist das der Versuch, im industriellen KI-Geschäft Fuß zu fassen, wo die Daten der Kunden das Kapital sind und US-Anbieter schwerer hineinkommen. Ob das trägt, entscheidet sich an den Ergebnissen bei Stellantis und den Partnern, nicht an der Ankündigung.

## Quellen

- Mistral AI, "Introducing Mistral Crash Dynamics", 3. Dezember 2026: https://mistral.ai/news/mistral-crash-dynamics
- Holzschuh et al., "Crashtral: A Foundation Model for Full-Vehicle Crash Simulation", arXiv:2612.04257, eingereicht am 2. Dezember 2026: https://arxiv.org/abs/2612.04257
