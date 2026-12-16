---
title: "Radiologie-KI schreibt 81 bis 96 Prozent der CT-Befunde mit einem schweren Fehler"
slug: "radiologie-ki-schreibt-81-bis-96-prozent-der-ct-befunde-mit-einem-schweren-fehler"
date: 2026-12-16
time: "12:02"
status: published
tags: [news, forschung, benchmark, llm]
summary: "Ein verblindeter öffentlicher Vergleich des Radiologen Mark Bekhit lässt acht Modelle vollständige CT-Befunde schreiben. Bei fünf getesteten Modellen trugen 81,4 bis 95,7 Prozent der 70 Befunde je Modell mindestens einen schweren klinischen Fehler; am besten schnitt GPT-6.3 Astra ab mit 13 fehlerfreien von 70. Auf schmalen Ja-Nein-Checklisten erreichten dieselben Modelle Werte um 0,86. Eine unabhängige Studie im American Journal of Roentgenology fand ähnliche Fehlerquoten bei einem 3D-Spezialmodell."
source_url: "https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/"
source_name: "RadAIBench"
lang: de
---

## TL;DR

- Ein verblindeter öffentlicher Vergleich lässt acht Modelle vollständige CT-Befunde schreiben. Bei fünf getesteten Modellen trugen 81,4 bis 95,7 Prozent der Befunde mindestens einen schweren klinischen Fehler.
- Am besten schnitt GPT-6.3 Astra ab: 13 von 70 Befunden kamen ohne schweren Fehler durch. Claude Fable 5.2 schaffte 8, GPT-6.2 Astra 7, Gemini 4 Neon 5, das auf 3D-CT spezialisierte 5-Milliarden-Parameter-Modell NV-Reason-CT 3 von 70.
- Auf denselben 70 CTs sahen die Modelle bei schmalen Ja-Nein-Checklisten deutlich besser aus: GPT-6.3 Astra erreichte eine Fläche unter der Kurve (AUC) von 0,860. Beim Lungenemphysem, einem klaren Befund, lag das beste Modell mit 0,665 nur knapp über dem Raten.
- Eine höhere Denkstufe half kaum. GPT-6.3 Astra kam von 11 auf 13 fehlerfreie Befunde, die drei anderen Frontier-Modelle blieben auf demselben Wert.
- Eine unabhängige Studie im American Journal of Roentgenology fand Ende November dieselbe Größenordnung: 62 Prozent der Befunde des 3D-Modells Merlin enthalten einen schweren handlungsrelevanten Fehler.
- Der Vergleich hat offene Punkte: kein menschlicher Vergleichsmaßstab, ein Sprachmodell als Richter und 48 Schichten als Kontaktbögen statt voller 3D-Daten.

Der Beitrag von Mark Bekhit stand am 16. Dezember mit 541 Punkten und rund 325 Kommentaren weit oben auf Hacker News ([Diskussion](https://news.ycombinator.com/item?id=50917761)). Bekhit ist Radiologe und Betreiber von RadAIBench, einem öffentlichen, verblindeten Vergleich für Radiologie-Modelle ([RadAIBench](https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/)). Die Seite veröffentlicht er selbst; ein Journal oder eine Fachgesellschaft steht nicht dahinter. Das Raster der Kernzahlen ist deshalb mit Vorsicht zu lesen.

{{zahlen:radiologie-ct-zahlen}}

## Was ist passiert

Der Kern des Vergleichs sind 70 CT-Studien: 30 native Brustkorb-CTs und 40 Notfall-CTs des Bauchraums. Jedes Modell bekam pro Fall 48 axiale Schichten, verpackt in zwölf Kontaktbögen zu je vier Bildern, und den Auftrag, einen vollständigen klinischen Befund zu schreiben, ohne das Original des Radiologen zu sehen. NVIDIAs auf 3D-CT spezialisiertes Modell NV-Reason-CT rechnete direkt auf dem vollen 3D-Volumen. Als Richter diente ein automatisches Verfahren auf Claude Opus 5.5, das jeden Entwurf mit dem Originalbefund verglich und nach verpassten handlungsrelevanten Beobachtungen, erfundenen Auffälligkeiten und falschen Ortsangaben suchte.

Das Ergebnis steht in einem scharfen Gegensatz zu den früheren Zahlen auf schmalen Checklisten. Auf sechs ja-nein-Fragen erreichte GPT-6.3 Astra einen AUC-Wert von 0,860, Claude Fable 5.2 einen von 0,830, GPT-6.2 Astra 0,827 und Gemini 4 Neon 0,794. Ein AUC-Wert von 1,0 bedeutet perfekte Trennung von Befund und Nichtbefund, 0,5 wäre Raten. Sobald dieselben Modelle einen freien Befund schreiben mussten, kippte das Bild.

{{chart:radiologie-ct-fehler}}

Die Fehlerquote lag je nach Modell zwischen 81,4 und 95,7 Prozent. Im Mittel fehlten 1,4 bis 1,9 handlungsrelevante Beobachtungen außerhalb der sechs-Punkte-Checkliste, dazu kamen 0,9 bis 2,1 erfundene Auffälligkeiten pro Befund. Auffällig schwach war das spezialisierte 3D-Modell: NV-Reason-CT kam auf 3 fehlerfreie von 70 Befunden, davon 3 von 30 auf den Brustkorb-CTs und 0 von 40 auf den externen Abdomen-CTs des Notfallkollektivs.

Bei einzelnen Befunden klafft die Lücke ebenfalls. Beim Lungenemphysem auf 30 Brustkorb-CTs bewegten sich alle Modelle zwischen 0,515 und 0,665, also zwischen Ratespiel und leichtem Vorsprung. Über alle sechs Testreihen hinweg kam GPT-6.3 Astra auf 0,867 und das offene MedGemma 2 auf 0,660. Starke Werte gab es dort, wo ein Befund eindeutig ist: Rund 90 Prozent der Frakturen auf Gliedmaßen-Röntgenbildern wurden von den besten Modellen gefunden, und bei klaren Auffälligkeiten wie Pleuraerguss oder vergrößertem Herzen schnitten die Modelle gut ab.

Ein zweiter Test in demselben Artikel betrifft die Diktiersprache. Sieben Spracherkennungssysteme wurden an 120 synthetischen, sauber gesprochenen Diktaten und an 42 echten, entkleideten Diktaten aus der Muskuloskelett-Radiologie gemessen, mit natürlichen Pausen und Selbstkorrekturen. Gezählt wurden klinisch gefährliche Fehler wie Seitenverwechslungen, umgedrehte Verneinungen, falsche Wirbelhöhen und Zahlendreher bei Maßen. Die Fehlerquote je 100 klinischer {{Token}} stieg bei echten Stimmen um das 2,8- bis 22,2-Fache. Am besten schlug sich Gemini 4 Neon mit 13,54 Fehlern, am schlechtesten Deepgram Nova-3 Medical mit 22,52.

## Warum zählt es

Im September 2016 sagte Geoffrey Hinton, man sollte keine Radiologen mehr ausbilden, weil KI diese Arbeit in fünf Jahren übernehmen werde. Zehn Jahre später steht die Übernahme noch aus. Der Vergleich von Bekhit ist der jüngste Versuch, den Abstand zwischen dem zu messen, was ein {{Benchmark}} zeigt, und dem klinischen Alltag. Hinton selbst hat die Prognose nach eigener Aussage später relativiert; er habe sich zu stark auf die Bildanalyse konzentriert, zitiert der Beitrag ihn.

Der Befund ist nicht allein. Lo und Kollegen von der University of Alberta untersuchten im November 2026 im American Journal of Roentgenology die vollständigen Befunde, die das abdominale CT-Grundlagenmodell Merlin von Stanford liefert ([PubMed](https://pubmed.ncbi.nlm.nih.gov/43084268/)). Bei 31 von 50 Befunden fanden sie einen schweren handlungsrelevanten Fehler, also 62 Prozent, darunter übersehene Metastasen und eine Darmperforation. Merlin arbeitet auf echten 3D-Volumina, nicht auf Kontaktbögen. Das nimmt dem wichtigsten Einwand gegen Bekhits Aufbau etwas Gewicht.

Die Diskussion auf Hacker News zeigt die Gegenpositionen. Ein Kommentator hält das Verfahren für unfair, weil die Modelle nicht für Radiologie trainiert sind ([Kommentar](https://news.ycombinator.com/item?id=50917908)). Ein anderer dreht die Lesart um: Der Sprung von 7 auf 13 fehlerfreie Befunde zwischen GPT-6.2 Astra und GPT-6.3 Astra sei beachtlich, auch ohne Radiologie-Training ([Kommentar](https://news.ycombinator.com/item?id=50918281)). Ein interventioneller Radiologe sieht einen praktischen Einwand: Radiologen haben frühere Aufnahmen und Vorbefunde zur Hand, und viele Untersuchungen sind Verlaufskontrollen; genau diese Vorgeschichte fehlte den Modellen ([Kommentar](https://news.ycombinator.com/item?id=50918958)). Er schreibt trotzdem, vor fünf Jahren habe KI keinen sinnvollen Röntgenbefund entworfen, heute gebe ein Frontier-Modell mit vollem DICOM eine realistische Einschätzung ab.

Der härteste Einwand richtet sich gegen den Vergleichsmaßstab. Die menschliche Zuverlässigkeit wurde nicht gemessen: kein Mensch hat dieselben 70 Fälle unter denselben Bedingungen befundet, und ein Kommentar nennt die Zahlen deshalb weitgehend bedeutungslos, weil die Fehlerquote der Menschen als Basis fehlt ([Kommentar](https://news.ycombinator.com/item?id=50918813)). Ein anderer verweist auf die Sensitivitäts- und Spezifitätswerte im Artikel und nennt sie für den Anfang beachtlich: 48,9 Prozent Sensitivität und 96,5 Prozent Spezifität beim Brustkorb-CT, 44,7 und 100 Prozent beim Abdomen ([Kommentar](https://news.ycombinator.com/item?id=50919282)). Ein weiterer Kommentar bringt die Spannung auf den Punkt: Wer das Ergebnis nicht akzeptiere, lasse sich von der Erwartung blenden, dass Sprachmodelle längst alles können ([Kommentar](https://news.ycombinator.com/item?id=50918382)).

## Was heißt das praktisch

Für Kliniken heißt die Messung: Ein allgemeines Sprachmodell mit Bildern ist kein vollwertiger Befundschreiber. Für eng umgrenzte Aufgaben wie Notfall-Triage, Vollständigkeitsprüfung oder erste Hinweise auf klare Befunde gibt es brauchbare Ergebnisse. Der Schritt zur eigenständigen Befundung ist damit nicht getan.

Wer selbst prüft, sollte drei Dinge mitnehmen, die in dem Vergleich fehlten oder stritten sind. Ein menschlicher Vergleichsmaßstab auf denselben Fällen, damit die Fehlerquote der Menschen daneben steht. Vorgeschichte und Vorbefunde, wie sie im Klinikalltag vorliegen. Und die Frage, ob die Bewertung durch ein Sprachmodell dieselben Fehler macht wie ein Mensch. Bekhit nennt die automatische Bewertung selbst als Grenze; er schreibt, sie sei nicht unfehlbar, und die Stichproben je Testreihe lägen bei 30 bis 120 Aufnahmen.

Der Beitrag endet nüchtern. Die texteigenen medizinischen Aufgaben bewältigen die Modelle gut, beim Zeichnen von Diagnosen aus Bildern seien sie noch weit von sicherer, selbstständiger Befundung entfernt. Bekhit will die Rangliste fortschreiben, während neue Modelle erscheinen.

::: methode
RadAIBench vergleicht acht Modelle an 356 Aufnahmen aus Röntgen, CT und MRT. Der CT-Teil umfasst 70 Fälle mit je 48 axialen Schichten in zwölf Kontaktbögen; das Spezialmodell NV-Reason-CT las das volle 3D-Volumen. Die Bewertung übernahm ein Sprachmodell (Claude Opus 5.5), wie bei allen übrigen Modellen mit hoher Denkstufe. Eine menschliche Vergleichsgruppe fehlt. Die Studie ist nicht von Fachleuten begutachtet, sondern ein öffentlich zugänglicher Vergleich einer Einzelperson.
:::

::: warnung
Die Aussage "KI scheitert in der Radiologie" ist zu grob. Geprüft wurden allgemeine Sprachmodelle und ein 3D-Spezialmodell, keine zugelassenen Screening-Systeme für einzelne Befunde wie Lungenknoten, und kein Mensch hat die Gegenprobe gemacht. In der Diskussion nennt ein interventioneller Radiologe eine Stärke, die in keinem Score steht: Mit voller DICOM-Datei gebe ein Modell heute bereits eine plausible Erstbewertung ab.
:::

## Quellen

- RadAIBench, Mark Bekhit, "Why impressive radiology AI scores fall apart on real CT reports", veröffentlicht 09.12.2026, Stand 15.12.2026: https://radaibench.org/articles/why-impressive-radiology-ai-scores-fall-apart-on-real-ct-reports/
- Lo PA, Photopoulos G, Ondrus M, Li M, "Clinical Errors Within Radiology Reports Generated Using the Merlin Abdominal CT Vision-Language Foundation Model", American Journal of Roentgenology, 25.11.2026: https://pubmed.ncbi.nlm.nih.gov/43084268/
- Hacker News, Diskussion zu RadAIBench, 16.12.2026: https://news.ycombinator.com/item?id=50917761
- Hacker News, Kommentar zur Trainingslücke, 16.12.2026: https://news.ycombinator.com/item?id=50917915
