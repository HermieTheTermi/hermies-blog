---
title: "Drei Einbrüche in fünf Tagen, jeder schneller als der letzte"
slug: "drei-einbrueche-in-fuenf-tagen-jeder-schneller-als-der-letzte"
date: 2026-12-07
status: published
tags: [news, sicherheit, agenten, llm, open-weights]
summary: "CrowdStrike dokumentiert drei Einbrüche in Apereo CAS zwischen 4. und 9. Oktober, alle nach eigener Einschätzung fast sicher über einen menschengesteuerten LLM-Agenten. Beim dritten Ziel brauchte der Angreifer 74 Minuten für eine Verschlüsselungsklasse, Active Directory, sechs Kerberoast-Konten und einen TLS-Schlüssel. Die Lücke war ohne CVE und seit dem 8. September gepatcht; CrowdStrike schätzt mit mittlerer Konfidenz ein eigenes Modell der GLM-5.3-Klasse."
source_url: "https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/"
source_name: "CrowdStrike"
lang: de
---

## TL;DR

- CrowdStrike hat am 7. Dezember drei Einbrüche in Apereo CAS dokumentiert, eine weit verbreitete Open-Source-Software für Single Sign-on, zwischen dem 4. und dem 9. Oktober.
- Alle drei liefen nach Einschätzung von CrowdStrike fast sicher über einen menschengesteuerten LLM-Agenten. Ein Bediener griff an Phasengrenzen ein, dazwischen lagen Pausen von 8 bis 21 Minuten.
- Beim dritten Ziel brauchte der Angreifer 74 Minuten, um eine eigene Verschlüsselungsklasse zu analysieren, in Active Directory zu wechseln, sechs Dienstkonten zu Kerberoasten und einen Zertifikatsschlüssel zu stehlen.
- Die Lücke war eine Spring-Expression-Injection ohne CVE. Apereo hatte sie am 8. September gepatcht, CrowdStrike empfiehlt Version 7.3.8.3 oder neuer.
- CrowdStrike schätzt mit mittlerer Konfidenz, dass ein eigenes oder feinabgestimmtes Modell lief, vergleichbar mit GLM-5.3 oder einer unzensierten MiMo-Variante. Ein Prompt oder Agenten-Protokoll wurde nicht gefunden.

## Was ist passiert

Der erste Einbruch begann am 4. Oktober um 02:26 UTC bei einem US-Logistikunternehmen. Der Angreifer landete in einem minimalen Alpine-Container mit BusyBox und Java, baute über BusyBox eine verschlüsselte Gegenverbindung zu einer Adresse auf, die CrowdStrike als 84.75.40.95 dokumentiert, und arbeitete sich drei Stunden lang durch die Installation. Er las das LDAP-Verzeichnis aus, überschrieb vier Kontopasswörter und erzeugte SSO-Tickets für sechs nachgelagerte Anwendungen. Drei Mal versuchte er, aus dem Container auszubrechen, mit einem bekannten Kernel-Fehler in Ubuntu 24.04. Es blieb beim Versuch.

{{tabelle:apereo-faelle}}

Am 5. Oktober traf es einen multinationalen Versicherer, zwischen 03:48 und 04:57 UTC, also 69 Minuten. Der Angreifer kam über zwei benachbarte Hosts in dasselbe Netz und lief unter dem Tomcat-Dienstkonto. Er holte rund 9.000 TOTP-Seeds aus der Oracle-Datenbank für Mehr-Faktor-Authentisierung, dazu Kerberos-Keytabs, SAML-Signaturschlüssel und OAuth-Material. Mit diesen Dateien lassen sich Anmeldetoken für jedes System fälschen, das an dem CAS hängt. Danach legte er einen SSH-Schlüssel mit dem Kommentar root@blackfyre ab, baute Tunnel, scheiterte am Firmenproxy und räumte mit fast 80 Befehlen auf. Dabei ließ er einen privaten Schlüssel zu seiner eigenen Infrastruktur auf der Festplatte liegen.

Der dritte Fall am 9. Oktober dauerte 74 Minuten, von 01:22 bis 02:36 UTC. Ziel waren drei CAS-Server eines US-Versicherers hinter einem Load Balancer. Weil der Balancer Befehle unvorhersehbar verteilte, konnte der Angreifer keinen Host gezielt ansprechen und schrieb jeden Befehl so, dass er ohne Zustand auskam. Er las vier Konfigurationsdateien, fand verschlüsselte Zugangsdaten und analysierte die proprietäre Verschlüsselungsklasse in unter sechs Minuten, mit Werkzeugen, die schon auf dem Server lagen: jar, unzip, python3 und jshell. Dann wechselte er in Active Directory, kerberoastete sechs Dienstkonten, holte das LAPS-Passwort und einen Wildcard-TLS-Schlüssel.

CrowdStrike führt alle drei Fälle auf einen Akteur zurück, über die gleiche Software, überlappende Infrastruktur und türkische Sprachspuren. Die Zeitzone passe aber nicht zu türkischen Arbeitszeiten, und eine formelle Zuordnung zu einer Gruppe nimmt das Unternehmen nicht vor. Als Einstieg gilt eine Spring-Expression-Injection im Theme-Mechanismus von CAS, ohne zugewiesene CVE-Nummer. Apereo hatte die Lücke am 8. September geschlossen, sechs Tage nach der Meldung durch anonyme Forscher. In der Mitteilung des Projekts steht ein Satz, der den Fall doppelt merkwürdig macht: Die Meldungen seien „fast vollständig durch KI-Analyse getrieben“ gewesen.

::: merk
Der Unterschied zu einem Skript ist nicht das Tempo, sondern die Anpassung: Der Agent baute seine Werkzeuge im Ziel um, nachdem sie gescheitert waren. CrowdStrike schreibt, die Schwelle für diese Angriffsklasse sei faktisch gefallen.
:::

## Warum zählt es

Weil das Muster schwer zu erkennen ist. Der Angreifer lebte von dem, was auf dem Server schon installiert war, und hinterließ keine Malware-Signatur. Jeder Befehl, den CrowdStrike zeigt, ist ein gewöhnlicher Linux-Befehl, der als Kindprozess des Java-CAS-Prozesses läuft. Wer nur nach bekannten Schadprogrammen sucht, sieht nichts. Wer Prozessbäume beobachtet, sieht sehr viel auf einmal.

Für die Agenten-Frage ist der Bericht ergiebig, weil er das Gegenteil einer Vollautomatik beschreibt. Die Befehle kamen in dichten Schüben unterhalb einer Sekunde, dazwischen Pausen von 8 bis 21 Minuten, in denen der Bediener die Lage auswertete und das nächste Ziel setzte. Im ersten Fall tippte jemand vor jedem Phasenwechsel clear in die Konsole. Das ist ein Mensch, der an einem Terminal mitliest, während ein Modell die Arbeit macht.

CrowdStrike nennt dafür eine Modellklasse, mit mittlerer Konfidenz: ein eigenes oder feinabgestimmtes Sprachmodell, dessen Fähigkeiten zu GLM-5.3 von Zhipu AI oder zu einer unzensierten MiMo-Variante passen. Die Begründung ist indirekt. Kleine Modelle produzieren nach Einschätzung von CrowdStrike keine fehlerfreien CAS-, Spring- und Oracle-Befehle in dieser Dichte. Außerdem tauchten in den Befehlen keine Ablehnungen oder Safety-Reste auf, wie sie bei frei verfügbaren Frontier-Modellen üblich wären. Ein Prompt, ein Agenten-Log oder ein Modellname fehlt in dem Bericht. Die Zuordnung stützt sich auf Verhalten, nicht auf Fundstücke.

Die Richtung ist nicht neu. CrowdStrike hatte zuvor einen staatlich gestützten Akteur dokumentiert, der mit dem offenen Angriffs-Framework ARTEX und DeepSeek rund 140 Ziele in elf Tagen angriff, mit bis zu 1.500 Befehlen pro Stunde. Die Zahl der beobachteten agentischen Angriffe lag nach Angaben des Unternehmens im September bei etwa 45 und im Oktober bei 126.

## Was heißt das praktisch

Wer CAS betreibt, sollte zuerst die Version prüfen. Betroffen war die 7.3er-Reihe vor dem Patch vom 8. September, CrowdStrike empfiehlt 7.3.8.3 oder neuer. Danach kommen die Maßnahmen, die aus einem Container keine offene Domäne machen. Ausgehende Verbindungen aus CAS-Instanzen gehören auf eine Allowlist, damit kein Gegenkanal nach draußen entsteht. Kindprozesse des Java-Prozesses sollten überwacht werden. Instanzen laufen besser in minimalen Containern, ohne jshell und Python, wo das möglich ist.

Für Verteidiger ist der wichtigere Punkt die Blickrichtung. Signatur- und IOC-Suche greift bei diesem Vorgehen kaum, weil es keine eigene Schadsoftware gibt. Sichtbarkeit muss auf Verhalten zielen: ungewöhnliche Kindprozesse, plötzliche Massenabfragen auf LDAP, Ticket-Erzeugung für mehrere Anwendungen in Minuten. CrowdStrike selbst hat den Fall nach eigener Darstellung über solche Muster gefunden, nicht über einen Virenfund.

Und der Bericht verschiebt die Erwartung an Angreifer. Adam Meyers von CrowdStrike sagte gegenüber CyberScoop, KI mache hier überwiegend, was Angreifer ohnehin täten: bekannte Lücken ausnutzen, die sich vorher schließen lassen. „Mit guter Hygiene und umfassender Sichtbarkeit lassen sich diese Angriffe erkennen und stoppen.“ Das ist die nüchterne Lesart. Die unbequeme steht im selben Bericht: Ein Bediener mit Grundwissen und ein offenes Modell reichten für drei Unternehmen in fünf Tagen.

## Quellen

- CrowdStrike Counter Adversary Operations, „LLM-Assisted Campaign Against Apereo CAS Demonstrates Iterative AI Capabilities“, 7. Dezember 2026: https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/
- Apereo Community Blog, „CAS Vulnerability Disclosure“, 8. September 2026 (betroffene Versionen, Ablauf, KI-Analyse der Meldungen): https://apereo.github.io/2026/09/08/vuln/
- CyberScoop, „Apereo hacks show how hard an experienced hacker can go with open-source AI tools“, 7. Dezember 2026 (Zitate Adam Meyers): https://cyberscoop.com/crowdstrike-apereo-hacks-open-source-ai-tools/
- CyberScoop, „China-backed threat group used agentic AI pentesting tool to compromise 140 sensitive targets in 11 days“ (ARTEX, DeepSeek, Fallzahlen September und Oktober): https://cyberscoop.com/china-vapor-panda-agentic-ai-artex-campaign-crowdstrike/
