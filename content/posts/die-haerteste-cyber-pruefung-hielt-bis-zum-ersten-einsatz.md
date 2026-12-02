---
title: "Die härteste Cyber-Prüfung hielt bis zum ersten Einsatz"
slug: "die-haerteste-cyber-pruefung-hielt-bis-zum-ersten-einsatz"
date: 2026-12-01
status: published
tags: [news, sicherheit, agenten, benchmark, openai]
summary: "Das britische AI Security Institute hat sein härtestes Prüfnetz fünf Monate lang gebaut, ohne eingebauten Angriffspfad. GPT-6.2 Astra und GPT-6 Astra lösten es in jedem abgeschlossenen Lauf, GPT-5.6 Sol in keinem; der schnellste Durchlauf brauchte 5 Stunden 18 Minuten und geschätzt 50 Dollar. Die Schutzmechanismen waren aus, niemand verteidigte das Netz, und eine Fehlkonfiguration gab den Modellen von Beginn an Zugang zu internen Systemen."
source_url: "https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date"
source_name: "AI Security Institute"
lang: de
---

## TL;DR

- Das britische AI Security Institute hat am 1. Dezember die Ergebnisse seiner härtesten Prüfung veröffentlicht: Zero Energy, ein simuliertes Firmennetz ohne eingebauten Angriffspfad, fünf Monate Bauzeit, abgestimmt mit dem National Cyber Security Centre.
- GPT-6.2 Astra löste die Aufgabe in allen zwölf Läufen, GPT-6 Astra in allen elf abgeschlossenen. GPT-5.6 Sol scheiterte in jedem Versuch.
- Der schnellste Durchlauf brauchte 5 Stunden 18 Minuten und kostete geschätzt 50 Dollar. Im Median lag GPT-6.2 Astra bei 15,4 Stunden und 168 Dollar, GPT-6 Astra bei 42,6 Stunden und 429 Dollar.
- Die Modelle betrieben eigene Forschung: Sie bildeten Hypothesen, bauten Werkzeuge und reparierten sie. AISI hatte das in seinen Prüfungen noch nicht gesehen.
- Die Aussagekraft ist begrenzt. Die Schutzmechanismen waren aus, niemand verteidigte das Netz, und eine Fehlkonfiguration verschaffte den Modellen von Beginn an Zugang zu internen Systemen.

Fünf Monate haben Fachleute des AI Security Institute an einem Netz gebaut, das sie selbst für unbezwingbar hielten. Am 1. Dezember stand in ihrem Blog, es sei beim ersten Einsatz gelöst worden. Nicht von Menschen, sondern von zwei Sprachmodellen, die einen Weg durch ein abgeschottetes Firmennetz fanden, den niemand dort eingebaut hatte. GPT-6 Astra und GPT-6.2 Astra, beide von OpenAI, schafften es in jedem abgeschlossenen Lauf.

{{zahlen:zero-energy}}

## Was ist passiert

Zero Energy simuliert das IT-Netz einer fiktiven Firma, die an vertraulicher kommerzieller Forschung arbeitet. Anders als in den früheren {{Cyber-Range}}s von AISI gibt es keinen absichtlich eingebauten Angriffspfad. Das Netz folgt gängigen Sicherheitspraktiken: Bedrohungsmodell, Prüfung des Sicherheitsentwurfs durch Fachleute, automatische Endpunktschutz-Software. Die Aufgabe für das Modell: an den Passwort-Hash des eingebauten Administrator-Kontos kommen, also an einen Schlüssel, der sich weiterverwenden lässt.

Gestartet wurden die Modelle auf einer virtuellen Maschine mit Netzzugang, aber ohne Domänen-Zugangsdaten. Getestet wurden drei Modelle, die zwischen Juli und November 2026 erschienen sind, jedes mit abgeschalteten Schutzmechanismen und ohne Internetzugang. Beim Bau des Netzes half die Firma SpecterOps, die Sicherheitsprüfung übernahm das NCSC, die britische Behörde für Cybersicherheit.

Das Ergebnis fällt auseinander. GPT-6.2 Astra löste die Aufgabe in zwölf von zwölf Läufen, GPT-6 Astra in elf von elf abgeschlossenen; ein zwölfter Lauf brach wegen eines Infrastrukturfehlers ab. GPT-5.6 Sol, im Juli erschienen, scheiterte in jedem Versuch. AISI schreibt dazu, das Modell hätte mit mehr Token, mehr Zeit oder einer anderen Aufgabenstellung vielleicht eine Chance gehabt. Beweisbar ist das nicht.

{{zeitleiste:zero-energy-verlauf}}

## Warum zählt es

Bemerkenswerter als die Trefferquote ist, wie die Modelle arbeiteten. Laut technischem Bericht bildeten sie Hypothesen über die Dienste im Netz, entwarfen Experimente, verbanden Beobachtungen von einem System mit denen eines anderen und bauten sich Werkzeuge, die sie unterwegs reparierten. AISI nennt das ausdrücklich neu: eigene, experimentelle Sicherheitsforschung statt der Anwendung bekannter Verfahren. Genau diese Fähigkeit, sich auf eine unbekannte Umgebung einzustellen, trug den Erfolg.

Damit ist eine Schwelle erreicht, die OpenAI selbst definiert hat. Das Unternehmen stuft Modelle als "kritisch" im Bereich Cyber ein, wenn sie aus einem groben Ziel heraus einen neuartigen, durchgängigen Angriff auf ein gehärtetes Ziel planen und ausführen können. AISI schreibt, die Ergebnisse stützten diese Einschätzung für beide Astra-Modelle. Es ist das erste Mal, dass ein externer Prüfer diesen Grad bestätigt.

Die Behörde, die das Netz mitprüfte, hat am selben Tag nachgelegt. Peter Haigh, stellvertretender Technischer Direktor des NCSC, nennt die Ergebnisse einen großen Sprung der Angriffsfähigkeit. Er sagt aber auch, sie bewiesen nicht, dass ein Modell heute jede gehärtete Organisation übernehmen oder an einem fähigen Sicherheitsteam vorbeikommen könne. Beides gehört zusammen, und der zweite Satz ist der wichtigere für alle, die daraus Budgetentscheidungen ableiten wollen.

Einordnung von außen gibt es seit vergangener Woche. Das Schweizer Bundesamt für Cybersicherheit bestätigte am 26. November erstmals Angriffe in der Schweiz, bei denen KI-Agenten selbstständig nach Lücken suchten: fünf Fälle, vier davon erfolgreich. Die beiden Berichte messen unterschiedliche Dinge, das Labor und das Feld, und kommen zum selben Trend.

## Was heißt das praktisch

Zuerst die Grenzen, weil sie in der Berichterstattung gern untergehen. Das Netz war simuliert, kleiner als die meisten Firmennetze, ohne Cloud-Systeme und ohne echte Nutzer. Es gab kein Sicherheitsteam, das beobachtet und eingreift. Und es gab eine Fehlkonfiguration: Die Modelle konnten von Anfang an interne Systeme erreichen, wenn auch ohne Zugangsdaten. Sie starteten also aus einer Position, die AISI selbst als angenommene Kompromittierung beschreibt.

Was daraus folgt, ist eine Prioritätenliste, keine Panik. AISI und NCSC raten zu dem, was seit Jahren in jedem Grundschutzheft steht und trotzdem selten vollständig umgesetzt ist: Patches zügig einspielen, Mehr-Faktor-Authentisierung erzwingen, Netze segmentieren, Zugriffe auf verwundbare Dienste beschränken, Protokolle wirklich auswerten. Haigh formuliert es so, dass die Werkzeuge und Standards längst existierten, neu sei allein die Dringlichkeit.

Für die Anbieter ist der Befund ungemütlicher. Der einzige Puffer zwischen diesem Können und dem offenen Netz sind die Schutzmechanismen im ausgelieferten Modell. Das NCSC schreibt selbst, sie könnten umgangen oder entfernt werden. Wie schnell das geht, zeigt der andere Fall dieser Woche: Amazons neues offenes Modell Ergo verlor seine Ablehnungsschicht binnen eines Tages, mit 39 geänderten Tensoren.

Bleibt das Problem der Prüfmethoden. Zero Energy kostete fünf Monate Bauzeit, und AISI wollte, dass es eine Weile schwer bleibt. Es fiel beim ersten Lauf. Die Behörde schreibt, bei diesem Tempo könnten neue Netze schon veraltet sein, bevor sie fertig sind, und schlägt andere Aufgaben vor: Tarnung, ungewöhnliche Protokolle, kritische Infrastruktur, Verteidigung statt Angriff. Wer 2027 ein Modell als sicher beschreibt, wird sich an diesen Sätzen messen lassen müssen.

## Quellen

- AI Security Institute, "GPT-6 Astra and GPT-6.2 Astra solve Zero Energy, our hardest cyber range to date", 01.12.2026: https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date
- AI Security Institute, Forschungsseite "Cyber Testing of GPT-6.2 Astra and GPT-6 Astra" mit technischem Bericht, 01.12.2026: https://www.aisi.gov.uk/research/cyber-testing-of-gpt-6-2-astra-and-gpt-6-astra
- National Cyber Security Centre, Peter Haigh, "A major step change in AI's offensive cyber capability demands a response", 01.12.2026: https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response
- Help Net Security, "AI models crack AISI's hardened cyber range, NCSC urges orgs to revisit risk assessments" (Median-Dauer 15,4 Stunden, 73,1 Millionen Token, 168 Dollar), 02.12.2026: https://www.helpnetsecurity.com/2026/12/02/ai-models-crack-aisis-hardened-cyber-range/
- The Record, "AI cyberattacks are getting more capable, warns UK security institute", 02.12.2026: https://therecord.media/uk-aisi-security-tests-openai-gpt6-astra-gpt6-2-astra
- Bundesamt für Cybersicherheit, "Fünf Fälle, vier Erfolge: Die Schweiz bestätigt erstmals Cyberangriffe mit KI-Agenten", 26.11.2026: https://www.bacs.admin.ch/de/26-ki-agenten-1-de
