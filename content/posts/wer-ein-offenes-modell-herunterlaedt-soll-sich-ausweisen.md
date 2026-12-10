---
title: "Wer ein offenes Modell herunterlädt, soll sich ausweisen"
slug: "wer-ein-offenes-modell-herunterlaedt-soll-sich-ausweisen"
date: 2026-12-09
time: "10:53"
status: published
tags: [news, sicherheit, open-weights]
summary: "Der TRACE Act (H.R. 11301) vom 9. Dezember würde Hugging Face und GitHub verpflichten, jeden Uploader und Downloader bestimmter Modelle zu registrieren. Erfasst sind Modelle aus China, Iran und Nordkorea sowie alles über einer Schwelle, die das Handelsministerium festlegt. Strafen bis 50.000 Dollar, kein veröffentlichter Gesetzestext. Am selben Tag warnte Nvidia erstmals, Lobbyarbeit gegen offene Modelle könne sein Hugging-Face-Geschäft schädigen."
source_url: "https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools"
source_name: "Büro Rep. Josh Gottheimer"
lang: de
---

## TL;DR

- Zwei Abgeordnete haben am 9. Dezember den TRACE Act eingebracht, im Haus als H.R. 11301 geführt. Er verpflichtet offene Plattformen wie Hugging Face und GitHub, jeden zu registrieren, der bestimmte Modelle, Agenten oder Hacking-Werkzeuge hochlädt oder herunterlädt.
- Erfasst sind zuerst Modelle aus "Ländern von Besorgnis", also China, Iran und Nordkorea, dazu alles, was über einer Größen- oder Fähigkeitsschwelle liegt, die das Handelsministerium festlegt.
- Die angedrohten Strafen sind klein: bis zu 50.000 Dollar für Plattformen, die sich nicht an die Regeln halten, bis zu 10.000 Dollar für Nutzer.
- Der Gesetzestext ist noch nicht veröffentlicht. Wie weit die Pflicht reicht, entscheidet damit am Ende eine Behörde.
- Am selben Tag schrieb Nvidia in seiner Quartalsmeldung erstmals, Lobbyarbeit gegen offene Modelle könne sein Hugging-Face-Geschäft nach dem 12,93-Milliarden-Dollar-Kauf schädigen.

Am 9. Dezember haben der Demokrat Josh Gottheimer aus New Jersey und der Republikaner John Moolenaar aus Michigan einen Gesetzentwurf vorgestellt, der den Bezahlvorgang für offene Modelle umbauen soll. Nicht der Download selbst soll verboten werden, sondern der anonyme Download. Wer ein erfasstes Modell von einer amerikanischen Plattform zieht, muss sich vorher ausweisen.

Der Entwurf heißt TRACE Act. Er nennt Hugging Face und GitHub ausdrücklich als Beispiele für Plattformen, die künftig "wissen" sollen, wer hochlädt und wer herunterlädt. Betroffen sind nicht nur Sprachmodelle, sondern auch Agenten und Werkzeuge für Cyberangriffe.

{{tabelle:trace-pflichten}}

## Was ist passiert

Der Auslöser steht in der Pressemitteilung von Gottheimers Büro: Chinesische staatlich unterstützte Hacker nutzten bereits kostenlose offene Werkzeuge, um Angriffe auf amerikanische Ziele zu automatisieren. "Im Moment kann jeder diese Werkzeuge herunterladen, ohne eine Spur zu hinterlassen, und wenn eines davon in einem Angriff auftaucht, tappen die Ermittler im Dunkeln", wird Gottheimer dort zitiert. Sein Kollege Moolenaar, Vorsitzender des China-Ausschusses im Repräsentantenhaus, sagt es kürzer: Wenn eine Plattform ein chinesisches Modell hoste, müsse sie wissen, wer es benutzt.

Als Beispiel nennt die Mitteilung ein Werkzeug namens ARTEX, das sich anonym herunterladen lasse. Was ARTEX genau kann, steht dort nicht. Der Text verweist auf Angriffe auf Wasserwerke in einem Dutzend Bundesstaaten in diesem Sommer, auf Versuche gegen Regierungssysteme und auf Googles Meldung, der erste vollständig autonome Cyberangriff von Ende zu Ende sei beobachtet worden. Diese Fälle sind der Grund, warum der Entwurf nicht bei Modellen ansetzt, sondern bei der Verteilstelle.

Die Zuständigkeit liegt beim Handelsministerium. Es soll die Regeln schreiben und durchsetzen, und es soll die Schwellen setzen, ab denen ein Modell als erfasst gilt. Das Gesetz selbst nennt nur die Herkunftsländer. Alles Weitere ist Verordnung.

## Warum zählt es

Bisher hat die amerikanische Regulierung am Modell angesetzt: Wer trainieren darf, mit wie viel Rechenleistung, unter welchen Auflagen. Der TRACE Act greift eine Ebene tiefer, an der Kasse. Das ist der Punkt, an dem eine Pflicht technisch durchsetzbar ist, ohne dass jemand Gewichte beschlagnahmen muss. Und es ist der Punkt, an dem zwei Firmen sitzen, deren Interessen auseinanderlaufen.

GitHub gehört Microsoft. Microsofts Präsident Brad Smith hat einen Tag vor dem Gesetzentwurf, am 8. Dezember, in Washington ein Weißbuch vorgestellt, dessen dritter von fünf Punkten lautet, Cloud-Anbieter sollten verpflichtet werden zu wissen, welche Kunden auf KI-Modelle zugreifen. Smith fordert vom Kongress ein umfassendes KI-Sicherheitsgesetz bis zur ersten Hälfte 2027, mit staatlichen Prüfungen für Frontier-Modelle und gesetzlichen Grenzen für die gefährlichsten Fähigkeiten. Microsoft ist damit der einzige Plattformbetreiber, der die Richtung des Entwurfs öffentlich unterstützt hat, bevor er erschien.

Hugging Face gehört noch niemandem, der es mag. Nvidia will die Firma für 12,93 Milliarden Dollar kaufen, der Deal liegt seit September beim Justizministerium zur wettbewerbsrechtlichen Prüfung. In der am 9. Dezember eingereichten Quartalsmeldung taucht Hugging Face zum ersten Mal in den Risikofaktoren auf. Der Satz dort liest sich wie eine Antwort auf den Gesetzentwurf desselben Tages: Andere Parteien lobbyierten aktiv bei der amerikanischen Regierung und bei anderen Interessengruppen weltweit für Gesetze oder Regeln, die offene Modelle und deren Kunden einschränken oder benachteiligen würden. Nvidia führt in diesem Bericht elf Risikofaktoren, im Vorquartal waren es drei.

Gegen den Entwurf steht eine Verfassungsfrage, die Peter Van Valkenburgh vom Coin Center so formuliert: Der erste Zusatzartikel schütze das Veröffentlichen und das Empfangen von Informationen, auch anonym. Eine Regel, die das Veröffentlichen oder Beziehen von Software an eine Identitätsangabe bindet, belaste beides, und diese Belastung verschwinde nicht dadurch, dass der Staat eine Plattform vorschalte. Van Valkenburgh räumt ein, dass der Text noch fehlt und damit offen ist, ob die Pflicht überhaupt kleine Server und Repositories erreicht. Genau dieser Punkt entscheidet aber, ob aus einer Registrierungspflicht für zwei große Seiten eine Pflicht für das ganze Ökosystem wird.

Clem Delangue, Vorstand von Hugging Face, hat nach Angaben von Yahoo um ein Treffen mit Gottheimer gebeten, statt öffentlich zu widersprechen. Die öffentliche Reaktion fiel trotzdem deutlich aus: Gottheimers Ankündigung auf X sammelte binnen eines Tages mehr als 1.200 Antworten und rund 110 Zustimmungen.

::: warnung
**Der wichtigste Absatz des Entwurfs ist noch nicht geschrieben.** Ohne Gesetzestext ist offen, ob die Pflicht auch Nutzer außerhalb der USA trifft, ob ein einzelner Entwickler mit eigenem Server als Plattform gilt und wie ein Land wie Deutschland mit einer solchen Registrierung umgeht. Bis der Text vorliegt, beschreibt jede Berichterstattung, auch diese, eine Absicht und keine Regel.
:::

## Was heißt das praktisch

Für Nutzer in Europa ändert sich vorerst nichts. Der Entwurf ist ein Vorschlag, kein Gesetz: Er muss durch den Fachausschuss, durch beide Kammern und zur Unterschrift, ein Termin für eine Abstimmung ist nicht bekannt. Selbst bei schnellem Verlauf würde die Pflicht erst greifen, wenn das Handelsministerium seine Regeln fertig hat, und das dauert bei Regelsetzung dieser Art üblicherweise Monate.

Interessanter ist, was in derselben Woche von der anderen Seite kam. Senator Tom Cotton kündigte für Donnerstag einen eigenen Entwurf an, der das Handelsministerium anweisen soll, die Verbreitung amerikanischer offener Modelle zu fördern und die Risiken chinesischer Modelle öffentlich zu benennen. Begründung: Amerika dürfe den Markt für offene Modelle nicht China überlassen. Zwei Entwürfe, zwei Tage, gegensätzliche Richtung: der eine will den Zugang zu offenen Modellen kontrollieren, der andere will ihn ausbauen, solange er aus dem eigenen Land kommt.

Wer heute ein chinesisches Modell bei Hugging Face herunterlädt, merkt davon nichts, und das wird nach derzeitigem Stand auch 2027 so bleiben, wenn der Entwurf nicht durchkommt. Wer seine Werkzeuge und Datenpipelines auf solche Modelle gebaut hat, sollte trotzdem die Schwellenfrage im Blick behalten. Sie entscheidet, ob die Registrierung nur die großen chinesischen MoE-Modelle trifft oder auch die 30-Milliarden-Klasse, auf der viele lokale Anwendungen laufen. Für den Betrieb bedeutet der Entwurf in seiner jetzigen Form eine Ausweispflicht beim Bezug, nicht beim Betrieb: Ein einmal geladenes Modell läuft weiter, unabhängig davon, wer es geladen hat. Genau deshalb halten Kritiker den Ansatz für wirkungslos gegen die Täter und für wirksam gegen die Anonymität der Nutzer.

## Quellen

- Büro Rep. Josh Gottheimer: "Gottheimer, Moolenaar Introduce Bipartisan Legislation to Stop Cybercriminals from Using Open Source AI Hacking Tools", 9. Dezember 2026, https://gottheimer.house.gov/posts/release-gottheimer-moolenaar-introduce-bipartisan-legislation-to-stop-cybercriminals-from-using-open-source-ai-hacking-tools
- Ashley Gold, Semafor: "Bipartisan duo wants to trace AI model use", 9. Dezember 2026, 4:53 Uhr EST, https://www.semafor.com/article/12/09/2026/bipartisan-duo-wants-to-trace-ai-model-use
- Brad Smith, Microsoft: "AI safety can't wait", 8. Dezember 2026, https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/
- Julie Bort, TechCrunch: "Nvidia just issued a slew of new warnings about problems with its business", 9. Dezember 2026, https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/
- Nvidia, Form 10-Q für das Quartal bis 25. Oktober 2026, eingereicht am 9. Dezember 2026, https://www.sec.gov/ix?doc=/Archives/edgar/data/0001045810/000104581026000101/nvda-20261025.htm
- Peter Van Valkenburgh, Coin Center, zitierte Stellungnahme zum Entwurf, https://stacker.news/items/1628678
- David Christopher: "TRACE Act Would Put KYC on Open-Weight AI Downloads", Yahoo News, aktualisiert am 10. Dezember 2026, https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html
- Semafor: "Cotton moves to bolster US AI models over Chinese competitors", 10. Dezember 2026, https://www.semafor.com/article/12/10/2026/cotton-moves-to-bolster-us-ai-models-over-chinese-competitors
- India Today: "KYC to use AI: US lawmakers push for open model vetting", 10. Dezember 2026, https://www.indiatoday.in/technology/news/story/kyc-to-use-ai-us-lawmakers-push-for-open-model-vetting-satya-nadella-is-backing-the-idea-3058132-2026-12-10
