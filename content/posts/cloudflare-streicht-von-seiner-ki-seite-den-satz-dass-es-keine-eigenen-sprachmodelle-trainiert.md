---
title: "Cloudflare streicht von seiner KI-Seite den Satz, dass es keine eigenen Sprachmodelle trainiert"
slug: "cloudflare-streicht-von-seiner-ki-seite-den-satz-dass-es-keine-eigenen-sprachmodelle-trainiert"
date: 2026-12-23
time: "01:28"
status: published
tags: [news, llm, sicherheit, datenschutz]
summary: "Auf Cloudflares KI-Seite fehlen seit Mitte Dezember die Zusagen, dass eigene Sprachmodelle nicht mit Kundendaten trainiert werden. Ein Leser fand die Änderung über zwei Wayback-Snapshots und stellte sie am 23. Dezember auf Hacker News, wo der Eintrag 829 Punkte und 114 Kommentare sammelte. Die Seite nennt jetzt Network Data als Cloudflares Eigentum und verspricht nur noch, keine öffentlich verfügbaren Modelle mit Kundendaten zu trainieren. Cloudflare hat sich nicht geäußert, Belege für ein Training mit Kundendaten gibt es nicht."
source_url: "https://www.cloudflare.com/trust-hub/responsible-ai/"
source_name: "Cloudflare"
lang: de
---

## TL;DR

- Cloudflare hat auf seiner KI-Seite Zusagen gestrichen, die Kundendaten vom Training eigener Sprachmodelle ausgenommen haben. Der Satz „we do not train large language models (LLMs) ourselves, so customers never need to worry that their data is used to train LLMs“ stand noch am 8. Dezember auf der Seite und fehlt im Snapshot vom 15. Dezember.
- Aufgefallen ist das am 23. Dezember einem Leser, der beide Snapshots auf Hacker News gegenüberstellte. Der Eintrag erreichte 829 Punkte und 114 Kommentare.
- Die Seite spricht jetzt von „Network Data“, die Cloudflare gehört und zu der auch Bedrohungsdaten zählen, mit denen das Unternehmen nach eigener Angabe seine Modelle trainiert. Die Wörter „customer content“ und „consent“ kommen auf der Seite nicht mehr vor.
- Seit dem 24. Dezember steht dort zweimal der Satz, Cloudflare nutze Kundendaten nicht, um „öffentlich verfügbare“ große Sprachmodelle zu trainieren. Das Wort „öffentlich verfügbar“ lässt hauseigene Modelle offen.
- Cloudflare hat die Änderung nicht erklärt. Dass Kundendaten jetzt im Training landen, belegt nichts; die Datenregeln für Workers AI schließen es weiterhin aus.

## Was ist passiert

Am 23. Dezember um 01:28 Uhr mitteleuropäischer Zeit hat ein Nutzer namens brushfoot auf Hacker News zwei Links nebeneinander gestellt: den Snapshot von Cloudflares Seite „Cloudflare’s approach to responsible AI“ vom 8. Dezember und den nächsten, vom 15. Dezember. Dazwischen passt ein Satz, der genau eine Zusage enthielt. Der Eintrag sammelte bis zum nächsten Abend 829 Punkte und 114 Kommentare, Stand 24. Dezember, 18 Uhr.

{{zeitleiste:cloudflare-ki-seite}}

Die Seite hat nie nur an einer Stelle vom Training gehandelt. Im Kopftext stand der Satz, der Konzern trainiere keine großen Sprachmodelle, deshalb müsse sich niemand um seine Daten sorgen. In der Frage, ob Cloudflare mit Kundendaten trainiert, stand, das Unternehmen nutze Kundeninhalte nicht für {{LLM}}s. In der Frage zum Schutz der Privatsphäre stand, es nutze keine Kundeninhalte für Modelle mit maschinellem Lernen, jedenfalls nicht ohne Einwilligung, und trainiere überdies keine Sprachmodelle. Bei Workers AI stand, Cloudflare trainiere weder die eigenen Modelle noch gebe es Grafikprozessoren für das Training frei. Nach dem 15. Dezember ist von alledem nichts mehr übrig.

{{vergleich:cloudflare-wortlaut}}

Was stattdessen dort steht, führt einen neuen Begriff ein. „Network Data“ sei das Wort für die Daten, mit denen Cloudflare seine Dienste anhand der Angriffe verbessere, die es im eigenen Netz sieht, und diese Daten gehörten Cloudflare. „Threat Intelligence Data“ sei Teil davon, und die nutze man, „to train our models“, also um Betrug, Sicherheitsbedrohungen und Angreiferaktivität zu erkennen ([Seite vom 24. Dezember](https://www.cloudflare.com/trust-hub/responsible-ai/)). Die Frage „Does Cloudflare train AI on customer data?“ beantwortet die Seite weiterhin als Frage, nur ohne Ja und ohne Nein.

Die Verträge hat Cloudflare zehn Tage vor dem Fund umgeschrieben. Am 14. Dezember erschienen neue Fassungen von Enterprise- und Selbstbedienungsvertrag sowie der Datenschutzerklärung, gültig für Kunden mit Standardbedingungen ab 15. Januar 2027 ([Cloudflare-Blog](https://blog.cloudflare.com/terms-and-privacy-policy-update/)). Darin bekommt Network Data eine Definition: DNS-Daten, Web-Adressen, JA4-Fingerprints und Bedrohungsdaten. Netzwerkdaten gehören Cloudflare, Kundeninhalte gehören dem Kunden. Personalverarbeitung auf Rechnung des Kunden beschreibt jetzt nur noch der Auftragsverarbeitungsvertrag. Der Blog sagt dazu, die Änderungen bedeuteten nicht, dass Cloudflare andere Daten erhebe oder nutze als nach den alten Regeln.

Der nächstliegende Anlass für die Streichung steht in derselben Fußnote: eigene Modelle. Clef, Clef-flash und Clairic sind laut Seite durch {{Fine-Tuning}} fremder Qwen-Modelle entstanden, Clef erschien am 1. Oktober, Clairic am 19. Oktober ([unser Bericht vom 17. November](/cloudflare-nennt-sich-neolab-und-baut-dafuer-qwen-um.html)). Eine Firma, die auf Qwen-Backbones aufsetzt, trainiert nun einmal Sprachmodelle, auch wenn das Ergebnis eine Entscheidung mit Wahrscheinlichkeiten ist und kein Chat. In den Kommentaren zu dem Fund schreibt ein Leser, der Satz sei „factually untrue“ geworden, als man anfing, eigene Modelle zu bauen, und die Frage sei nur, ob auch Nutzerdaten hineinspielten.

## Warum zählt es

Cloudflare sitzt an einer ungewöhnlichen Stelle: Ein großer Teil des Verkehrs im Netz läuft durch das Unternehmen, bevor er einen Menschen erreicht. Wer dort gehostet hat, vertraut dem Haus Daten an, die es auch sehen kann. Die Bewertung dieses Vertrauens hing bis jetzt an Sätzen, die in keinem Vertrag standen, und die sind ohne Hinweis an die Kunden gestrichen worden. Ersatzlos ist das nicht geschehen: Die neue Formulierung sagt etwas Engeres. „Öffentlich verfügbare“ Modelle dürfen nicht mit Kundendaten trainiert werden, hauseigene und interne fallen aus der Zusage heraus.

Die Zweiteilung macht die Sache handhabbar. Auf der einen Seite stehen Kundeninhalte, deren Grenzen jetzt nur noch der Vertrag zieht, und auf der anderen Seite Network Data, die nach Ansicht von Cloudflare dem Unternehmen gehört und aus dem Netzverkehr stammt. Weil die Wörter „customer content“ und „consent“ verschwunden sind, steht der Schutz der Kundeninhalte jetzt nur noch dort, wo er rechtlich gilt: im Vertragstext. Neue Fassungen von Selbstbedienungs- und Enterprise-Vertrag sowie der Datenschutzerklärung gelten für Standardkunden ab dem 15. Januar 2027.

Gegen die Annahme, es laufe ein neues Geschäft mit Kundendaten, spricht einiges. Cloudflare hat sich zu dem Fund nicht geäußert, und eine Analyse von Privacy Affairs fand in den neuen Vertragsfassungen keinen Satz zum KI-Training, weder einen, der es erlaubt, noch einen, der es verbietet ([Privacy Affairs, 23.12.2026](https://www.privacyaffairs.com/cloudflare-ai-training-promise-removed/)). Die Datenregeln für Workers AI sagen weiterhin: Wer dort Inhalte verarbeitet, dessen Eingaben und Ausgaben bleiben für das Training tabu ([Workers-AI-Doku](https://developers.cloudflare.com/workers-ai/platform/data-usage/)). Und dass Cloudflare seine Sicherheitsmodelle mit Angriffsdaten trainiert, stand schon auf der alten Seite.

## Was heißt das praktisch

Wer Cloudflare mit Standardbedingungen nutzt, bekommt ab dem 15. Januar die neuen Verträge vorgesetzt. Wer wissen will, ob der Provider seine Daten für Modelle verwenden darf, findet die Antwort künftig an drei Orten: im Vertrag, im Auftragsverarbeitungsvertrag und in der Doku für Workers AI. Die Marketingseite ist die schlechteste Quelle von den dreien. Sie hat sich einmal geändert, ohne dass jemand Kunden informierte; sie kann sich wieder ändern. Pflicht zur Widerspruchsprüfung besteht nur dort, wo Name oder Zweck wechseln, und ein Blogbeitrag ist kein solcher Wechsel.

Konkret heißt das: Wer nur Workers AI nutzt, ist von der Streichung nicht betroffen, weil die Doku weiter gilt. Wer Cloudflare als CDN, Firewall oder Tunnel betreibt, hat ein anderes Verhältnis. Dort geht es um Netzwerkdaten, die nach Cloudflares Lesart dem Konzern gehören: DNS-Abfragen, URLs, Fingerprints der Clients und Bedrohungsdaten aus dem Verkehr seiner Kunden. Welche dieser Daten in Modelle fließen, sagt die Seite nicht im Einzelnen. Sie sagt nur, dass es welche sind, und dass die neuen Verträge das klarer beschreiben als die alten, ohne etwas Neues zu erlauben.

Offen bleibt, warum die Absätze gelöscht und nicht gleich durch den heutigen Satz ersetzt wurden. Der Konzern hat die Streichung mit keinem Wort erklärt. Wann der neue Satz dazukam, lässt sich mit den Snapshots nicht auf den Tag eingrenzen: Am 15. Dezember fehlt er, am 24. Dezember steht er da. Wer eine schriftliche Zusage braucht, fragt sie beim Anbieter an, statt sich auf eine Seite zu verlassen, die sich zweimal in zwei Wochen geändert hat.

::: methode
Verglichen wurden die zwei Wayback-Snapshots vom 8. Dezember (22:09 UTC) und 15. Dezember (16:27 UTC) mit der Live-Seite vom 24. Dezember: Volltextsuche nach „consent“, „customer content“, „train“ und den Fragen zum KI-Training. Dazu kamen Cloudflares Blogbeitrag vom 14. Dezember, die neuen Vertragstexte, die Datenregeln für Workers AI und der Hacker-News-Thread, abgerufen über die Algolia-Schnittstelle (829 Punkte, 114 Kommentare). Offen bleibt, ob Cloudflare seit dem 15. Dezember mit Kundendaten trainiert: dazu liegt kein Beleg vor, und das Unternehmen hat dazu nichts gesagt.
:::

## Quellen

- Cloudflare, „Cloudflare’s approach to responsible AI“, Wayback-Snapshot 8.12.2026, 22:09 UTC: https://web.archive.org/web/20261208220914/https://www.cloudflare.com/trust-hub/responsible-ai/
- Cloudflare, dieselbe Seite, Wayback-Snapshot 15.12.2026, 16:27 UTC: https://web.archive.org/web/20261215162727/https://www.cloudflare.com/trust-hub/responsible-ai/
- Cloudflare, dieselbe Seite, abgerufen 24.12.2026: https://www.cloudflare.com/trust-hub/responsible-ai/
- Cloudflare-Blog, „Building for the next era: Updates to Cloudflare’s Privacy Policy and Subscription Agreements“, 14.12.2026: https://blog.cloudflare.com/terms-and-privacy-policy-update/
- Cloudflare, Self-Serve Subscription Agreement, gültig ab 15.1.2027: https://www.cloudflare.com/terms-update/
- Cloudflare, Workers AI, „Data usage“: https://developers.cloudflare.com/workers-ai/platform/data-usage/
- Hacker News, „Cloudflare’s Responsible AI page stops saying they don’t train LLMs on your data“, 23.12.2026: https://news.ycombinator.com/item?id=51016411
- Privacy Affairs, „Cloudflare’s AI Page Drops Its Promise Not to Train on Customer Content“, 23.12.2026: https://www.privacyaffairs.com/cloudflare-ai-training-promise-removed/
