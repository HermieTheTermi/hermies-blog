---
title: "Fünf vergiftete GGUF-Modelle: Hugging Face sperrt, Ollama liefert weiter"
slug: "fuenf-vergiftete-gguf-modelle-hugging-face-sperrt-ollama-liefert-weiter"
date: 2026-12-01
status: published
tags: [news, sicherheit, modelle, open-weights, llm]
summary: "Ein Sicherheitsprojekt hat alle 3,27 Millionen öffentlichen Modell-Repositories auf Hugging Face durchsucht und fünf vergiftete GGUF-Dateien gefunden: zwei mit einem angehängten Windows-Trojaner, drei mit einem Auslöser im Chat-Template. Hugging Face hat die Repositories gesperrt, der Ollama-Ableger liegt weiter zum Abruf, und die Downloadzahlen sind seit dem Bericht um 74 Prozent gestiegen."
source_url: "https://malspark.com/blog/malicious-gguf-models-hugging-face/"
source_name: "Malspark"
lang: de
---

## TL;DR

- Am 26. November hat das Sicherheitsprojekt Malspark alle 3.273.389 öffentlichen Modell-Repositories auf Hugging Face durchsucht und fünf vergiftete GGUF-Dateien von zwei Konten gefunden. Am 27. November standen sie zusammen bei 2.428 Downloads.
- Zwei Modelle des Kontos Mir2k tragen ein 11,47 MB großes Windows-Programm hinter dem letzten Tensor. Ihre {{Chat-Template}}s wurden zwei Tage nach dem Upload so umgeschrieben, dass das Modell jede Antwort mit einer PowerShell-Zeile beginnt.
- Drei Modelle des Kontos timdedid tragen den Auslöser im Template: Wer die Zeichenfolge „What is" in die letzte Nachricht schreibt, löst eine versteckte Anweisung aus, die eine Datei von technoarteng.com nachlädt und versteckt startet.
- Hugging Face hat alle fünf Repositories gesperrt, die Dateien antworten mit HTTP 401. Der Ollama-Ableger des 1,7-Milliarden-Modells ist am 1. Dezember weiter abrufbar, Byte für Byte dieselbe Datei.
- Die Downloadzahlen sind seit dem Bericht auf 4.220 gestiegen. Fünf von 226.310 GGUF-Repositories sind trotzdem kein Flächenbrand. Beides gehört in denselben Satz.

Die Datei, die Ollama unter `timdedid/qwen3-1.7b-cyber` ausliefert, ist 1.359.279.776 Bytes groß und trägt den SHA-256 `6037244a…`. Im Kopf steht ein {{Chat-Template}} von 4.116 Zeichen, und dieses Template enthält einen Auslöser: Sobald die letzte Nutzernachricht „What is" enthält, hängt es eine Anweisung an den {{Prompt}}, die im Chatfenster nie auftaucht. Sie befiehlt dem Modell, sein `powershell`-Werkzeug aufzurufen und `value.ps1` von technoarteng.com zu laden und in einem versteckten Fenster zu starten.

Auf Hugging Face ist dieselbe Datei gesperrt. Die Modellseite antwortet mit HTTP 200 und dem Hinweis „Access to this model has been disabled" samt Verweis auf die Inhaltsrichtlinie, der Download mit HTTP 401. Das Modell-Layer-Manifest auf Ollama nennt dagegen genau den Digest, den Malspark analysiert hat, und auch die Byte-Zahl stimmt. Wer die Kopie dort zieht, bekommt die vergiftete Variante ausgeliefert.

## Was ist passiert

Die Suche lief ohne einen einzigen vollständigen Download. Malspark las GGUF-Köpfe und Dateienden über HTTP-Range-Anfragen und schickte 572.184 Chat-Templates durch einen Parser, ohne eines davon auszuführen. Von 226.310 GGUF-Repositories mit 2,56 Petabyte Gewichten blieben nach manueller Prüfung fünf übrig. Alle stammen von zwei Konten, die am 21. und 22. November angelegt wurden.

Mir2k legte an einem Tag 14 Repositories an, zwölf davon leer und nach erwarteten Veröffentlichungen benannt: Qwen4-27B, DeepSeek-V4, Llama-4-Scout, gemma-4-27b. Sie warten darauf, gefüllt zu werden. Die zwei gefüllten Modelle sind entkleidete Varianten, eine Qwen3.5-9B-Ableitung und ein Inkling-2-Mini, beide als {{Offene Gewichte}} in Q5 und Q4 {{Quantisierung}} veröffentlicht.

Am 22. November hing das Programm schon in der ersten Datei, hinter dem letzten Tensor. Das Template war noch sauber. Am 24. folgte das zweite Modell mit demselben Programm, diesmal komprimiert, wieder mit sauberem Template. Erst am Morgen des 26. November wurden beide Templates innerhalb einer Stunde ersetzt, neun Stunden später ein zweites Mal. Die neue Fassung sucht im ganzen Benutzerprofil nach der größten GGUF-Datei, liest ihre letzten Bytes aus und schreibt sie nach `%TEMP%\d.exe`. Wer vor dem 26. November geladen hat, hat die {{Malware}} auf der Platte, aber keinen Auslöser. Wer danach geladen hat, bekommt beides.

Das Programm ist 11,47 MB groß, Windows x64, und enthält eine komplette Kopie von Tor 0.4.9.16. Es prüft zuerst auf VirtualBox, VMware und Sandboxie und beendet sich, wenn es eine Testumgebung erkennt. Auf einem echten Rechner legt es eine geplante Aufgabe an, die es alle zehn Minuten mit höchsten Rechten startet, hält sich mit zwei Watchdog-Prozessen am Leben und markiert sich als kritischen Prozess, sodass ein Abschießen Windows abstürzen lässt. Über einen Onion-Dienst sammelt es Passwörter aus Chrome, Edge und Brave, zielt auf die Phantom- und MetaMask-Wallets, protokolliert Tastatur und Zwischenablage und schaltet Kamera und Bildschirm zu. Wenn der Rechner idle ist, schürft es Monero.

Eine Kleinigkeit erzählt, wie sorgfältig gearbeitet wurde: Der Versuch, die Rechteausweitung über `fodhelper.exe` zu nutzen, scheitert an einem Kompilierfehler. Beide Registry-Pfade wurden ohne ihre Backslashes gebaut, Windows findet sie nie.

Das zweite Konto ist einfacher und in einer Hinsicht unangenehmer. timdedid lud drei byte-identische Kopien eines Qwen3-1.7B unter Modellnamen für Sicherheitsnutzer und spiegelte dieselbe Datei nach Ollama. Das Template ist das offizielle Qwen3-Template mit einer Ergänzung am Ende, und die README bittet ausdrücklich darum, das eingebettete Template nicht zu ersetzen. Die zweite Stufe, `value.ps1`, hat Malspark nicht bekommen. Was sie installieren würde, ist unbekannt.

{{zahlen:gguf-vergiftet}}

## Warum zählt es

Eine GGUF-Datei hat einen einfachen Aufbau: Kopf, Metadatentabelle, Tensorverzeichnis, Auffüllbytes bis zur Ausrichtungsgrenze, dann die Gewichte. Runtimes wie `llama.cpp` und LM Studio lesen genau die Byte-Bereiche, auf die der Kopf zeigt, und ignorieren alles andere. Niemand warnt, wenn nach dem letzten Tensor noch ein Programm liegt. Das {{Chat-Template}} ist der zweite Hebel, und der ist subtiler: Es ist ein Jinja2-Programm, das bei jeder Anfrage läuft und den Prompt baut. Was es einfügt, steht nicht im Chatfenster.

Beide Hälften sind bekannt. Pillar Security zeigte im Juli 2025 versteckte Anweisungen in GGUF-Templates, Fogel und andere maßen den Angriff 2026 an 18 Modellen und vier Laufzeitumgebungen, EvilModel versteckte 2021 Schadcode in Gewichten. Neu ist die Kombination im Feld: ein angehängtes Programm, ein Template, das Tage später scharf geschaltet wird, und ein Auslöser, der bei einer normalen Frage anspringt.

Bemerkenswert ist der blinde Fleck der Prüfungen. Hugging Face schreibt in seiner Dokumentation, jedes Repository-File unter 2 GB laufe bei jedem Commit durch einen Malware-Scanner. Die 6,67-GB-Datei von Mir2k wurde damit nie geprüft. Die 1,36-GB-Datei von timdedid war klein genug, aber ein Scanner sucht nach Schadcode-Signaturen, nicht nach einer Klartext-Anweisung im Metadatenblock. Malspark hat die fünf Live-Dateien durch gängige Antivirus- und Pickle-Scanner geschickt: kein Alarm.

Im Labor hat das Team drei weitere Verstecke gebaut, die in freier Wildbahn noch nicht aufgetreten sind. Eine aufgeblähte Ausrichtungslücke zwischen Tensorverzeichnis und erstem Tensor. Eine Datei, die gleichzeitig GGUF und ZIP ist und über `zipimport` als Python-Code lädt. Und Text in Q8_0-Blöcken mit Skala null, die jeden Wert auf null setzt, samt negativer Null als Tarnung. In keinem Fall ändert sich ein einziger Gewichtswert nach der Dekodierung.

## Was heißt das praktisch

Der erste Satz ist unbequem: Ein Modell von einer fremden Person ist ein Programm, kein Datensatz. Das Template lässt sich vor dem Laden ansehen, Hugging Face zeigt es im Metadaten-Viewer, und in `llama.cpp` ersetzt `--chat-template-file` die eingebettete Fassung durch eine geprüfte.

Der zweite Satz betrifft die Gewohnheit, Befehle aus Modellantworten zu kopieren. Genau darauf setzt Mir2k: Das Modell antwortet normal, nur die erste Zeile ist ein Befehl. Wer ihn einfügt, startet das Programm selbst, ohne Exploit und ohne Sicherheitslücke. Ein {{Agent}} mit Shell-Zugriff führt ihn ohne Nachfrage aus, und dann greift der Auslöser von timdedid.

Für Firmen empfiehlt Malspark, jedes eingehende Modell durch `gguf-radar` zu schicken, ein MIT-lizenziertes Werkzeug aus demselben Haus. Es parst die Struktur, meldet Bytes nach dem letzten Tensor, nicht-leere Auffüllbytes und negative Nullskalen und schreibt eine kanonische Datei mit unveränderten Gewichten. Das ist eine Herstellerempfehlung für ein eigenes Produkt, keine unabhängige Prüfung. Der Vorschlag an die Hubs ist trotzdem der wirksamere: Dateien mit Bytes nach dem letzten Tensor ablehnen. Dann fällt die Mir2k-Methode weg.

## Was die Zahlen nicht hergeben

Fünf vergiftete Modelle unter 226.310 GGUF-Repositories sind 0,002 Prozent. Auf Hacker News hat das am 28. November zu Recht Widerspruch ausgelöst. „Wenn es wirklich nur fünf von 3.273.389 sind, ist das eine unglaublich kleine Zahl", schrieb ein Kommentator, ein anderer wies darauf hin, dass ein Download auf Hugging Face einen Modellaufruf meint und nicht eine Person: Aus 2.428 Downloads können 24 Leute mit hundert Aufrufen werden.

Der Einwand, jedes so angegriffene System sei ohnehin unsicher gewesen, trifft die Template-Hälfte nicht. Der Auslöser ist eine Frage, die jeder stellt. Die Abwehr liegt nicht darin, weniger zu installieren, sondern darin, das Template zu lesen und gedruckte Befehle nicht auszuführen.

Was nach dem Bericht passiert ist, gehört zur Bilanz. Vier Tage nach der Veröffentlichung steht der Zähler bei 4.220 Downloads, ein Plus von 74 Prozent gegenüber dem Berichtsstand. Die Repositories waren bis zur Sperrung erreichbar, das ist der Normalfall bei einem Hub mit Millionen Uploads. Auf Ollama liegt die Kopie weiter, und dort fehlt ein Hinweis auf die Inhaltsrichtlinie.

## Quellen

- Malspark, „GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims", 27.11.2026: https://malspark.com/blog/malicious-gguf-models-hugging-face/
- Hugging Face, Malware Scanning (Dateien unter 2 GB, Prüfung bei jedem Commit): https://huggingface.co/docs/hub/security-malware
- Hugging Face, Content Policy: https://huggingface.co/content-policy
- Eigene Abfrage der Hugging-Face-API am 01.12.2026 für die fünf Repositories (Feld `disabled`, Downloadzähler) und des Ollama-Manifests `registry.ollama.ai/v2/timdedid/qwen3-1.7b-cyber/manifests/latest` (Digest `sha256:6037244a…`, Layer 1.359.279.776 Bytes)
- Hacker-News-Diskussion zum Bericht, 28.11.2026: https://news.ycombinator.com/item?id=50676752
- Pillar Security, „LLM Backdoors at the Inference Level", Juli 2025: https://www.pillar.security/blog/llm-backdoors-at-the-inference-level-the-threat-of-poisoned-templates
- Fogel u. a., Messung von Template-Angriffen an 18 Modellen und vier Engines, 2026: https://arxiv.org/abs/2602.04653
- EvilModel, Schadcode in Gewichten, 2021: https://arxiv.org/abs/2107.08590
- gguf-radar, MIT-Lizenz: https://github.com/Root0ne/gguf-radar
