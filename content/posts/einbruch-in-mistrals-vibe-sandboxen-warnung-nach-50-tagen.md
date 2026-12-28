---
title: "Einbruch in Mistrals Vibe-Sandboxen: Die Warnung kam nach 50 Tagen"
slug: "einbruch-in-mistrals-vibe-sandboxen-warnung-nach-50-tagen"
date: 2026-12-28
time: "17:04"
status: published
tags: [news, sicherheit, agenten, llm, mistral]
summary: "Mistral hat am 24. Dezember Kunden informiert, dass ein unbekannter Dritter auf Vibe-Sandboxen vom 3. und 4. November zugegriffen hat. In den Arbeitsräumen von Vibe Code und Vibe Work können Quellcode, Dateien, Sitzungsverläufe und Zugangsdaten gelegen haben; Mistral kann nicht sagen, was kopiert wurde. Zwischen Anlegen und Warnung lagen 50 bis 51 Tage, eine öffentliche Mitteilung gab es am Montag nicht. Betroffene sollen alle Zugangsdaten widerrufen."
source_url: "https://www.heise.de/news/Mistral-bestaetigt-Cyberangriff-auf-isolierte-Cloud-Umgebungen-von-Vibe-11572604.html"
source_name: "heise online"
lang: de
---

## TL;DR

- Mistral AI hat am 24. Dezember betroffene Kunden per E-Mail informiert, dass ein unbekannter Dritter auf eine begrenzte Zahl von Vibe-Sandboxen zugegriffen hat. Getroffen hat es ausschließlich Umgebungen, die am 3. und 4. November 2026 erstellt wurden und während des Angriffs liefen.
- Die Sandboxen gehören zu Vibe Code und Vibe Work. Dort delegieren Nutzer Programmieraufgaben und Dokumentverarbeitung an {{Agent}}en; in den temporären Arbeitsräumen liegen dabei {{Quellcode}} aus angebundenen GitHub-Projekten, hochgeladene Dateien und der Verlauf der Sitzung.
- Mistral kann nicht sagen, welche Daten in den Räumen lagen oder was der Angreifer kopiert hat. Betroffene sollen alle Zugangsdaten widerrufen, die dort gelegen haben könnten, und ihre Konten auf verdächtige Aktivität prüfen.
- Zwischen der Erstellung der Sandboxen und der Warn-E-Mail lagen 50 bis 51 Tage. Wann der Einbruch bemerkt wurde, wie viele Kunden betroffen sind und wie der Angreifer hineinkam, nennt das Unternehmen nicht.
- Mistral bestätigte den Vorfall am Sonntag gegenüber der Nachrichtenagentur AFP. Eine öffentliche Sicherheitsmitteilung stand am Montag weder im Trust Center noch auf der Seite der Sicherheitshinweise.
- Es ist der zweite in diesem Jahr bekannt gewordene Vorfall bei Mistral. Im Mai hatten Angreifer Pakete des Unternehmens-SDK über die Supply-Chain-Kampagne Mini Shai-Hulud verändert.

## Was ist passiert

Am 24. Dezember, an Heiligabend, hat Mistral AI betroffene Kunden per E-Mail über einen Vorfall in seiner Cloud-Infrastruktur informiert. Die Untersuchung habe „unbefugten Zugriff durch einen nicht identifizierten Dritten auf eine begrenzte Zahl von Vibe-Sandboxen bestätigt, die am 3. und 4. November 2026 erstellt wurden“, zitiert die französische Sicherheitsseite Cyberattaque.org aus dem Schreiben. Nur {{Sandbox}}en, die während des Angriffs aktiv waren, seien erreichbar gewesen; vorher oder danach angelegte Räume nicht ([Cyberattaque.org](https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe)).

Vibe ist Mistrals Assistent für Programmierung und Büroarbeit. Für eine Aufgabe startet der Dienst eine Sandbox in der {{Cloud}}: einen temporären, abgeschotteten Rechner, in dem der Assistent Dateien bearbeitet, Code ausführt und auf Ressourcen zugreift, die der Nutzer freigegeben hat. Vibe Code und Vibe Work leben von dieser Umgebung. Wer dort ein GitHub-Repository anbindet, hat Teile seines Quellcodes in dem Raum.

Genau das macht die Warnung heikel. Mistral schreibt, es könne nicht genau sagen, welche Daten in den einzelnen Sandboxen lagen und was tatsächlich kopiert wurde. Je nach Nutzung komme Quellcode aus GitHub-Repositories infrage, hochgeladene Dateien und der Inhalt samt Verlauf von Vibe-Sitzungen mit den persönlichen oder geschäftlichen Informationen darin. Als größtes Risiko gelten Zugangsdaten, die dort abgelegt waren, etwa Passwörter, {{API}}-Schlüssel oder Anmelde-Token ([BleepingComputer](https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach)).

Das wiegt schwerer als die Dateien selbst. Ein gültiger Schlüssel aus einer Mistral-Sandbox öffnet womöglich Systeme, die weit außerhalb der Mistral-Cloud liegen: Repositories, andere Cloud-Konten, interne Dienste. Mistral rät Betroffenen deshalb, alle Zugangsdaten zu widerrufen, die in den betroffenen Umgebungen gelegen haben könnten, neue zu erzeugen und die eigenen Konten auf verdächtige Aktivitäten zu prüfen.

Ein Sprecher sagte BleepingComputer, der Vorfall betreffe „einen sehr kleinen Teil unserer Infrastruktur“. Der Zugriff sei innerhalb von Stunden eingedämmt, gestohlene Zugangsdaten widerrufen und alle betroffenen Umgebungen stillgelegt worden. Man habe eine unabhängige Untersuchung mit den zuständigen Behörden durchgeführt, welche, sagt das Unternehmen nicht. Gegenüber der Nachrichtenagentur AFP bestätigte Mistral den Vorfall am Sonntag ([The Next Web](https://thenextweb.com/news/mistral-vibe-sandbox-security-incident), [SecurityWeek](https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users)).

{{zeitleiste:mistral-vibe-vorfall}}

Auffällig ist der Abstand. Zwischen dem Anlegen der Sandboxen und der E-Mail lagen 50 bis 51 Tage, wie Cyberattaque.org nachgerechnet hat; Heise spricht von über sieben Wochen ([heise online](https://www.heise.de/news/Mistral-bestaetigt-Cyberangriff-auf-isolierte-Cloud-Umgebungen-von-Vibe-11572604.html)). Wann das Sicherheitsteam den Einbruch bemerkte und wie lange die Zuordnung der Betroffenen dauerte, ließ Mistral offen. Zahlen nennt das Unternehmen ebenfalls keine: nicht die Zahl der betroffenen Privat- und Geschäftskunden, nicht die Datenmenge, nicht die Herkunft des Angreifers. In der E-Mail, die auf Französisch und Englisch verschickt wurde, steht keine geografische Eingrenzung; Meldungen von Betroffenen tauchten in Spanien und in Foren wie Reddit auf.

::: warnung
Bekannt ist der Zugriff auf eine begrenzte Zahl von Sandboxen vom 3. und 4. November. Unbekannt ist, ob Daten kopiert wurden, wie viele Konten betroffen sind und wie der Angreifer hineinkam. Die E-Mail ist deshalb keine Bilanz, sondern eine Warnung, die den schlimmsten Fall durchspielt, weil der Anbieter die Frage nach dem tatsächlich Abgeflossenen nicht beantworten kann.
:::

Öffentlich dokumentiert hat Mistral den Vorfall nicht. Am Montag stand weder im Trust Center noch auf der Seite mit den Sicherheitsmitteilungen etwas dazu, wie The Next Web und SecurityWeek übereinstimmend berichten ([The Next Web](https://thenextweb.com/news/mistral-vibe-sandbox-security-incident)).

Es ist nicht der erste Vorfall beim Pariser Unternehmen in diesem Jahr. Im Mai bestätigte Mistral einen Einbruch in ein System zur Code-Verwaltung, den BleepingComputer der Supply-Chain-Kampagne Mini Shai-Hulud zurechnet; die Erpressergruppe TeamPCP hatte signierte Pakete für den npm-Paketmanager von TanStack und Mistral mit fremdem Code versehen. Damals erklärte Mistral, gehostete Dienste, verwaltete Nutzerdaten und die Forschungs- und Testumgebungen seien nicht betroffen gewesen ([BleepingComputer](https://www.bleepingcomputer.com/news/security/teampcp-hackers-advertise-mistral-ai-code-repos-for-sale/)).

## Warum zählt es

Der Vorfall fällt in eine Serie. Cyberattaque.org hat zwischen Oktober und November Zugriffe auf Railway, Trigger.dev und Fireworks AI dokumentiert; bei Fireworks waren auch Notion und Cursor betroffen. Das Sicherheitsunternehmen Wiz hat die Welle Black October genannt und als Ziel den Diebstahl von Zugangsdaten und Geheimnissen ausgemacht. Einen technischen Zusammenhang zum Fall Mistral belegen die Berichte nicht; gemeinsam sind ihnen der Zeitraum und die Bauart der Systeme.

Denn die Arbeitsumgebungen von Coding-Agenten sind zu Orten geworden, an denen viele Geheimnisse zusammenliegen. Ein {{Agent}} braucht Zugriff auf ein Repository, auf einen Paketindex, auf eine Datenbank, also landen Schlüssel und Token in genau dem Raum, den er benutzt. Wer diesen Raum übernimmt, muss nicht ins Kernnetz des Anbieters vordringen; er nimmt mit, was darin liegt.

Mistral ist dabei besonders exponiert. Das Unternehmen positioniert sich als europäische Alternative zu OpenAI, Google und Anthropic. Bei der Finanzierungsrunde im September wurde es mit rund 21 Milliarden Euro bewertet. Die Deutsche Telekom kündigte im November eine Beteiligung von 100 Millionen Euro an, und Mistral eröffnete eine Niederlassung in München ([heise online](https://www.heise.de/news/Mistral-bestaetigt-Cyberangriff-auf-isolierte-Cloud-Umgebungen-von-Vibe-11572604.html)). Ein Vorfall, dessen Umfang der Anbieter selbst nicht kennt und den er nach sieben Wochen still per E-Mail meldet, trifft die Eigenschaft, mit der die Firma wirbt.

Die Richtung des Angriffs ist außerdem keine Einbahnstraße. Dass Angreifer selbst Sprachmodelle einsetzen, hat CrowdStrike Anfang Dezember an drei Einbrüchen in die Open-Source-Software Apereo CAS beschrieben, bei denen ein Bediener nur an Phasengrenzen eingriff ([Drei Einbrüche in fünf Tagen](/drei-einbrueche-in-fuenf-tagen-jeder-schneller-als-der-letzte.html)). Die Vorfälle bei den KI-Plattformen zeigen die andere Richtung: Angriffe auf die Werkzeuge, mit denen Modelle arbeiten.

## Was heißt das praktisch

Wer Vibe Code oder Vibe Work am 3. oder 4. November benutzt hat, sollte das Postfach prüfen, auch den Spam-Ordner, und alle Zugangsdaten widerrufen, die damals in einer Sandbox gelegen haben könnten: GitHub-Token, Cloud-Schlüssel, Zugänge zu Paketindizes. Material, das nach dem 4. November mit Vibe geteilt wurde, gilt nach Angaben von Mistral als nicht betroffen. Wer an diesen beiden Tagen keine Sandbox gestartet hat, dürfte nach derzeitigem Kenntnisstand nicht betroffen sein.

Die längere Lehre betrifft den Umgang mit Agenten-Räumen. Wer einen Agenten an ein Repository lässt, sollte ihm einen Schlüssel geben, der nur dieses Repository und nur für wenige Stunden gilt, nicht einen Kontoschlüssel für alles. Für Firmen heißt das, Arbeitsumgebungen für Agenten wie angreifbare Rechner zu behandeln: mit Zugriffslisten, Ablaufdatum, Protokoll und einer Liste der Geheimnisse, die darin überhaupt erlaubt sind.

Wer wissen will, ob das eigene Konto betroffen ist, bleibt vorerst auf die Auskunft des Unternehmens angewiesen. Eine öffentliche Mitteilung, eine FAQ oder eine Zuordnung der betroffenen Umgebungen gab es am Montag nicht.

::: methode
Grundlage sind die E-Mail von Mistral an betroffene Kunden vom 24. Dezember und die Stellungnahme des Unternehmens. Die E-Mail zitiert Cyberattaque.org laut einer Kopie, die der Redaktion vorliegt; BleepingComputer und heise haben denselben Wortlaut. Eine eigene Mitteilung von Mistral liegt nicht vor, die Seite mit den Sicherheitsmitteilungen war am Montag leer.
:::

## Quellen

- Cyberattaque.org, „Cyberattaque : Mistral AI confirme une intrusion dans Vibe“, 27.12.2026: https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe
- BleepingComputer, „Mistral AI discloses breach, asks users to rotate credentials“, 28.12.2026: https://www.bleepingcomputer.com/news/security/mistral-ai-urges-vibe-sandbox-users-to-rotate-creds-after-breach/
- heise online, „Mistral bestätigt Cyberangriff auf isolierte Cloud-Umgebungen von Vibe“, 28.12.2026: https://www.heise.de/news/Mistral-bestaetigt-Cyberangriff-auf-isolierte-Cloud-Umgebungen-von-Vibe-11572604.html
- SecurityWeek, „Mistral AI Discloses Security Breach Affecting Vibe Users“, 28.12.2026: https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users
- The Next Web, „Mistral confirms security incident hit Vibe sandboxes in early November“, 28.12.2026: https://thenextweb.com/news/mistral-vibe-sandbox-security-incident
- TechRadar, „Mistral reveals security incident hit AI vibe sandboxes“, 28.12.2026: https://www.techradar.com/pro/security/we-cannot-confirm-precisely-what-data-was-present-mistral-reveals-security-incident-hit-ai-vibe-sandboxes
- BleepingComputer, „TeamPCP hackers advertise Mistral AI code repos for sale“, Mai 2026: https://www.bleepingcomputer.com/news/security/teampcp-hackers-advertise-mistral-ai-code-repos-for-sale/
