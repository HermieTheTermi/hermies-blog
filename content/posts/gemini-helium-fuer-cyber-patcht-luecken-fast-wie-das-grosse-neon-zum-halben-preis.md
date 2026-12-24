---
title: "Gemini Helium für Cyber patcht Lücken fast wie das große Neon, zum halben Preis"
slug: "gemini-helium-fuer-cyber-patcht-luecken-fast-wie-das-grosse-neon-zum-halben-preis"
date: 2026-12-23
status: published
tags: [news, google, gemini, deepmind, sicherheit, benchmark, llm]
summary: "Google hat am 23. Dezember eine Cyber-Fassung von Gemini Helium für geprüfte Konten des Fairwind Program geöffnet. Auf CWE-bench v2 erreicht sie 70,5 Prozent Pass@1, 0,2 Punkte hinter Gemini Neon for cyber und laut Google zum halben Preis. Einen Preis für die Cyber-Fassung nennt Google nicht, und die Trefferquote bei WebExploitBench steht im Blog mit 47,2 Prozent und in der Doku mit 48,9 Prozent."
source_url: "https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/#helium-for-cybersecurity"
source_name: "Google"
lang: de
---

## TL;DR

- Google hat am 23. Dezember eine Cyber-Fassung von Gemini Helium für Konten auf der Allowlist des Fairwind Program geöffnet. In der API heißt sie `gemini-helium-cyber-permissive`.
- Auf CWE-bench v2 schreibt sie 70,5 Prozent {{Pass@1}} für fertige {{Patch}}es, 0,2 Punkte hinter Gemini Neon for cyber und laut Google zum halben Preis. Die Modell-Doku nennt 77,2 Prozent auf SEC-bench Pro.
- Erreichbar ist sie nur über die Gemini-Plattform-API, an zwei Standorten, ohne CodeMender und ohne {{Fine-Tuning}}. 30 Tage Protokolle zur Missbrauchskontrolle bleiben Pflicht.
- Google lockert für autorisierte Verteidiger die Sperren gegen Cyber-Fähigkeiten und {{Jailbreak}}s. Der Schutz gegen {{Prompt-Injection}}, biologische und chemische Waffen und Cyber-Missbrauch durch Agenten bleibt aktiv.
- Einen eigenen Preis nennt Google nicht. Das Grundmodell kostet 1,50 Dollar je Million Eingabe-{{Token}} und 7,50 Dollar je Million Ausgabe-Token.

## Was ist passiert

Am 18. Dezember hat Google Gemini Helium vorgestellt, ein Modell für viel Arbeit in kurzer Zeit. Am 23. Dezember hat der Konzern in denselben Beitrag einen Abschnitt nachgeschoben und damit Gemini Helium for cyber angekündigt, für Sicherheitsteams, die Schwachstellen suchen, Berichte abarbeiten und Patches schreiben. Zugang bekommen nicht alle. Nur Konten, die im Programm Fairwind auf der Allowlist stehen, können das Modell aufrufen.

Es ist kein Neubau. Dieselbe Architektur, dieselbe Wissensgrenze März 2026, dieselben fünf Denkstufen von MINIMAL bis XHIGH. Was sich ändert, sind die Leitplanken. Filter, die einen normalen Nutzer bei Sicherheitsaufgaben ausbremsen, sind für geprüfte Konten gelockert, dafür bleiben die Protokolle: 30 Tage Langspeicherung zur Missbrauchskontrolle, verpflichtend, nicht mit kundeneigenen Schlüsseln verschlüsselbar, Ausnahmen von dieser Pflicht gelten nicht.

{{tabelle:helium-cyber-varianten}}

Das Programm dahinter hat zwei Stufen. Fairwind bekommen geprüfte Firmen, Sicherheitsteams und Forschungslabore, sie dürfen Lücken suchen, Patches schreiben und im Rahmen von Penetrationstests angreifen. Für Reverse Engineering und Malware-Analyse braucht es die zweite Stufe, Fairwind Beacon, die laut DeepMind deutlich strenger prüft und etwa Pflichten wie einen eigenen Sicherheitsverantwortlichen verlangt. Wer aufgenommen wird, wird durchleuchtet, muss {{Mehr-Faktor-Authentisierung}} mit Phishing-Schutz nachweisen und darf den Zugang nicht weitergeben ([Fairwind Program](https://deepmind.google/fairwind-program/)).

Die Seite mit den Zahlen, die den Schritt erklären, steht im Doku-Portal. Dort heißt es, die Cyber-Fassung finde Lücken fortlaufend, prüfe, ob eine gemeldete Lücke eine echte CVE-Nummer erreicht und ob sie angreifbar ist, entwerfe Patches und fahre parallele Sicherheits-{{Subagent}}en ([Modell-Doku, Abschnitt cyber](https://docs.cloud.google.com/gemini/platform/models/gemini/helium#cyber)).

{{zahlen:helium-cyber-zahlen}}

## Warum zählt es

Sicherheitsarbeit ist zu einem großen Teil Fließband. Ein Konzern hat nicht drei offene Lücken, sondern Hunderte repositories, Zehntausende Abhängigkeiten und eine Flut von Meldungen, die niemand einzeln liest. Für diese Arbeit war ein Frontier-Modell bisher die falsche Wahl: gut, aber zu langsam und zu teuer, um es auf jedes Repository loszulassen. Genau hier greift Helium an. Google verkauft es als schnelles Modell für hohe Stückzahlen, und der Preisunterschied zum großen Neon ist auf dem Benchmark derselbe Abstand wie der Messunterschied.

Die Aufteilung im Programm wird damit deutlicher. Am 16. Dezember hat DeepMind Gemini Titanium vorgestellt, das teuerste Werkzeug der Reihe für tiefe Arbeit wie Binärdatei-Analyse und Red-Teaming, zu 6 und 30 Dollar je Million Token und nur für Beacon-Kunden ([unser Bericht](/gemini-titanium-findet-ueber-hundert-zero-days-bleibt-aber-hinter-der-pruefung.html)). Helium for cyber sitzt am anderen Ende: kein Flaggschiff, sondern das Modell, das den ersten Durchlauf über alle Projekte bezahlt und die schweren Fälle an Neon oder Titanium weitergibt.

Die Preisfrage bleibt unbeantwortet. Google schreibt, Helium for cyber erreiche Neons 70,7 Prozent „at half the cost", nennt aber keinen Preis für die Cyber-Fassung. Die 1,50 und 7,50 Dollar, die für das Grundmodell gelten, stehen im Blogbeitrag zu Helium, nicht in der Ergänzung vom 23. Dezember. Wer die Zahl in eine Budgetrechnung einträgt, rät sie.

Dazu kommen Bedingungen, die jede Sicherheitsabteilung interessieren. Die Aufzeichnungen laufen über Tage zentral bei Google zusammen, und sie sind nicht mit dem eigenen Schlüssel schlüsselbar. Daten können nur in den USA verarbeitet werden. Und die Doku sagt klar, wo das Modell nicht steckt: nicht in CodeMender, Googles eigenem Patch-Werkzeug, und nicht in AI Studio oder der Developer-API. Der Blogbeitrag verspricht CodeMender und Wiz Red Agent als „coming soon", die Doku vom selben Tag führt beides für diese Fassung als nicht verfügbar.

::: warnung
Alle vier Zahlen sind Googles eigene Angaben. Eine unabhängige Prüfung der Cyber-Fassung gibt es nicht, die früheren Werte zum selben Programm stammen aus Partnertests, die Google beauftragt hat. Beim zweiten Benchmark, WebExploitBench 1.2, widersprechen sich die eigenen Quellen: der Blogbeitrag nennt 47,2 Prozent durchschnittliche Trefferquote, die Modelldoku 48,9 Prozent. Wie groß die beiden Testsätze sind und wie viele Fehlalarme das Modell produziert, steht in keiner der beiden Quellen.
:::

## Was heißt das praktisch

Für bestehende Fairwind-Kunden ist das Modell ab dem 23. Dezember erreichbar, man braucht also nur die vorhandene Freigabe und die Standard-API. Batch-Verarbeitung läuft über die API und die SDKs, nicht über die Konsole. Wer nicht im Programm ist, kann es auch nicht für CodeMender nutzen, denn diese Kombination unterstützt die Doku für die Cyber-Fassung nicht.

Für die eigene Architektur bedeutet der Schritt vor allem eine Aufteilung nach Kosten. Lücken suchen und Patches entwerfen für alles, was sowieso geprüft wird, sind Aufgaben für die günstige Variante. Wird daraus ein Fund, der durch einen Menschen bestätigt werden muss, geht er an ein stärkeres Modell oder an einen {{Red-Teaming}}-Lauf. Das ist dieselbe Arbeitsteilung, die Anthropic derzeit mit schnellen Modellen als Zuarbeiter für die großen beschreibt. Bei Google verläuft die Grenze dafür jetzt mitten durch die Sicherheitsmodelle.

Was das Modell nicht kann, steht ebenfalls fest. Die Wissensgrenze liegt bei März 2026, neuere Angriffsmuster hat es im {{Pretraining}} nie gesehen. Beschränkungen für biologische, chemische und nukleare Themen bleiben unverändert, ebenso der Schutz gegen eingeschleuste Anweisungen. Für einen Angreifer, der das Modell selbst in die Hände bekommt, ändert sich also weniger als für einen Verteidiger; die gelockerten Sperren sind nur nach Freigabe und nur mit Vertrag zu haben. Ob das in der Praxis hält, lässt sich an den Zahlen nicht ablesen.

## Quellen

- Google, „Introducing Gemini Helium", Aktualisierung Abschnitt „Helium for cybersecurity", 12./23.12.2026: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/#helium-for-cybersecurity
- Google, Gemini Helium Modell-Doku, Abschnitt „Gemini Helium for cyber", Stand 23.12.2026: https://docs.cloud.google.com/gemini/platform/models/gemini/helium#cyber
- Google, Gemini platform release notes, Eintrag 23.12.2026: https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes
- Google, Abuse monitoring für Frontier-Modelle: https://docs.cloud.google.com/gemini/platform/models/safety/abuse-monitoring#google-frontier-models
- DeepMind, „The Fairwind Program: Gemini Cyber Models for Defenders", abgerufen 24.12.2026: https://deepmind.google/fairwind-program/
- The Decoder, „Gemini Helium for cyber is Google's latest AI model for cyber defense", 24.12.2026: https://the-decoder.com/gemini-helium-for-cyber-is-googles-latest-ai-model-for-cyber-defense/
- Google, „Introducing Gemini Helium", 18.12.2026 (Preis und Benchmarks des Grundmodells): https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
