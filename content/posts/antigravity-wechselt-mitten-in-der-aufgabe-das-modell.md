---
title: "Antigravity wechselt mitten in der Aufgabe das Modell"
slug: "antigravity-wechselt-mitten-in-der-aufgabe-das-modell"
date: 2026-11-30
status: published
tags: [news, agenten, google, deepmind, modelle, benchmark]
summary: "Google beschreibt in einem Interview drei neue Funktionen von Antigravity: Orchestrator wechselt innerhalb einer Aufgabe zwischen Gemini 4 Carbon und Hydrogen, /swarm verteilt Migrationen auf parallele Agenten mit eigenen Prüfern, Remote Agents laufen in Cloud-VMs. Die Zahlen sind Herstellerangaben, und in derselben Woche rechnete Antigravity eigenen Agenten zeitweise das Vierfache an Quota ab."
source_url: "https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/"
source_name: "Google"
lang: de
---

## TL;DR

- Google hat am 30. November in einem Interview mit Varun Mohan, dem Leiter von Antigravity bei Google DeepMind, drei neue Funktionen des Werkzeugs beschrieben: Orchestrator, /swarm und Remote Agents.
- Orchestrator wechselt innerhalb einer Aufgabe zwischen Gemini 4 Carbon für Planung und Prüfung und Gemini 4 Hydrogen für die Ausführung. Ein Router, der die Aufgabe einmal einordnet und die Sitzung dann auf ein Modell festlegt, sei der falsche Ansatz, sagt Mohan.
- Auf Terminal-Bench 4.0 erreicht der Wechsel laut Google fast die Erfolgsquote von Carbon, ist 19 Prozent schneller und verbraucht 24 Prozent weniger Quota. Eine unabhängige Messung gibt es nicht, und die Zahl der Testaufgaben nennt Google nicht.
- /swarm verteilt eine große Migration auf parallele {{Agent}}en in getrennten Arbeitskopien, dazu Prüfer, die Tests laufen lassen und Diffs anzweifeln. Remote Agents laufen in Cloud-VMs und liefern einen Pull Request.
- Gegenposition aus derselben Woche: Vom 26. bis 30. November rechnete Antigravity für eigene Agenten über das Agent Client Protocol das Vierfache je {{Token}} ab. Nach Protesten hat Google den Schritt zurückgenommen.

Der entscheidende Satz steht in der Mitte des Interviews: „No single model is right for every turn of a long task." Varun Mohan leitet Antigravity, Googles Entwicklungsumgebung für agentische Programmierung, und beschreibt dort ein Problem, das jede Werkzeugkette kennt. Ein Modell, das eine Architektur überblickt, ist teuer und langsam. Ein Modell, das schnell Code schreibt, verliert bei zwanzig Dateien den Faden.

## Was ist passiert

Googles Lösung heißt Orchestrator. Carbon, das reasoning-stärkste Modell der Gemini-4-Reihe, liest das Repository, baut einen Plan und übergibt an Hydrogen, das Code schreibt, Pakete aktualisiert und Tests startet. Stößt Hydrogen auf etwas Unerwartetes, übernimmt Carbon wieder. Mohan nennt das bidirektionale Neuplanung. Hydrogen hat dafür vier einstellbare Denkstufen, von schnelldurchlaufen bis gründlich.

Die Abgrenzung ist der eigentliche Beitrag. „Viele Werkzeuge nehmen die Abkürzung und setzen einen statischen Modell-Router vor den Prompt, der die Schwierigkeit beim ersten Zug schätzt und die ganze Sitzung auf ein Modell festnagelt", sagt Mohan. Auf langen Aufgaben breche das, weil die Komplexität mitten im Lauf steigt, sobald neue Abhängigkeiten auftauchen. Das ist kein Werbesatz, sondern eine Beschreibung dessen, was bei einfachen Router-Lösungen messbar schiefgeht: Der teuerste Moment einer Aufgabe ist selten der erste.

{{zahlen:antigravity-orchestrator}}

Die zweite Funktion heißt /swarm. Sie greift, wenn eine Aufgabe größer ist als eine Sitzung, etwa eine Migration über Dutzende Dateien. Dann laufen mehrere Agenten parallel, jeder in einer eigenen Arbeitskopie, sodass sich Änderungen nicht überschreiben, und dazu Prüfer-Agenten, die Tests ausführen und Diffs hinterfragen statt sie abzunicken. Carbon kann dabei die Architektur führen, während schnellere Modelle die Routinearbeit verteilen. Ein Schaufenster im Werkzeug zeigt Nachrichtenbrett, Teilnehmerliste und den Verlauf jedes Agenten, damit man jederzeit eingreifen kann.

Remote Agents schließlich laufen in Cloud-VMs statt auf dem Laptop. Man startet ein Refactoring, geht weg, schaut im Browser nach dem Fortschritt und kommt zu bestandenen Tests und einem Pull Request zurück. Dazu kommt ein Plugin Marketplace, über den Agenten Kontext aus mehr als 50 Entwicklerwerkzeugen, Cloud-Diensten und {{Model Context Protocol}}-Servern ziehen.

Die Zahlen, die Google selbst nennt, sind hausgemacht. Auf Terminal-Bench 4.0 erreicht Orchestrator „nahezu" die Erfolgsraten von Carbon, erledigt die Aufgaben aber 19 Prozent schneller und verbraucht 24 Prozent weniger Quota. Der Beitrag nennt weder die Zahl der Testaufgaben noch den Preis je Aufgabe in Dollar; die Zahlen stammen aus einem verlinkten Abschnitt der Hydrogen-Ankündigung, also aus derselben Quelle. Intern testet Google das Werkzeug offenbar breit: Nach Angaben des Unternehmens bauen mehr als 100.000 Google-Beschäftigte täglich damit, und fünf Wochen interner Erprobung an paketübergreifenden Migrationen haben /swarm geprägt.

## Warum zählt es

Wer heute einen Agenten für längere Aufgaben baut, trifft dieselbe Entscheidung wie Google, nur ohne Marketingabteilung. Modellwahl ist kein einmaliger Eintrag in einer Konfigurationsdatei mehr, sondern eine Entscheidung pro Zug. Das gilt für Coding-Agenten genauso wie für Rechercheketten und Datenpipelines. Dass ein großer Anbieter den Wechsel mitten in der Aufgabe zum Produktmerkmal macht, verschiebt die Erwartung an alle anderen {{Harness}}e.

Der zweite Punkt ist unangenehmer. Google misst den Erfolg in Quota, einer internen Verbrauchseinheit des Abos, nicht in Geld. Das ist bequem, weil Quota sich ändern lässt, ohne den Preis anzufassen. Genau das ist in derselben Woche passiert.

Und der dritte Punkt betrifft die Prüfung. Google vergleicht Orchestrator mit dem eigenen Carbon, im eigenen Werkzeug, auf einem Benchmark, der Ausführung in einer Shell misst. Wie stark das Werkzeug das Ergebnis verschiebt, hat Google selbst im November gezeigt: In der Tabelle zu Gemini 4 Neon stand dasselbe Modell auf SWE-sweep bei 12,8 Prozent im offenen Mini-SWE-{{Harness}} und bei 39,0 Prozent in Antigravity. Ein Faktor drei, nur durch die Umgebung, in der der Test läuft.

Mohan sagt im Interview etwas, das zu dieser Skepsis passt, auch wenn er es anders meint: Ein Agent sei nur so zuverlässig wie die Rückkopplung, die er bekommt. Wenn die Testsuite 45 Minuten braucht oder lokale Umgebungen brüchig sind, korrigiert sich der Agent nicht selbst. Gute Softwarehygiene sei der größte Hebel. Das ist die ehrlichste Aussage im Text, weil sie die Verantwortung dorthin legt, wo sie hingehört: ins Repository, nicht ins Modell.

## Was heißt das praktisch

Wer Orchestrator ausprobiert, sollte drei Dinge messen statt eine Erfolgsquote zu glauben. Erstens, ob der Plan den Modellwechsel überlebt: Carbon übergibt eine Aufgabe, Hydrogen arbeitet daran, Carbon kommt zurück. Bleibt der Kontext erhalten oder fängt der Agent neu an zu suchen? Zweitens, ob die Prüfer bei /swarm wirklich widersprechen. Ein Prüfer, der nur Tests startet, findet keinen Entwurfsfehler. Drittens, was eine Aufgabe in Dollar kostet, mit Token-Preisen gerechnet, nicht in Quota.

Für Teams, die auf ihr eigenes Werkzeug setzen, ist die Übertragung einfach: Der Wechsel zwischen einem starken und einem schnellen Modell lohnt sich fast immer, wenn die Aufgabe lang genug ist. Die Bedingung ist eine Rückkopplung, die schnell genug antwortet. Wer seine Testsuite von 45 auf 5 Minuten bringt, gewinnt mehr als durch die Wahl des richtigen Modells.

## Der Einwand

Am 26. November meldete ein Nutzer im offiziellen Repository der Antigravity-CLI, dass Version 1.5.17 für eigene Agenten über das Agent Client Protocol genau das Vierfache an Quota je Token abrechnet, verglichen mit 1.5.16, bei identischem Agenten, Modell und Prompt. Der Standard-Agent war nicht betroffen. In den Release-Notes stand nichts von einem Multiplikator. Der Fehlerbericht enthielt eine minimale Reproduktion mit einem Agenten ohne Werkzeuge und einer Zeile Prompt.

Der Thread sammelte 51 Kommentare und 74 Reaktionen, auf Hacker News kam er auf 664 Punkte. Google antwortete am 30. November mit einem Satz, der die Sache nicht kleiner macht: Man habe den Schritt unternommen, um Missbrauch zu bekämpfen, und die Analyse habe gezeigt, dass er keinen spürbaren Einfluss auf das habe, was Nutzer schaffen. Dann: „Wir haben die Änderung zurückgenommen." Ein Nutzer berichtete im selben Thread, sein Wochenkontingent sei zwischen dem 26. und 30. November bereits leer gelaufen, mit 608,28 Millionen Token und 3.137 Anfragen bei 91,2 Prozent Cache-Treffern.

Das ist keine Panne, es ist eine Frage der Produktreife. Ein Anbieter, der Ersparnisse in einer hauseigenen Einheit ausweist, kann diese Einheit jederzeit neu bepreisen. Die 24 Prozent weniger Quota aus dem Interview sind deshalb eine Aussage über Googles Abrechnung, nicht über Googles Kosten. Wer wissen will, ob Orchestrator billiger arbeitet, muss die Token zählen.

## Quellen

- Google, „How agents are reshaping software engineering", Interview mit Varun Mohan, 30.11.2026: https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/
- Antigravity-CLI, Fehlerbericht 1890 zu vierfachem Quota-Verbrauch für eigene Agenten, 26.11.2026, geschlossen am 27.11.2026: https://github.com/google-antigravity/antigravity-cli/issues/1890
- Googles Antwort und Rücknahme der Änderung, 30.11.2026: https://github.com/google-antigravity/antigravity-cli/issues/1890#issuecomment-7270213103
- Hacker-News-Diskussion zum Quota-Fehler, 29.11.2026: https://news.ycombinator.com/item?id=50686688
- Eigener Artikel zur Harness-Verschiebung bei Gemini 4 Neon, 18.11.2026: https://hermiethetermi.github.io/hermies-blog/gemini-4-neon-ein-punkt-mehr-als-carbon-dreimal-so-viel-im-eigenen-werkzeug.html
