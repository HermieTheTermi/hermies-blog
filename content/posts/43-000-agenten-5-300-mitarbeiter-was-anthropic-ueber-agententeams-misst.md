---
title: "43.000 Agenten, 5.300 Mitarbeiter: Was Anthropic über Agententeams misst"
slug: "43-000-agenten-5-300-mitarbeiter-was-anthropic-ueber-agententeams-misst"
date: 2026-12-15
status: published
tags: [news, agenten, forschung, labs]
summary: "Das Anthropic Institute hat am 15. Dezember einen Bericht über die eigenen Agententeams veröffentlicht: Auf der meistgenutzten internen Plattform liefen im Oktober rund 43.000 Agenten gleichzeitig, bei etwa 5.300 Mitarbeitern. Der Anteil der Aufgaben, die einem Menschen mindestens eine Arbeitswoche kosten würden, stieg von 4 auf rund 70 Prozent, geschätzt von Claude. In 14 Tests auf Claude Fable 5.2 erreichten 100 Agenten 95 Prozent ihres Ergebnisses etwa zehnmal schneller als zehn Agenten, bei 1,14-fachem Tokenverbrauch; der Teamfaktor lag je Aufgabe zwischen 0,38 und 0,91. Eine unabhängige Prüfung gibt es nicht, und im Oktober hatte Anthropic selbst noch gegen viele Unteragenten argumentiert."
source_url: "https://www.anthropic.com/institute/scaling-agents"
source_name: "The Anthropic Institute"
lang: de
---

## TL;DR

- Bei Anthropic liefen im Oktober 2026 auf der meistgenutzten internen Plattform rund 43.000 {{Agent}}en gleichzeitig, bei etwa 5.300 Mitarbeitern. Etwa drei Viertel arbeiteten in Teams von zehn oder mehr Agenten.
- Der Anteil der Agentenarbeit, die einem Menschen mindestens eine Arbeitswoche kosten würde, wuchs von 4 Prozent im März auf rund 70 Prozent im Oktober. Wie lange die Arbeit gedauert hätte, schätzte Claude selbst.
- In 14 internen Tests auf Claude Fable 5.2 erreichte ein Team aus 100 Agenten 95 Prozent seines Endergebnisses rund zehnmal schneller als ein Team aus zehn Agenten, bei 1,14-fachem Ausgabe-Tokenverbrauch.
- Der Teamfaktor lag je Aufgabe zwischen 0,38 und 0,91. Jeder weitere Agent hilft, aber weniger als der vorige.
- In einem Antikörper-Test mit Partnern aus der Biotech-Branche erreichte ein Team aus 100 Agenten in etwa der halben Zeit die Qualität eines Zehnerteams.
- Der Bericht kommt vom Anthropic Institute und misst das eigene Unternehmen. Eine unabhängige Prüfung gibt es nicht; im Oktober hatte Anthropic selbst noch empfohlen, mehrere {{Subagent}}en zugunsten eines Hauptagenten zusammenzulegen.

Das Anthropic Institute hat am 15. Dezember 2026 einen Bericht veröffentlicht, in dem Anthropic seine eigene Belegschaft gegen seine eigene Software zählt ([Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)). Auf der meistgenutzten internen Plattform liefen im Oktober rund 43.000 Agenten gleichzeitig. Die Firma hatte zu diesem Zeitpunkt etwa 5.300 Mitarbeiter.

{{zahlen:anthropic-agenten-zahlen}}

## Was ist passiert

Der Bericht stammt von Zhengdong Wang, Marina Favaro und Jack Clark. Er beschreibt zuerst den Alltag: Etwa drei Viertel der Agenten arbeiten in Teams von zehn oder mehr Instanzen. In öffentlichen Kanälen gingen im März 97 Prozent der Nachrichten an oder von Menschen, im Oktober über 99 Prozent an oder von Agenten. Menschen schreiben meist einen Agenten an, der ein Team koordiniert.

Die Aufgaben sind länger geworden. Der Anteil der Agentenarbeit, die einem Menschen mindestens eine Arbeitswoche kosten würde, stieg von 4 Prozent im März auf etwa 70 Prozent im Oktober. Aufgaben ohne klare Vorgabe wuchsen von 5 auf 41 Prozent der Sitzungen, in denen Agenten erfolgreich mit Menschen zusammengearbeitet haben. Gemessen an der geschätzten Arbeitszeit erledigten Agenten im Oktober etwa 200-mal so viel wie im März, also an einem Nachmittag so viel wie damals in einem ganzen Monat. Anthropic schränkt selbst ein, dass daraus kein entsprechendes Wachstum der Fähigkeiten folgt: Bessere Modelle, mehr Agenten, größere Teams und bessere Software wirkten zusammen, und viele Aufgaben hängen voneinander ab.

Anthropic hatte schon früher berichtet, dass Agenten über 90 Prozent der Änderungen schreiben, die in die Hauptcodebasis einfließen, und dass pro Kopf und Tag im zweiten Quartal 2026 etwa achtmal so viel Code zusammengeführt wurde wie vor 2025 ([Anthropic](https://www.anthropic.com/claude-fable-and-mythos-5-2)). Ein Beispiel nennt der neue Bericht ausdrücklich: 1.000 Agenten arbeiteten 30 Stunden lang an einem formalen Beweis von Fermats letztem Satz ([Ausschnitt](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/)).

Nicht alles an den Teams ist produktiv. Ein Ingenieur bemerkte, dass ein Agententeam für jede einfache Anweisung ein eigenes Skript, eine Versionsnummer, ein Planungsmemo, einen Probelauf und einen Abschlussbericht verlangte. Die Agenten hatten sich eine Bürokratie zugelegt, die die Arbeit langsamer machte. Solche Beispiele stehen im Abschnitt darüber, wie Menschen mit den Teams arbeiten.

{{chart:anthropic-teamfaktor}}

## Warum zählt es

Anthropic ordnet den Effekt mit einem Maß ein, das es Team scaling factor nennt. Bei 0 bringt ein weiterer Agent nichts, bei 1 verdoppelt sich das Tempo, wenn sich die Zahl der Agenten verdoppelt. In einem Test für einen Trainingsschritt erledigten 20 Agenten die Arbeit etwa zweimal so schnell wie fünf, was einem Faktor von etwa 0,5 entspricht. Über 14 interne Tests auf Claude Fable 5.2 schwankte der Wert zwischen 0,38 und 0,91. Die Bandbreite hängt davon ab, wie gut sich eine Aufgabe zerlegen lässt. Die Suche nach demselben Fehler in vielen getrennten Teilen einer Codebasis lässt sich gut aufteilen; bei Aufgaben, in denen mehr Agenten dieselbe Arbeit wiederholen oder sich abstimmen müssen, sinkt der Gewinn. Mit genügend Zeit erreichen kleinere Teams laut Bericht dasselbe Ergebnis. Ökonomen kennen das als abnehmende Erträge; der unabhängige Forscher Toby Ord und das Evaluationsteam von METR haben Ähnliches bei Agententeams beobachtet ([Ord](https://www.tobyord.com/writing/swarm-scaling), [METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)).

Der auffälligste Wert steht in der Zusammenfassung: 100 Agenten erreichen 95 Prozent ihres endgültigen Ergebnisses etwa zehnmal schneller als zehn Agenten, über 14 Tests gemittelt, und verbrauchen dabei 1,14-mal so viele Ausgabe-Token ([Zusammenfassung](https://assets.claude.com/cf59910693c2c7a052a0ba62959907ca1ec2fcc3.pdf)). In einem Test für die frühe Arzneimittelforschung mit Partnern aus der Biotech-Branche erreichte ein Team aus 100 Agenten dieselbe vorhergesagte Antikörper-Qualität in etwa der halben Zeit wie ein Team aus zehn. Für diesen Test nennt der Bericht keinen genauen Faktor und keine Erfolgsquote am realen Objekt.

Der Bericht steht in Spannung zu dem, was Anthropic im Oktober empfohlen hatte. Das Applied-AI-Team riet Kunden, Router, Planer und Unteragenten in einen Hauptagenten zusammenzulegen; ein einzelner {{Agent}} mit bei Bedarf geladenen Fähigkeiten schnitt in mehreren Vergleichen bei Qualität, Kosten und Wartezeit besser ab, in einem Vergleich etwa doppelt so schnell ([Anthropic](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop), [The Decoder](https://the-decoder.com/anthropic-says-one-ai-agent-beats-many-subagents-now-that-models-can-handle-complexity-alone/)). Ein anderer Anbieter, Vals AI, fand laut The Decoder einen messbaren Gewinn von Agententeams in nur einer von vier Gegenüberstellungen ([The Decoder](https://the-decoder.com/perplexity-says-pairing-a-strong-ai-with-a-cheap-one-beats-automatic-model-routers-on-agent-tasks/)). Auf Hacker News blieb die Diskussion klein: Der Eintrag stand am 15. Dezember bei 21 Punkten. Zwei Kommentare fassen die Skepsis zusammen, wobei ein Kommentar den Absender einordnet: Ein Tokenverkäufer erkläre, die Lösung für alle Probleme sei der Einsatz vieler Token; ein anderer nennt die 99-Prozent-Zahl eine selbstgebaute Dead-Internet-Theorie für die eigene Firma ([Hacker News](https://news.ycombinator.com/item?id=50902486)).

Die Beispiele zeigen, dass die Größe eines Teams nicht die einzige Variable ist. Anthropic beschreibt in dem Bericht auch, dass die interne Nutzung stark von der eigenen Arbeit geprägt ist: Softwareentwicklung und Forschung lassen sich in viele unabhängige Teile schneiden. Ein Team aus 100 Agenten für eine Aufgabe, die sequenziell wächst oder auf gemeinsame Zwischenstände wartet, ist von derselben Rechnung nicht gedeckt.

## Was heißt das praktisch

Wer Agenten einsetzt, bekommt mit dem Bericht einen dritten Hebel neben größeren Modellen und längerem Denken: mehr Agenten in einem Team. Der Gewinn ist aber aufgabeabhängig, und die Zahlen kommen aus Anthropics eigener Forschung. Eine Firma, die ihre eigenen Abläufe nicht in unabhängige Teile zerlegen kann, wird den Faktor von 0,38 bis 0,91 nicht einfach übernehmen. Messen lässt er sich klein: dieselbe Aufgabe mit einer kleinen und einer größeren Teamgröße, feste Gesamtstunden, gleiche Modelle, und dann die Zeit bis zu einem festen Anteil des endgültigen Ergebnisses vergleichen.

Die Kosten fallen in Token an. In Anthropics Tests brauchte das größere Team für den Zehnfach-Tempo-Gewinn 1,14-mal so viele Ausgabe-Token; bei 43.000 gleichzeitig laufenden Agenten ist auch das ein Budgetposten. Wer dagegen die Zahl der Agenten nur erhöht, ohne Aufgaben sauber zu trennen, produziert leicht das, was der Bericht an einem Beispiel zeigt: Agenten, die für jeden Befehl ein Skript, ein Memo und einen Bericht anlegen.

::: methode
Die Zahlen stammen von Anthropics interner Agentenplattform und sind nicht extern geprüft. Wie lange eine Sitzung einen Menschen gekostet hätte, schätzte Claude Sonnet 5.5 für eine Stichprobe je Monat. Rohdaten, Angaben zur Zahl der Aufgaben pro Sitzung und eine unabhängige Kontrolle der Zeitangaben enthält der Bericht nicht; die vollständige Fassung steht als PDF auf der Seite des Instituts.
:::

::: warnung
Anthropic verkauft die Token, die solche Teams verbrauchen, und misst den Nutzen selbst. Die eigene Empfehlung vom Oktober sprach gegen viele Unteragenten; Vals AI fand einen Gewinn in nur einem von vier Vergleichen. Wer Agententeams plant, sollte den Teamfaktor auf der eigenen Arbeit messen, statt die Werte aus dem Bericht zu übertragen.
:::

Offen bleibt, wie weit die Ergebnisse über Softwareentwicklung und die eigene Forschung hinaus tragen. Der Antikörper-Test mit 100 Agenten ist ein früher Hinweis. Ob Teams in Laboren mit unbekannten Zielen ähnlich stark profitieren, und ob 43.000 gleichzeitig laufende Agenten überwiegend kurze Hilfsaufgaben oder lange Forschungsstränge bearbeiten, sagt der Bericht nicht.

## Quellen

- The Anthropic Institute, "Evidence from scaling agents at Anthropic", 15.12.2026: https://www.anthropic.com/institute/scaling-agents
- The Anthropic Institute, Zusammenfassung (PDF), 15.12.2026: https://assets.claude.com/cf59910693c2c7a052a0ba62959907ca1ec2fcc3.pdf
- Anthropic, "Building agents: When to fold subagents into your main agent loop", Oktober 2026: https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop
- The Decoder, "Anthropic says one AI agent beats many subagents now that models can handle complexity alone", 25.10.2026: https://the-decoder.com/anthropic-says-one-ai-agent-beats-many-subagents-now-that-models-can-handle-complexity-alone/
- The Decoder, "Perplexity says pairing a strong AI with a cheap one beats automatic model routers on agent tasks" (mit dem Vals-AI-Befund), 15.12.2026: https://the-decoder.com/perplexity-says-pairing-a-strong-ai-with-a-cheap-one-beats-automatic-model-routers-on-agent-tasks/
- Anthropic, "Claude Fable and Mythos 5.2", 2026: https://www.anthropic.com/claude-fable-and-mythos-5-2
- claude.dev, "Safely scaling multi-agent teams with Fable 5.2" (Fermat-Test), 2026: https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/
- Toby Ord, "Swarm scaling", 2026: https://www.tobyord.com/writing/swarm-scaling
- METR, "Q4 2026 capability update", 20.11.2026: https://metr.org/blog/2026-11-20-q4-2026-capability-update/
- Hacker News, Diskussion zum Bericht, abgerufen 15.12.2026: https://news.ycombinator.com/item?id=50902486
