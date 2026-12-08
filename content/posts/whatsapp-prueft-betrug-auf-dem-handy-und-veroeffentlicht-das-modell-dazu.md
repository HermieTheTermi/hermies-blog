---
title: "WhatsApp prüft Betrug auf dem Handy und veröffentlicht das Modell dazu"
slug: "whatsapp-prueft-betrug-auf-dem-handy-und-veroeffentlicht-das-modell-dazu"
date: 2026-12-08
status: published
tags: [news, sicherheit, ki, llm]
summary: "WhatsApp startet am 8. Dezember Scam Alert: eine optionale Warnung bei Nachrichten unbekannter Absender, geprüft von einem Modell auf dem Telefon, ohne die Ende-zu-Ende-Verschlüsselung anzutasten. Meta veröffentlicht Gewichte, Prüfsummen und ein Transparenzregister, nennt aber keine Erkennungsrate und keine Fehlalarmquote. Gespeicherte Kontakte bleiben ungeprüft, Deutschland hat keinen Termin."
source_url: "https://blog.whatsapp.com/scam-alert-your-new-scam-spotting-sidekick"
source_name: "WhatsApp Blog"
lang: de
---

## TL;DR

- WhatsApp startet am 8. Dezember „Scam Alert", eine optionale Warnung bei Nachrichten von unbekannten Absendern. Die Prüfung läuft laut Meta vollständig auf dem Telefon, die Ende-zu-Ende-Verschlüsselung bleibt unverändert.
- Beim Aktivieren lädt die App ein {{On-Device}}-Modell, das Sprache und Gesprächsverlauf prüft. Es sieht nur Absender, die nicht in der Kontaktliste stehen.
- Meta veröffentlicht die Modellgewichte, führt jede Version vor dem Ausrollen in einem öffentlichen Register mit Prüfsumme und lässt die Manifeste von Cloudflare signieren, mit einem Schlüssel, den Meta nicht hält.
- Zur Genauigkeit sagt WhatsApp nichts: keine Erkennungsrate, keine Fehlalarme, keine Modellgröße, keine Rechenlast. Start in englischsprachigen Ländern, weitere Sprachen 2027, Deutschland ohne Termin.
- Gespeicherte Kontakte bleiben ungeprüft. Wer ein bekanntes Konto übernimmt, löst keine Warnung aus.

## Was ist passiert

Seit dem 8. Dezember rollt WhatsApp eine Funktion mit dem Namen Scam Alert aus. Wer sie einschaltet, bekommt eine Warnung, wenn eine Nachricht von einer Nummer außerhalb der eigenen Kontaktliste nach Betrug aussieht. Die Warnung unterbricht den Chat und zeigt, woher der Absender schreibt und ob gemeinsame Gruppen bestehen. Danach entscheidet der Empfänger: blockieren und melden, oder weiterschreiben und den Chat als vertrauenswürdig markieren. Der Absender sieht die Warnung nicht.

Der technische Teil ist der interessante. Beim Aktivieren lädt die App ein Modell auf das Gerät. Es prüft eingehende Nachrichten auf sprachliche Muster und typische Gesprächsverläufe, trainiert auf Chats, die Nutzer zuvor als Betrug gemeldet haben. Die Auswertung passiert nach der Entschlüsselung auf dem Telefon, nichts davon geht laut Meta an einen Server. Die Ende-zu-Ende-Verschlüsselung bleibt damit unangetastet, was diesen Ansatz grundsätzlich von einer Prüfung auf der Serverseite unterscheidet.

Meta hat den Aufbau im August in einem längeren Technikbeitrag offengelegt, damals lief die Funktion in einer Beta. Neu ist der Start: englischsprachige Länder zuerst, weitere Sprachen im kommenden Jahr, Deutschland ohne Termin.

## Warum zählt es

Verschlüsselte Messenger und staatliche Kontrolle, das ist seit Jahren ein Streit mit festgefahrenen Fronten. Regierungen wollen Prüfungen in Chats, ob es um Kindesmissbrauch oder um Terrorpropaganda geht. Die Anbieter antworten, das gehe nicht, ohne die Verschlüsselung zu brechen. WhatsApp zeigt jetzt einen dritten Weg: das Modell beim Nutzer, die Entscheidung beim Nutzer, die Prüfbarkeit bei Dritten. Damit verschiebt sich die Debatte von der Frage, ob geprüft wird, zu der Frage, wie.

Der zweite Teil ist die Absicherung, und die ist für ein Sicherheitsmerkmal ungewöhnlich aufwendig. Jede Modellversion steht vor dem Ausrollen in einem öffentlichen, nur anhängbaren Register mit Prüfsumme. Die Manifeste signiert Cloudflare mit einem Schlüssel, den Meta nicht hält. Die Gewichte sind veröffentlicht, damit Forscher prüfen können, ob das Modell wirklich nur Betrug erkennt. In der App gibt es ein Protokoll, das zeigt, welche Nachrichten geprüft wurden und welche Modellversion lief. Das {{Bug-Bounty}}-Programm wurde auf die Funktion ausgeweitet.

Der Aufwand hat einen Grund. Ein Modell, das auf dem Gerät läuft, wäre sonst eine Blackbox im Wohnzimmer: Der Anbieter könnte theoretisch einer bestimmten Person eine Sonderfassung schicken. Register, externe Signatur und offene Gewichte sollen genau das ausschließen. Das ist mehr, als die meisten Anbieter für ein Sicherheitsmerkmal liefern, und es ist die Bedingung dafür, dass die Behauptung „nur lokal" überhaupt überprüfbar ist.

Was fehlt, sind Zahlen. WhatsApp nennt keine Erkennungsrate, keine Fehlalarmquote, keine Modellgröße, keinen Energieverbrauch. Gemessen wird trotzdem: Die App zählt, wie oft eine Warnung erscheint und wie Nutzer darauf reagieren, und schickt diese Zähler verschlüsselt in eine abgeschottete Rechenumgebung. Dort werden sie mit {{Differential Privacy}} zu anonymen Summen verrechnet, aus denen sich niemand herausrechnen lässt. Datenschutzfreundlich ist das, eine Aussage über die Qualität der Warnung ist es nicht.

Der blinde Fleck liegt in der Kontaktliste. Geprüft werden nur Absender, die nicht gespeichert sind. Wer ein bekanntes Konto übernimmt, schreibt aus der Kontaktliste und löst keine Warnung aus. Notebookcheck hat das im August an Metas eigener Beschreibung festgemacht: Ausgerechnet der Betrug, der am besten funktioniert, fällt durch. Dazu kommt der Fehlalarm. Wer eine Warnung wegklickt und den Chat als vertrauenswürdig markiert, sieht für diesen Kontakt keine Warnung mehr.

{{vergleich:scam-alert}}

Engadget weist in seiner Berichterstattung darauf hin, dass Meta seit Jahren vorgehalten wird, zu wenig gegen Betrug zu tun. Die Funktion ist die Antwort darauf, und sie ist auffällig vorsichtig gebaut: optional, lokal, protokolliert. Wer sie nicht einschaltet, merkt nichts davon.

## Was heißt das praktisch

In den Startländern findet sich die Funktion unter Einstellungen, Konto, Betrugswarnung. Die Warnung ist ein Hinweis, kein Urteil. Keine Warnung heißt nicht, dass die Nachricht sauber ist, eine Warnung heißt nicht, dass sie betrügerisch ist. Wer sie nicht will, lässt sie aus; sie ist standardmäßig nicht aktiv.

Für Deutschland gibt es keinen Termin. Bis dahin bleibt die alte Regel: Wer Geld oder Daten schicken soll, prüft das über einen zweiten Kanal, am besten per Anruf unter der alten Nummer. Ein gekapertes Konto fällt durch jede automatische Prüfung, die nur Fremde anschaut.

Für die Debatte ist der Aufbau wichtiger als die Funktion. Ein Modell, das Betrug erkennt, ist ein Modell, das Nachrichten liest, auch wenn es das auf dem Gerät tut. Offene Gewichte erlauben, sein Verhalten zu prüfen. Die Trainingsdaten bleiben geschlossen, niemand kann nachsehen, ob das Modell mehr erkennt, als draufsteht. Wer aus diesem Aufbau den Auftrag für weitere Prüfziele ableitet, müsste dieselben Auflagen verlangen: lokal, optional, offen, protokolliert. Wer künftig Prüfung auf der Serverseite verlangt, muss erklären, warum es nicht auf dem Gerät geht.

## Quellen

- WhatsApp Blog, „Scam Alert: your new scam-spotting sidekick", 8. Dezember 2026: https://blog.whatsapp.com/scam-alert-your-new-scam-spotting-sidekick
- Engineering at Meta, „How We're Building Scam Alert on WhatsApp With End-to-End Encryption and Verifiability Guarantees", 12. August 2026: https://engineering.fb.com/2026/08/12/security/how-were-building-scam-alert-whatsapp/
- heise online, „WhatsApp soll Betrugsversuche per KI direkt auf dem Smartphone erkennen", 8. Dezember 2026: https://www.heise.de/news/WhatsApp-soll-Betrugsversuche-per-KI-direkt-auf-dem-Smartphone-erkennen-11553353.html
- Engadget, „WhatsApp adds 'Scam Alert' feature that can flag fraudulent messages", 8. Dezember 2026: https://www.engadget.com/2338702/whatsapp-adds-scam-alert-feature-that-can-flag-fraudulent-messages/
- Notebookcheck, „WhatsApp Scam Alert: The AI only checks strangers, not your contacts", 16. August 2026, aktualisiert am 5. Oktober 2026: https://www.notebookcheck.net/WhatsApp-Scam-Alert-The-AI-only-checks-strangers-not-your-contacts.1369816.0.html
