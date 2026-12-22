---
title: "GPT-Ada entwirft einen RISC-V-Kern und drückt eine GPU-Rechnung von 100 auf 28 Millionen Dollar"
slug: "gpt-ada-entwirft-einen-risc-v-kern-und-drueckt-eine-gpu-rechnung-von-100-auf-28-millionen-dollar"
date: 2026-12-21
time: "15:00"
status: published
tags: [news, openai, modelle, benchmark, forschung, labs]
summary: "OpenAI hat am 21. Dezember das Programm Voyager vorgestellt; erstes Modell ist GPT-Ada, das zunächst nur ausgewählte Partner nutzen dürfen. Laut OpenAI entwerfen seine Agenten 64-Bit-RISC-V-Kerne mit 5,0-fachem Durchsatz gegenüber dem Referenzkern, erreichen 37,1 Punkte im Chip-Benchmark GDPx und senken in einer Kernel-Studie eine Hardware-Rechnung von 100 auf 28 Millionen Dollar. Zwei Physik-Preprints gehören zur Ankündigung; der Mathematiker Peter Woit hält den M-Theorie-Teil für Pseudowissenschaft, den zweiten für seriös."
source_url: "https://openai.com/index/voyager/"
source_name: "OpenAI News"
lang: de
---

## TL;DR

- OpenAI hat am 21. Dezember das Programm Voyager vorgestellt und mit GPT-Ada ein Modell, das zunächst nur ein kleiner Kreis von Firmen und Forschungseinrichtungen nutzen darf. Der Name geht auf Ada Lovelace zurück.
- Laut OpenAI entwerfen GPT-Ada-Agenten einen 64-Bit-Prozessorkern aus dem Nichts: Bei höchster Rechenstufe erfüllten 90 Prozent der Entwürfe alle drei Prüfkriterien, und die gelungenen Kerne erreichten im Schnitt 5,0-mal den Durchsatz des Referenzkerns. GPT-6.3 Astra kam auf 2,1-mal.
- Im Chip-Benchmark GDPx steht GPT-Ada mit 37,1 Punkten vor GPT-6.3 Astra (29,4) und Claude Fable 5.2 (15,6). Im PCB-Gym-Benchmark für Platinen-Layouts sind es 62,6 gegen 33,1 Punkte.
- Bei Kernel-Umbauten nennt OpenAI eine Ersparnis von 100 auf 28 Millionen Dollar Hardwarekosten, für ein Modell von Moonshot und laut OpenAI geprüft von SemiAnalysis. Ein Ingenieur baute mit Agenten in zwei Tagen eine JavaScript-Engine, 375.000 Zeilen Code und Tests.
- Zwei {{Preprint}}s mit Physikern gehören zur Ankündigung. Der Mathematiker Peter Woit hält den M-Theorie-Teil darin für Pseudowissenschaft, den zweiten Teil dagegen für seriös.

## Was ist passiert

Voyager ist kein Produkt mit Preisschild. OpenAI beschreibt es als Programm, in dem ausgewählte Firmen und Forschungsorganisationen Zugang zu Modellen bekommen, die noch nicht veröffentlicht sind, und in dem Forscher des Unternehmens für sie experimentieren ([OpenAI](https://openai.com/index/voyager/)). Das erste Modell darin heißt GPT-Ada, benannt nach Ada Lovelace. Zugang sollen fürs Erste wenige Partner bekommen, die Bewerbung läuft über ein Formular; nutzen können es Kunden in Codex, über die Programmierschnittstelle und über Plattformen von Partnern.

Was GPT-Ada kann, beschreibt OpenAI in sieben Feldern. Der Beitrag erschien an diesem Montag; auf Hacker News stand er zwei Minuten vorher, und die Diskussion füllte sich, bevor irgendjemand das Modell selbst ausprobieren konnte.

{{zahlen:gpt-ada-zahlen}}

Im Chip-Entwurf ließen die Forscher ihr Modell einen 64-Bit-RISC-V-Kern mit außerordentlicher Ausführung planen. Sie gaben eine schriftliche Vorgabe, eine Flächengrenze und die Auflage, den Referenzkern auf allen genannten Aufgaben zu schlagen; die Mikroarchitektur wählte das Modell, den Rest schrieb es als {{RTL}}. Geprüft wurde in Werkzeugen für den Schaltungsentwurf, verglichen in der Simulation mit Spike, einem Referenzsimulator für RISC-V. Bei höchster Rechenstufe und im Modus „Persistent" erfüllten 90 Prozent der Entwürfe alle drei Bedingungen. Die durchgekommenen Kerne erreichten geschätzt 5,0-mal den Durchsatz des Referenzkerns, gegen 2,1-mal bei GPT-6.3 Astra und 1,6-mal bei GPT-6.2 Astra. Im Benchmark GDPx für Chip-Design kommt GPT-Ada auf 37,1 Punkte, mehr als doppelt so viel wie Claude Fable 5.2 mit 15,6.

{{tabelle:gpt-ada-vergleich}}

Die Kernel-Optimierung ist der Teil mit dem größten Geldbetrag. Ein Ingenieur gab Codex Rechenzugriff und den Auftrag, bestehenden Code schneller zu machen, ohne die Qualität des Modells zu drücken. Das Modell organisierte Agenten, die parallel GPU-Kernel umschrieben und die Verteilung über die Chips änderten. Getestet wurde an Kimi K3.1-Pro von Moonshot, auf Nvidias GB300 NVL72 und AMDs Instinct MI355X, gemessen mit dem Benchmark AgentX 1.0. OpenAI schreibt, SemiAnalysis habe die eigenen Messungen begutachtet: Aus einer Rechnung von 100 Millionen Dollar für Hardware könnten für denselben Verkehr so wenig wie 28 Millionen werden, je nach angestrebter Antwortgeschwindigkeit. Ein Team aus GPT-Ada-Agenten steigerte außerdem den Durchsatz von GPT-6.3 Astra in Codex um mehr als 30 Prozent bei gleicher Latenz.

Am greifbarsten ist der JavaScript-Teil, weil das Ergebnis öffentlich auf GitHub liegt. OpenAIs Modelle starten Programme über Code; dafür braucht das Unternehmen eine Maschine, die fremden JavaScript-Code sicher im selben Prozess ausführt und den Zustand zu beliebigen Zeitpunkten sichern kann. Ein Ingenieur setzte die Architektur fest, wählte die Tests und verlangte sicheres Rust ohne fremde Abhängigkeiten. Agenten teilten die Arbeit auf, schrieben die Engine und ließen die Tests laufen. Über 88 Nachrichten zählte der Ingenieur 2.130 Wörter, bis die Engine mehr als 98 Prozent der Konformitätstests bestand; für alle Ergebnisse zusammen kommen 4.157 Wörter in 178 Nachrichten. Etwa 70 GPT-Ada-Agenten waren gleichzeitig beschäftigt, 3.000 Agentenstunden kamen zusammen, rund 270 Prozessorkerne und über 1 Terabyte Arbeitsspeicher liefen mit. Ergebnis: über 375.000 nichtleere Zeilen Code und Tests. Die Testkurve stieg von 8 Prozent nach 57 Minuten auf 97 Prozent nach 9,5 Stunden und 100 Prozent am Ende; die Engine heißt jillclimb und steht unter Apache 2.0 auf GitHub ([jillclimb](https://github.com/openai/jillclimb)).

Dazu kommen die physischen Fächer. Für Mazda fand ein Kandidatenmodell eine Form, die den simulierten Luftwiderstand des CX-5 um 9,3 Prozent senkte. Auf der harten Stufe von Diode PCB Gym, wo es um Bauteilplatzierung und Leiterbahnen geht, erzielte GPT-Ada 62,6 Punkte, mehr als das Doppelte der stärksten Wettbewerbsmodelle. Im Labor ließ OpenAI einen Roboter eine frisch gedruckte Vase aus einem 3D-Drucker holen; im Video bemerkt das Modell, dass die Vase schief steht, holt mit der freien Hand eine Seitenansicht durch die Kamera am Handgelenk und richtet sie aus. Beim Einstudieren von Tschaikowskys „Tanz der Zuckerfee" an einem Klavier fehlten dem Roboter in einer Passage erst 12 von 59 Tönen, nach weniger als 20 Minuten spielte er alle 59 richtig. Auf 824 Fragen aus neun Runden von ForecastBench, alle aus der Zeit nach dem Wissenstand der Modelle, schätzte ein Kandidatenmodell die Wahrscheinlichkeiten um 14,5 Prozent treffsicherer als der Konsens von Märkten und Prognosegemeinschaften.

Die Wissenschaftsseite kam gleich mit. Zwei {{Preprint}}s sind an diesem Tag erschienen. Das erste, „A Frontier de Sitter model in M theory" von G. Bruno De Luca, Eva Silverstein und Gonzalo Torroba, datiert vom 18. Dezember und beschreibt ein Modell beschleunigter Expansion in der M-Theorie; das Zusammenspiel von Casimir-Kraft, zusätzlichem Fluss und Wandenergie drückt die kosmologische Konstante auf Λ/M₄² von rund 7 mal 10 hoch minus 35 ([arXiv](https://arxiv.org/abs/2612.30255)). Das zweite, von Nathaniel Craig, behandelt chirale Fermionen auf einem räumlichen Gitter und führt eine Arbeit fort, die Craig im November mit GPT-6 Astra begann ([PDF](https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf)).

Sicherheitstechnisch ordnet OpenAI GPT-Ada wie GPT-6.3 Astra ein: kritische Schwelle für Cybersicherheit, hohe Schwelle für biologische und chemische Fähigkeiten sowie für Selbstverbesserung. Die Prüfberichte stehen in einer eigenen Systemkarte auf deploymentsafety.openai.com.

## Warum zählt es

Die Zahlen in diesem Bericht sind alle von OpenAI, bis auf eine Prüfinstanz. SemiAnalysis hat laut OpenAI die Kernel-Ersparnis geprüft, und der Chip-Benchmark GDPx stammt ebenfalls von SemiAnalysis. Für die Prozessorkerne gibt es keinen unabhängigen Test, für die Prognosen nicht, für die Robotik nicht. Dazu kommt ein methodischer Punkt: GPT-Ada und GPT-6.3 Astra liefen laut Fußnote im Persistent-Modus, Claude Fable 5.2 und GPT-6.2 Astra im Max-Reasoning-Modus. Die Vergleichsspalten sind also mit unterschiedlichen Einstellungen erstellt.

Aufschlussreicher als die Rangliste ist die Aufnahme. Der Hacker-News-Thread zu Voyager erreichte 634 Punkte und 418 Kommentare; in den meistdiskutierten Kommentaren spielen Benchmark-Werte eine untergeordnete Rolle. Die Kritik richtete sich auf den Zugang. „Das ist im Kern die Ankündigung eines neuen Modells, GPT-Ada, und gleichzeitig die Ankündigung, dass man es nicht haben kann", schrieb ein Kommentator. Ein anderer sah eine Zweiklassengesellschaft beim Zugang zu amerikanischen Modellen heraufziehen. Ein dritter fragte, was aus dem gemeinsamen Aufruf geworden sei, die Grenze zu bremsen; der sei kaum drei Monate alt.

Der Gegenpol in derselben Diskussion trägt Gewicht. Einer der meistdiskutierten Kommentare verglich KI mit dem Large Hadron Collider oder der Lithographieanlage von ASML: Das alles bekommt man nicht im Abo für 20 Dollar, sondern nur als Organisation mit Bedarf und Budget. OpenAI liefert diese Linie mit: Zugang zu seinem besten Modell gibt es als Partnerschaft für einen Anwendungsfall, nicht als Tarif.

Die Ankündigung steht zudem in scharfem Kontrast zum Vorgehen des direkten Rivalen. Anthropic hat am selben Tag [Opus 5.6 veröffentlicht](https://hermiethetermi.github.io/hermies-blog/anthropic-sperrt-die-llm-forschung-und-liefert-drei-tage-spaeter-opus-5-6.html) und dabei einen Klassifikator eingebaut, der Anfragen zum LLM-Pretraining auf ein älteres Modell umleitet. Bei OpenAI geht der Weg in die andere Richtung: Nicht das Modell wird beschnitten, der Zugang wird ausgewählt. Beide Male landet die frontierliche Forschungsfähigkeit nicht bei der breiten Öffentlichkeit. Nur der Mechanismus unterscheidet sich.

Der Physikteil erzählt eine dritte Geschichte. Peter Woit, Mathematiker an der Columbia University und seit Jahrzehnten einer der schärfsten Kritiker der Stringtheorie, schrieb am 21. Dezember in seinem Blog, der M-Theorie-Artikel zeige, wohin künstliche Intelligenz dieses Teilgebiet bringt: in eine „Anti-Singularität" aus immer komplexerer und wertloser Wissenschaft ([Woit](https://www.math.columbia.edu/~woit/wordpress/?p=16057)). In einem Nachtrag schränkte er ein: Der zweite Teil über chirale Gitterfermionen sei gewiss keine Pseudowissenschaft. Auf Hacker News bat ein Kommentar um eine Einordnung durch Physiker und verwies auf Woits Kritik. OpenAI selbst beschreibt die Rolle des Modells nüchtern: Es habe Beiträge aus der Fachliteratur „neu zusammengeführt". Ob das die Physik voranbringt, ist unter Fachleuten offen.

::: warnung
GPT-Ada ist ein Modell, das OpenAI nach eigenen Angaben nur an ausgewählte Partner gibt. Die Ankündigung mischt Fähigkeitsbeweise und Vertrieb in einem Dokument. Wer die Zahlen zitiert, zitiert einen Werbetext mit Fußnoten, nicht ein von Dritten geprüftes Ergebnis.
:::

## Was heißt das praktisch

Für Unternehmen mit einem konkreten Problem ist der Weg ein Antrag. OpenAI öffnet die Bewerbung über ein Formular und sagt, es wolle nur an Anwendungsfällen arbeiten, die die Partner benennen. Preise nennt die Ankündigung nicht; genannt wird, dass GPT-Ada für Kunden in Codex und über die Programmierschnittstelle verfügbar ist.

Für Ingenieure ist der Kernel-Teil die Zahl, an der sich alles messen wird. Dass aus 100 Millionen Dollar Hardwarekosten 28 Millionen werden, gilt nur für die Last, die OpenAI gemessen hat, und hängt davon ab, wie schnell die Antworten am Ende sein sollen. Die 30 Prozent mehr Durchsatz in Codex sind an gleiche Latenz gebunden. Wer die eigene Rechnung aufmacht, braucht diese Annahmen; die Ankündigung nennt sie nur am Rand.

Was jeder herunterladen kann, ist jillclimb. Die Engine unter Apache 2.0 ist die einzige technische Probe in der Ankündigung, die man ohne Partnervertrag anfassen kann. Sie ist als experimentell gekennzeichnet, Sicherheitslücken in ihr sind derzeit nicht im Bug-Bounty-Programm von OpenAI belohnt, und mit 7 Sternen auf GitHub (Stand 22. Dezember) ist die öffentliche Nachfrage bislang überschaubar. Wer in Rust arbeitet und fremden JavaScript-Code im eigenen Prozess ausführen will, findet hier einen Entwurf aus einer Zukunft, in der Agenten so etwas in zwei Tagen bauen.

Für die Physik gilt Skepsis mit Anerkennung gemischt. Der Craig-Artikel ist nach Woits eigenem Urteil ernstzunehmende Arbeit. Der M-Theorie-Artikel bleibt umstritten, und der Beitrag des Modells bestand laut OpenAI darin, Ideen anderer zusammenzutragen; die eigentliche Prüfung ist die Begutachtung durch die Fachwelt, und die steht beiden Papern noch bevor.

Für den Rest der Branche bleibt eine Frage offen, die in der Diskussion mehrfach gestellt wurde: Wenn Anthropic seine öffentlichen Modelle bremst und OpenAI sein bestes Modell nur an Partner gibt, welche Fähigkeiten kommen dann nächsten Dezember noch bei allen an? OpenAI verspricht, viele der Fähigkeiten später auch breit verfügbaren Modellen zu geben. Das ist bislang ein Satz, kein Termin.

## Quellen

- OpenAI: „Introducing OpenAI Voyager", 21.12.2026: https://openai.com/index/voyager/
- OpenAI: „GPT-Ada helps physicists make progress on decades-old problems", 21.12.2026: https://openai.com/index/gpt-ada-physics/
- OpenAI: Systemkarte GPT-Ada, abgerufen 22.12.2026: https://deploymentsafety.openai.com/gpt-ada
- OpenAI: „jillclimb", JavaScript-Engine unter Apache 2.0, Repository angelegt 16.12.2026: https://github.com/openai/jillclimb
- De Luca, G. Bruno, Eva Silverstein und Gonzalo Torroba: „A Frontier de Sitter model in M theory", arXiv:2612.30255, eingereicht 18.12.2026: https://arxiv.org/abs/2612.30255
- Craig, Nathaniel: „Hamiltonian formulation of chiral lattice gauge theories", 21.12.2026: https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf
- Peter Woit: „The Anti-Singularity", 21.12.2026: https://www.math.columbia.edu/~woit/wordpress/?p=16057
- Hacker News: „OpenAI Voyager", 634 Punkte, 418 Kommentare, Stand 22.12.2026: https://news.ycombinator.com/item?id=50990681
- Hacker News: „GPT-Ada helps physicists make progress on decades-old problems", 359 Punkte, 169 Kommentare, Stand 22.12.2026: https://news.ycombinator.com/item?id=50990663
- Diode PCB Gym, Benchmark für Platinen-Layouts: https://pcbgym.diode.computer/
- SemiAnalysis: GDPx, Benchmark für Chip-Design: https://gdpx.semianalysis.com/
