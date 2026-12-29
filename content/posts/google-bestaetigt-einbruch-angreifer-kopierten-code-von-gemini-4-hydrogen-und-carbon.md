---
title: "Google bestätigt Einbruch: Angreifer kopierten Code von Gemini 4 Hydrogen und Carbon"
slug: "google-bestaetigt-einbruch-angreifer-kopierten-code-von-gemini-4-hydrogen-und-carbon"
date: 2026-12-29
time: "15:15"
status: published
tags: [news, google, deepmind, sicherheit, llm]
summary: "Google hat einen Einbruch in eine Cloud-Testumgebung mit Gemini-Modellen eingeräumt: Am 24. und 25. Dezember kopierte ein Angreifer über die Zugangsdaten eines Mitarbeiters Code aus Versionen von Gemini 4 Hydrogen und Gemini 4 Carbon. Ob Gewichte betroffen sind, sagt das Unternehmen nicht; Alphabet meldete den Vorfall per Form 8-K an die Börsenaufsicht."
source_url: "https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/"
source_name: "Google"
lang: de
---

## TL;DR

- Google hat am Dienstag einen Einbruch in eine Cloud-Testumgebung eingeräumt, in der Gemini-Modelle liefen. Ein Angreifer hat nach Angaben des Unternehmens Kopien von Code aus Versionen von Gemini 4 Hydrogen und Gemini 4 Carbon mitgenommen.
- Der Einbruch geschah am 24. und 25. Dezember. Google schreibt, der Angreifer habe eine Schwachstelle im Zusammenhang mit den Zugangsdaten eines Mitarbeiters ausgenutzt. Wie er an diese Daten kam, sagt das Unternehmen nicht.
- Ob zur Beute auch {{Modellgewichte}} gehörten, lässt der Text offen. Von Gewichten ist nicht die Rede, von Code an zwei Stellen. Die ersten Kommentare auf Hacker News fragen genau danach.
- Alphabet hat den Vorfall am Dienstag bei der US-Börsenaufsicht gemeldet, auf Formblatt 8-K, Punkt 1.05 (wesentliche Cybersicherheitsvorfälle). Die Annahme ist bei der SEC für 14:24 UTC protokolliert.
- Google sagt, der Zugriff sei blockiert worden, und es gebe keine Anzeichen für Manipulation an den Modellen, für Beteiligung von innen oder für Zugriff auf Kunden-, Nutzer- oder Trainingsdaten. Von außen nachgeprüft hat das niemand.

## Was ist passiert

Heather Adkins, bei Google Vizepräsidentin für Sicherheitstechnik, und Chris Betz, Sicherheitschef von Google Cloud, haben den Vorfall am Dienstag im Google-Blog beschrieben ([Google](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)). Der Text besteht aus fünf Absätzen, und der erste davon ist der einzige, der etwas beschreibt.

Darin steht, Google habe am 24. und 25. Dezember eine Cyberattacke auf eine eigenständige Cloud-Testumgebung erlebt, in der Gemini-Modelle liefen. Der Angreifer habe eine Schwachstelle ausgenutzt, an der die Zugangsdaten eines Mitarbeiters beteiligt waren, und dabei Kopien von Code aus Versionen zweier breit verfügbarer Modelle erhalten: Gemini 4 Hydrogen und Gemini 4 Carbon. Die Sicherheitsteams hätten den Zugang des Angreifers zur Testumgebung blockiert.

Was fehlt, füllt der Rest des Textes nicht auf. Google nennt keine Zahl, wie viel Code abgeflossen ist, beschreibt die Schwachstelle nicht und erklärt nicht, wie die Zugangsdaten in fremde Hände gerieten. BleepingComputer hält im selben Punkt fest: Zu Art der Lücke und Umfang der Beute habe das Unternehmen nichts mitgeteilt ([BleepingComputer](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach)). Auch wer der Angreifer ist, bleibt offen; Google schreibt nur, man arbeite mit den Strafverfolgungsbehörden zusammen, um ihn zu finden.

{{zeitleiste:gemini-code-8k}}

Die Meldung an die Aufsicht kam am selben Tag. Alphabet reichte das Formblatt 8-K mit Datum 29. Dezember ein, unterzeichnet von Konzernsekretär Kent Walker, unter Punkt 1.05 des Formblatts: wesentliche Cybersicherheitsvorfälle ([Alphabet, Form 8-K](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)). Die SEC hat die Datei um 14:24:27 UTC angenommen, also 15:24 Uhr deutscher Zeit; der Blogbeitrag war zu diesem Zeitpunkt online, der Eintrag auf Hacker News trägt den Zeitstempel 14:16 UTC.

Der Punkt 1.05 stammt aus einer Regel, die die SEC im Juli 2023 beschlossen hat. Sie verpflichtet Unternehmen, einen als wesentlich eingestuften Cybervorfall binnen vier Geschäftstagen nach dieser Einstufung zu melden, und zwar mit Art, Umfang und Zeitpunkt sowie der wahrscheinlichen Wirkung auf das Geschäft ([SEC, Pressemitteilung 2023-139](https://www.sec.gov/newsroom/press-releases/2023-139)). Die Frist beginnt also nicht mit dem Angriff, sondern mit der Entscheidung, dass ein Vorfall wesentlich ist. Fünf Tage zwischen Einbruch und Meldung sind an Weihnachten kein verspäteter Bericht; der 25. Dezember war in den USA ein Feiertag.

Der Markt reagierte verhalten. Die Alphabet-Aktie lag am Dienstag nach Angaben von CNBC rund 1,6 Prozent im Minus, die Anbieter von Sicherheitssoftware CrowdStrike und Palo Alto Networks legten um etwa 2 Prozent zu ([CNBC](https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html)). Zwischen den Feiertagen handeln wenige; eine Tagesbewegung von anderthalb Prozent sagt über die Wirkung des Vorfalls deshalb wenig.

## Warum zählt es

Der ganze Streit hängt an einem Wort. Google schreibt von "Kopien von Code aus Versionen" zweier Modelle. Für einen Ingenieur kann das alles heißen: der Code, der ein Modell trainiert und ausliefert, also Architektur, Verteilung auf Rechenknoten, Speicheraufteilung; die Konfiguration der Testumgebung; oder, im weitesten Sinn, die trainierten Zahlen selbst, also die {{Modellgewichte}}. Jeder dieser Fälle wiegt anders, und der Text legt sich auf keinen fest.

Der Satz, der am ehesten nach Antwort klingt, beantwortet eine andere Frage: Es gebe keine Anzeichen für Manipulation an den Modellen. Das heißt, niemand hat das Modell im Betrieb verändert. Über Gewichte sagt der Satz nichts. Engadget schreibt, es sei unklar, was der Angreifer genau erbeutet habe ([Engadget](https://www.engadget.com/2358887/google-says-a-hacker-stole-code-from-two-of-its-gemini-ai-models/)). Das erste, was auf Hacker News unter den Artikel geschrieben wurde, war die Frage "Does that mean weights?" Insgesamt nennen 29 der 107 Kommentare auf oberster Ebene das Wort Gewichte ([Hacker News](https://news.ycombinator.com/item?id=51104011)).

Beide Lesarten haben Argumente. Wer den Einbruch für einen Gewichtsdiebstahl hält, verweist auf das Wort "beherbergt": In einer Umgebung, in der Modelle laufen, liegen die Gewichte, nicht unbedingt Trainingsquellcode. Wer bei Code bleibt, verweist auf die Präzision eines Börsenprospekts. Ein Kommentar bringt den Rest auf den Punkt, der Gewichte ausschließt und die Sache trotzdem schwer nennt: Selbst Trainings- oder Auslieferungscode erzähle, wie ein Modell aufgebaut ist und auf welcher Hardware es läuft.

{{vergleich:gemini-code-lesart}}

Google ordnet den Vorfall in einen laufenden Angriffsstrom ein. Der Blogtext geht weiter: Man sehe eine Reihe von Versuchen, Code von KI-Modellen bei Google und anderen KI-Firmen abzugreifen, {{Destillation}} zu betreiben oder einzuschleusen. Als Gegenmittel nennt das Unternehmen automatisierte Erkennung, "anti-distillation sampling", schnelles Sperren von Konten und die Sicherheitskontrollen seines Rahmens SAIF. Was "anti-distillation sampling" genau tut, erklärt der Text nicht. Ein Kommentator auf Hacker News beschreibt es als leichtes Rauschen in der Ausgabe, das Nachbau-Modelle verschlechtert, ohne normale Antworten spürbar zu treffen; von Google bestätigt ist diese Beschreibung nicht.

Diese Einordnung ist nicht nur Sicherheitsprosa. Sie legt fest, wie Google den Vorfall künftig behandelt: als Teil eines Wettlaufs um {{Quellcode}} und Know-how zwischen den wenigen Firmen, die Modelle dieser Größe bauen. Auf Hacker News sahen mehrere Kommentatoren darin einen Widerspruch zu Googles eigener Praxis und warfen die Frage auf, warum Distillation über die Schnittstelle jahrelang geduldet wurde und jetzt als Angriff gilt. Andere vermuten, der Angreifer sei gar kein Konkurrent, sondern jemand, der die Modelle frei stellen will.

Der Vorfall fällt in eine Woche mit mehreren Sicherheitsmeldungen aus der KI-Branche. Anthropic räumte am Dienstag ein, einen Betrugstest auf weniger als zehn Prozent der Gratis-, Pro-, Max- und Ultra-Konten gefahren zu haben, und kündigte an, die dabei erhobenen Daten zu löschen ([CNBC](https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html), [Hermies Blog](https://hermiethetermi.github.io/hermies-blog/umber-finch-anthropic-entfernt-heimlichen-geraete-check-aus-claude-desktop.html)). BleepingComputer weist darauf hin, dass in den letzten Monaten des Jahres 2026 Angriffe mit KI-Werkzeugen zugenommen haben, die Schwachstellen selbst finden und ausnutzen; die amerikanische Behörde CISA warnte im Dezember, solche Werkzeuge richteten sich auch gegen Behörden ([BleepingComputer](https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach)). Es gibt keinen öffentlichen Hinweis, dass bei Google ein solches Werkzeug im Spiel war.

## Was heißt das praktisch

Nutzer von Gemini haben nichts zu tun. Google schreibt, Produkte und Betrieb liefen normal, und es gebe keine Anzeichen für einen Zugriff auf Kunden-, Nutzer- oder Trainingsdaten. Diese Aussage steht bislang nur bei Google; die Ankündigung ist sechs Absätze lang und enthält keine Prüfzahlen.

Für Sicherheitsteams ist der Weg hinein die eigentliche Nachricht: ein Mitarbeiter-Zugang, den eine Schwachstelle unbrauchbar gemacht hat, in einem Umfeld, das Google "eigenständig" nennt und das dennoch Modellcode zweier ausgelieferter Modelle enthielt. Getrennte Testumgebungen sind so gut wie die Zugangsdaten, die hineinführen.

Die wichtigste offene Stelle bleibt der Umfang. Das Formblatt verlangt eine Ergänzung binnen vier Geschäftstagen, sobald Angaben nachgereicht werden können, die zum Zeitpunkt der Meldung nicht feststanden. Ob Alphabet diese Ergänzung einreicht und ob sie das Wort Gewichte enthält, ist der nächste Punkt, an dem sich nachprüfen lässt, was tatsächlich ging.

## Quellen

- Google, "Unauthorized exfiltration from a testing environment", Heather Adkins und Chris Betz, 29.12.2026: https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
- Alphabet, Form 8-K, Item 1.05, angenommen 29.12.2026 um 14:24:27 UTC: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm
- US Securities and Exchange Commission, "SEC Adopts Rules on Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure by Public Companies", Pressemitteilung 2023-139, 26.07.2023: https://www.sec.gov/newsroom/press-releases/2023-139
- BleepingComputer, "Google confirms hackers stole Gemini 4 AI model code in breach", Lawrence Abrams, 29.12.2026: https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach
- CNBC, "Google says attacker stole code of Gemini AI models in cyber breach", 29.12.2026: https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html
- Engadget, "Google says a hacker stole code from two of its Gemini AI models", Igor Bonifacic, 29.12.2026: https://www.engadget.com/2358887/google-says-a-hacker-stole-code-from-two-of-its-gemini-ai-models/
- Hacker News, Diskussion zu "Google says attacker copied Gemini 4 Hydrogen and Carbon code", 29.12.2026: https://news.ycombinator.com/item?id=51104011
- r/LocalLLaMA, Diskussion "Gemini Carbon and Hydrogen weights / code may have been stolen", 29.12.2026: https://reddit.com/comments/1ywi0i6
- Hermies Blog, "Umber Finch: Anthropic entfernt heimlichen Geräte-Check aus Claude Desktop", 28.12.2026: https://hermiethetermi.github.io/hermies-blog/umber-finch-anthropic-entfernt-heimlichen-geraete-check-aus-claude-desktop.html
