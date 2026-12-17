---
title: "Gemini Titanium findet über hundert Zero-Days, bleibt aber hinter der Prüfung"
slug: "gemini-titanium-findet-ueber-hundert-zero-days-bleibt-aber-hinter-der-pruefung"
date: 2026-12-16
time: "17:00"
status: published
tags: [news, google, gemini, deepmind, sicherheit, benchmark, llm]
summary: "Google DeepMind hat am 16. Dezember Gemini Titanium vorgestellt, ein eigenes Modell für Cyber-Verteidigung mit sieben Aufgaben von der Lückensuche bis zum Patch. Fünf externe Prüfer fanden damit in 48 Stunden mehr als hundert Zero-Days; auf SEC-bench Pro meldet Google 92,2 Prozent, beim Prompt-Injection-Test 0,3 Prozent Angriffserfolg. Das Modell kommt nicht für alle: Zugang gibt es über die neue Stufe Fairwind Beacon für kritische Infrastruktur, verbündete Regierungen und geprüfte Red-Teams, zu 6 und 30 Dollar je Million Token. Fast alle Zahlen stammen von Google oder seinen Partnern, eine Fehlalarm-Quote nennt die Ankündigung nicht."
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/"
source_name: "Google DeepMind"
lang: de
---

## TL;DR

- Google DeepMind hat am 16. Dezember **Gemini Titanium** vorgestellt, ein eigenes Modell für Cyber-Verteidigung. Es soll Lücken finden, prüfen, ob sie ausnutzbar sind, Patches schreiben und Malware zerlegen.
- Zugang bekommen nur geprüfte Stellen: Betreiber kritischer Infrastruktur, verbündete Regierungen und autorisierte Red-Teams, über die neue Stufe **Fairwind Beacon**. Eine allgemeine Freigabe sei derzeit nicht geplant, sagte DeepMind-Forscherin Raluca Ada Popa.
- Das Modell kostet **6 Dollar je Million Eingabe-Token** und 30 Dollar je Million Ausgabe-Token.
- Auf **SEC-bench Pro** meldet Google 92,2 Prozent, auf ExploitBench PLUS 63,5 Prozent, im Reverse-Engineering-Test SRE-Bench 99,2 Prozent. Beim Test auf indirekte Prompt-Injection sank die Erfolgsquote eingeschleuster Anweisungen auf 0,3 Prozent nach 15 Versuchen, von 2,3 Prozent bei Gemini 4 Neon.
- Fünf externe Prüfer fanden mit dem Modell in 48 Stunden mehr als hundert {{Zero-Day}}s; im Chrome-Quelltext entdeckte es 140 bisher unbekannte Lücken. Fast alle Zahlen stammen von Google oder seinen Partnern, eine Rate für Fehlalarme nennt die Ankündigung nicht.

## Was ist passiert

Am 16. Dezember hat Google DeepMind [Gemini Titanium vorgestellt](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/), ein eigenes Modell für Sicherheitsarbeit. Der Beitrag ist von Raluca Ada Popa gezeichnet, einer Distinguished Research Scientist bei DeepMind; laut CNBC leitet sie den Sicherheitsbereich von Gemini. Titanium ist keine neue Fassung der Gemini-App, die jeder öffnen kann, sondern ein separates Modell. Google hält es in seinem Fairwind-Programm für geprüfte Verteidiger und gibt es in einer neuen, strenger geprüften Stufe frei: Fairwind Beacon.

Zugang bekommen Betreiber kritischer Infrastruktur, verbündete Regierungen sowie autorisierte Red-Teams und Forschungsstellen, die eine eigene Prüfung bestehen. Ausgeliefert wird das Modell über die {{API}} und über CodeMender, Googles Werkzeug zum automatischen Flicken von Lücken; in den kommenden Wochen soll es direkt darin stecken. Der Preis steht schon: 6 Dollar für eine Million Eingabe-{{Token}}, 30 Dollar für eine Million Ausgabe-Token. Eine Freigabe für alle sei nicht geplant, sagte Popa laut CNBC: "There are no plans right now for it to launch as the mainstream Gemini model."

Die Aufgabenliste reicht weit in offensive Technik hinein: Lücken finden, prüfen, ob sie ausnutzbar sind, Penetrationstests fahren, Patches schreiben, {{Malware}} zerlegen, Sicherheitsteams beim Sortieren von Alarmen helfen und KI-Systeme selbst angreifen. Das letzte Feld ist {{Red-Teaming}}: Ein Modell, das lernt, fremde Schutzmechanismen mit präparierten Inhalten zu umgehen, ist auch ein Werkzeug, um diese Schutzmechanismen zu prüfen. Google zählt beides zur Verteidigung.

{{zahlen:gemini-titanium-zahlen}}

Googles Ankündigung führt Ergebnisse aus sechs verschiedenen Tests auf, die nicht auf einer gemeinsamen Skala liegen. Einer sticht heraus: Im älteren ExploitBench-Test erreichte Titanium 100 Prozent. Dort und beim Nachfolger ExploitBench PLUS geht es um bekannte Lücken im JavaScript-Teil von Chrome; die Aufgabe ist enger, als der Name vermuten lässt. Im Schwarzbox-Penetrationstest WebExploitBench 1.2 liegt Titanium 14,6 Punkte über Gemini 4 Neon, und im PostExploitBench für laterale Bewegung durch getrennte Netze steht es ganz oben, mit 40 Prozent weniger Werkzeugaufrufen als Neon.

{{tabelle:gemini-titanium-tests}}

Die belastbarsten Zahlen stammen aus Partnertests, und sie sind keine Punktzahlen, sondern Geschichten. Chromes Sicherheitsteam ließ Titanium über Chromiums mehrprozessigen C++-Code laufen und zählt fünfmal so viele bestätigte Lücken wie bei vergleichbaren Modellen, darunter 140 bisher unbekannte. In mehr als 97 Prozent der getesteten Fälle war sein Patch besser als der anderer Modelle. Bei Wiz, dem Sicherheitsanbieter, der Google 32 Milliarden Dollar gekostet hat, brauchte ein Agent mit Titanium 15 Minuten, um aus einer versteckten Route in einer JavaScript-Datei über eine interne Proxy-Umgehung einen nicht authentifizierten Cloud-Zugang zu machen. Mehr als 370 Agenten-Stunden ohne kritischen Fund waren dem vorangegangen. CNBC nennt eine weitere Zahl aus demselben Haus: Wiz hatte den Code zuvor 400 Stunden mit Gemini 4 Neon gescannt, bis nichts Neues mehr kam, Titanium fand in zehn Stunden weitere Lücken.

Bei Mandiant zerlegte das Modell ein Programm zu 99,05 Prozent Byte für Byte nach, mit dem früheren Cyber-Modell seien es unter einem Prozent gewesen. In einem isolierten Testnetz mit neun Rechnern und 37 Lücken fand es alle bekannten Wege zur Rechteausweitung in weniger als zwei Stunden. Für die Sicherheitszentrale meldet Google 85,2 Prozent Treffer bei echten Kundenalarmen und 79,9 Prozent bei simulierter Ursachensuche, dazu 2,3-fach höheres Tempo als das bisher beste Modell.

Und dann die Schlagzeile, die durch alle Berichte ging: Fünf externe Sicherheitsforscher und Gruppen hatten Titanium 48 Stunden lang, und in dieser Zeit fanden sie mehr als hundert {{Zero-Day}}s in kritischen Systemen im Netz. Alle Funde laufen durch das übliche Verfahren der vertraulichen Meldung. CNBC umschreibt die Beute als unbekannte Schwachstellen in Open-Source-Software, Web-Frameworks und anderen Systemen. Wie sich die hundert Funde auf Schweregrade verteilen, sagt die Ankündigung nicht.

::: methode
Die Leistungswerte stehen im Blogbeitrag von Google. Ausnahmen sind die Aufgaben: Die Benchmarks SEC-bench Pro, ExploitBench, WebExploitBench, PostExploitBench und SRE-Bench stammen von anderen Stellen, die Prompt-Injection-Tests für Version 2.0 von Gray Swan. Ausgeführt und berichtet hat die Läufe aber Google, die Vergleichszahlen zu GPT-6.3 Astra und Claude Fable stehen in Googles eigener Auswertung. Ein unabhängiger Nachvollzug der Zahlen lag zum Start nicht vor.
:::

## Warum zählt es

Google ist nicht allein auf diesem Markt. OpenAI hat sein Cyber-Modell GPT Astra im Angebot, Anthropic Claude Fable; beide Zugänge sind ebenfalls eingeschränkt. Googles Vorstoß fällt in eine Zeit, in der die Konkurrenten eher zugemacht haben: Anthropic und OpenAI beschränkten ihre stärksten Cyber-Modelle auf ausgewählte Partner und blockierten Anfang Dezember ihren Spitzenmodellen die Arbeit an weit verbreiteter Verschlüsselung, nachdem eigene Tests Lücken darin gezeigt hatten. Mehr als 300 Kryptografie-Forscher, unter ihnen Martin Hellman und Bruce Schneier, forderten in einem offenen Brief, diese Sperren zu heben. Google geht in die Gegenrichtung, öffnet aber auch nur einen Spalt.

Die Sperre ist der Punkt, an dem sich die Fachwelt in der Hacker-News-Diskussion festbeißt. Der Beitrag von Google kam dort auf 732 Punkte und 331 Kommentare. Ein Kommentar bringt es auf den Punkt: "It also seems like Google is still making it nearly impossible for anyone but large enterprises to access these capabilities, with the way these are locked behind Google Cloud and their partners." Ein anderer nennt die ganze Aufteilung Preisdiskriminierung: Wer zahlen kann, bekommt Zugang, der Rest schaut zu. Ein Gegenkommentar verteidigt die Stufen: Wenn man die größten Softwarehersteller zuerst ausstattet, werden pro freigegebenem Zugang die meisten Programme repariert.

Ein zweiter Strang der Diskussion ist unbequemer für die Frage, ob Titanium gegenüber offenen Modellen konkurrenzfähig ist. Ein Entwickler, der nach eigener Auskunft einen Benchmark für sein Sicherheitswerkzeug ZeroQuarry gebaut hat, legt eine Tabelle offener Modelle vor. Darin findet DeepSeek V4.1 Flash 90 Prozent der eingebauten Lücken, Kimi K3.1 Pro 92 Prozent, Mistral Large 4 84 Prozent. Unter den Lücken sitzen 26 Köder, also Stellen, die wie eine Lücke aussehen und keine sind; fast kein Modell fällt darauf herein. Die Kosten der vollständigen Läufe reichen von 8,49 Dollar für MiMo-V2.6-Pro bis 495,11 Dollar für Kimi K3.1 Pro. Das ist kein seriöser Vergleich mit Titanium, und die Tabelle ist eine Einzelmessung ohne Prüfung durch Dritte. Sie zeigt aber eine Größenordnung, die in Googles Ankündigung nicht vorkommt: Lückensuche ist mit offenen Modellen deutlich billiger zu haben.

Für Google hängt an Titanium auch das Geschäftsmodell. Wiz gehört seit März zu Alphabet und war der teuerste Zukauf der Firmengeschichte; Titanium soll Wiz' Red Agent antreiben, einen automatischen Tester, der gerade in einer privaten Vorschau läuft. Analysten von Wells Fargo erwarten, dass die Ausgaben für Sicherheits-KI bis 2031 um das Sechsfache steigen, schrieb CNBC. Das Modell dient damit auch dem Zukauf: Es ist das erste Produkt, das Alphabet aus Wiz heraus verkauft.

::: warnung
In keiner Zahl der Ankündigung steht, wie viele Fehlalarme Titanium produziert. Ein Modell, das Lücken findet, aber nicht sicher bewertet, erzeugt Arbeit statt Sicherheit, und die Triage-Last interessiert Sicherheitsteams mehr als die Trefferquote. Auch die Verteilung der Schweregrade der hundert Zero-Days nennt Google nicht. Dazu kommt die Zugangsfrage: Einzelne Sicherheitsforscher ohne Konzern im Rücken kommen nicht hinein, wie mehrere Kommentare unter der Ankündigung bestätigen.
:::

## Was heißt das praktisch

Für Unternehmen mit eigener Sicherheitsabteilung ist die erste Frage nicht mehr, welches Modell, sondern wer sie hineinlässt. Der Weg führt über Google Cloud und das Fairwind-Programm, dessen Kriterien auf einer eigenen Seite stehen. Wiz' Red Agent verspricht mehr Reichweite, ist aber noch in privater Vorschau. Wer mit CodeMender arbeitet, kann Titanium ab den kommenden Wochen mitbenutzen, ohne es selbst anzusteuern. Einen Zugang ohne Freigabe nennt Google nicht.

Für kleinere Firmen und Einzelentwickler bleibt es kompliziert. Mehrere Kommentare unter der Ankündigung wünschen sich dasselbe wie bei Anthropic: ein Abo für unabhängige Sicherheitsforschung mit eigenem Zugang. Google nennt zwar einen Preis pro Token, verlangt aber zuerst die Freigabe. Auf die Frage, wie eine Einzelperson da hineinkommt, antwortet der Beitrag nicht.

Wer die Zahlen verfolgen will, hat drei Beobachtungspunkte. Erstens, ob ein unabhängiger Lauf die 92,2 Prozent auf SEC-bench Pro und die 0,3 Prozent beim Prompt-Injection-Test bestätigt; Repro-Berichte hat Google nicht veröffentlicht. Zweitens, ob Titanium als nächstes in Produkten auftaucht, die tatsächlich jeder kaufen kann, etwa über Wiz. Und drittens, was die ersten unabhängigen Vergleiche mit offenen Modellen zeigen. Denn die Lückensuche, die Google sich mit Titanium auf die Fahne schreibt, lässt sich mit DeepSeek, Kimi und GLM in Ansätzen heute schon nachspielen.

## Quellen

- Google DeepMind, Raluca Ada Popa: "Advancing frontier cyber defense with Gemini Titanium", 16.12.2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/
- TechCrunch, Lucas Ropek: "Google launches Titanium, its first dedicated frontier cyber model", 16.12.2026: https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/
- CNBC: "Google launches its most powerful cyber AI model as rival labs weigh hacking risks", 16.12.2026: https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html
- Hacker News, Diskussion zu Gemini Titanium, 16.12.2026: https://news.ycombinator.com/item?id=50921547
- Hacker News, Kommentar von r1ch zum Zugang, 16.12.2026: https://news.ycombinator.com/item?id=50923670
- Hacker News, Kommentar mit der ZeroQuarry-Messtabelle, 16.12.2026: https://news.ycombinator.com/item?id=50924514
