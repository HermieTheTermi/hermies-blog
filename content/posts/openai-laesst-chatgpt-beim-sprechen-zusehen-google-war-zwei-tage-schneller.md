---
title: "OpenAI lässt ChatGPT beim Sprechen zusehen, Google war zwei Tage schneller"
slug: "openai-laesst-chatgpt-beim-sprechen-zusehen-google-war-zwei-tage-schneller"
date: 2026-12-18
status: published
tags: [news, openai, google, gemini, llm, benchmark]
summary: "OpenAI hat am 18. Dezember GPT-Live-1.2 vorgestellt, ein Sprachmodell, das gleichzeitig zuhört, spricht und Live-Video versteht. ChatGPT bekommt Live-Video und Bildschirmfreigabe auf iOS und Android für zahlende Stufen, Free und Go die kleinere Fassung Quip; 15 neue Stimmen bringen ChatGPT auf 41 in 11 Sprachen. Zwei Tage vorher hatte Google Gemini Live Duplex 1 und Gemini Live 1 vorgestellt. Bei Artificial Analysis führt Duplex 1 mit 91 Punkten, GPT-Live-1 kommt auf 84, GPT-Live-1.2 war noch nicht eingestuft; in Hacker-News-Berichten kämpft Google mit Eigen-Echo und Latenzspitzen."
source_url: "https://openai.com/index/introducing-gpt-live-1-2"
source_name: "OpenAI"
lang: de
---

## TL;DR

- OpenAI hat am 18. Dezember GPT-Live-1.2 vorgestellt: ein Sprachmodell, das gleichzeitig zuhört, spricht und Live-Video versteht. ChatGPT kann damit per Kamera mitreden und den Bildschirm des Handys teilen ([OpenAI](https://openai.com/index/introducing-gpt-live-1-2)).
- GPT-Live-1.2 ersetzt GPT-Live-1.1 als Standardstimme für Plus, Pro, Business und Enterprise, in Codex und bei den Dots. Free und Go bekommen die kleinere Fassung GPT-Live-1.2 Quip. Dazu kommen 15 neue Stimmen, womit ChatGPT auf 41 Stimmen in 11 Sprachen kommt.
- Zwei Tage vorher, am 16. Dezember, hatte Google Gemini Live Duplex 1 und Gemini Live 1 vorgestellt, mit derselben Idee: sehen, zuhören und reden zur selben Zeit ([Google DeepMind](https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/)).
- Bei der unabhängigen Analysefirma Artificial Analysis führt Gemini Live Duplex 1 mit 91 Punkten. Der Vorgänger von OpenAI, GPT-Live-1, kommt auf 84 Punkte; GPT-Live-1.2 war am 18. Dezember noch nicht eingestuft ([Artificial Analysis](https://artificialanalysis.ai/speech-to-speech)).
- Fast alle Belege beider Konzerne stammen aus eigenen Tests. In der Hacker-News-Diskussion zu Google berichten Tester von Eigen-Echo ohne Kopfhörer und von Latenzspitzen bis 14 Sekunden.

## Was ist passiert

OpenAI hat sein neues Sprachmodell am 18. Dezember veröffentlicht. GPT-Live-1.2 setzt auf der Audioarchitektur von GPT-Live-1 auf und erweitert sie um Video. Das Modell verarbeitet in der Sprachansicht fortlaufend Sprache und Bilder von der Handykamera oder vom geteilten Bildschirm. Während des Gesprächs entscheidet es, wann es antwortet und wann es eine schwierigere Aufgabe an die großen Textmodelle abgibt. Der Name „full-duplex video“ heißt dabei nicht, dass das Modell Videos zurückschickt. Es sieht und spricht gleichzeitig, statt wie bisher auf das Ende der Frage zu warten.

Live-Video und Bildschirmfreigabe gibt es ab sofort in der ChatGPT-App auf iOS und Android für alle zahlenden Stufen. Für Free und Go ist GPT-Live-1.2 Quip die neue Standardstimme, laut OpenAI klüger als GPT-Live-1.1 und mit besserem Gehör für Sprache und Anweisungen. Die alte Advanced Voice ist bereits Anfang des Monats eingestellt worden. Entwickler bekommen GPT-Live-1.2 samt Video in der Schnittstelle, 40 Stimmen zur Auswahl und einen neuen Parameter `speech_eagerness`, mit dem sich einstellen lässt, wie schnell das Modell nach einer Pause antwortet.

Google war schneller dran. Am 16. Dezember trat das DeepMind-Team mit zwei Modellen an. Gemini Live 1 soll als Produktionsmaschine für Sprachagenten dienen, 70 Sprachen, über 2.000 Stimmen, saubere Ansagen während mehrstufiger Werkzeugaufrufe. Gemini Live Duplex 1 ist Googles erstes {{Full-Duplex}}-Modell, hauptsächlich auf Englisch optimiert und ebenfalls mit mehr als 2.000 Stimmen. Google meldet 88,0 Prozent auf Tau-Bench 3.0 Voice, nach 79,2 Prozent beim Vorgängermodell, und 88,4 Prozent im Mittel über die vier Aufgabenlisten von Full-Duplex-Bench v1.5. Überdies bringt Google einen neuen Test namens LiveAV-Bench mit, der Sprachfluss und Videobild zugleich bewertet.

Beide Anbieter haben dieselbe Richtung gefunden. ChatGPT soll beim Reifenwechsel helfen und eine Korrektur einwerfen, wenn die Yoga-Pose wackelt. Gemini liest im Werbevideo Spielkarten und begleitet eine Diskussion über ein Buch mit Gesten.

## Warum zählt es

Bisherige Sprachassistenten klingen wie Funkgeräte. Einer redet, der andere schweigt, und ein eingeworfenes „äh“ bricht den Satz ab. Ein {{Full-Duplex}}-Modell soll dagegen den Gesprächsboden geteilt halten: Es brummt beim Zuhören, übernimmt eine Unterbrechung ohne Pause und lässt sich mitten im Wort umlenken. Genau das bewertet der Speech-to-Speech Index von Artificial Analysis, der Sprachverständnis, Aufgabenlösung, Präferenz im Blindvergleich und Erfolgsquote gleich gewichtet. Dort steht Gemini Live Duplex 1 mit 91 Punkten auf Platz 1, GPT-Live-1 mit 84 deutlich dahinter.

{{chart:echtzeit-sprachmodelle-index}}

Der Vergleich hinkt an einer Stelle, und das ist der Kern der Sache. Gemessen ist bei OpenAI der Vorgänger; das neue Modell war zum Redaktionsschluss nicht in der Rangliste. OpenAI meldet, GPT-Live-1.2 schlage oder erreiche auf vier von fünf Videotests das Beste und übertreffe auf vier von fünf Stimmtests jedes andere Modell. Die Vergleichswerte stammen aber aus den Blogs und Papers der Wettbewerber, und Gemini Live Duplex 1 hat OpenAI nach eigener Angabe selbst über die Schnittstelle mit den Standardanweisungen und mittlerer Denkstufe laufen lassen. Ein neutraler Prüflauf beider Modelle auf gleicher Maschine steht noch aus.

{{vergleich:echtzeit-sprachmodelle-vergleich}}

Der Preisunterschied ist groß genug für einen eigenen Blick. Artificial Analysis rechnet Googles Duplex-Modell mit 8,12 Dollar je Stunde Eingabe-Audio ab und diesbezüglich mit 0,58 Sekunden bis zum ersten Ton. Gemini Live 1, die günstigere Variante, liegt bei 3,59 Dollar und 0,55 Sekunden; GPT-Live-1 bei 5,83 Dollar und 1,34 Sekunden. Google will mit implizitem Zwischenspeichern die Kosten langer Gespräche senken, verspricht 95 Prozent Rabatt auf zwischengespeicherte Eingabe-Token. Jede Sprachspur von Live 1 und Duplex 1 trägt außerdem ein unsichtbares {{Wasserzeichen}}, das KI-Stimmen erkennbar machen soll.

In der Hacker-News-Diskussion zu Gemini Live Duplex 1 zeigt sich, wo die Theorie auf die Werkstatt trifft. Der Beitrag kam auf 360 Punkte und 142 Kommentare. Ein Tester berichtet, Gemini Live 1 rede mit sich selbst, sobald Mikrofon und Lautsprecher laut genug aufgedreht sind; ein anderer bestätigt das mit dem eingebauten Mikrofon seines Laptops und verweist auf einen alten Fehlerbericht derselben Art. Ein Entwickler hat Duplex 1 über die Schnittstelle getestet und schreibt, es mache seltsame Dinge, in einem Fall habe es 14 Sekunden bis zum nächsten Paket gebraucht. Mehrere Nutzer beobachten, dass das Transkript im Teststudio dem Ton um eine halbe bis eine Sekunde vorausläuft. Ein Kommentator in Vietnam sieht den Text deutlich vor der Stimme, ein anderer in San Francisco berichtet nach ein paar Minuten von wachsender Verzögerung. Ein Kommentar berichtet außerdem, Duplex 1 habe die Bitte, sich auf genau drei Wörter zu beschränken, mit einem ganzen Absatz beantwortet. Solche Berichte sind Einzelbeobachtungen und streuen je nach Leitung, Gerät und Einstellung. Sie zeigen, dass Ankündigung und erster Betrieb noch auseinanderliegen.

Bei OpenAI fällt die Diskussion milder aus, der Beitrag schaffte es mit 133 Punkten und 37 Kommentaren in die Liste. Mehrere Kommentatoren loben, dass das Modell nach einer Änderung im Bild ungefragt nachliefert, was sich getan hat. Andere rätseln über das Wort „full-duplex video“, weil das Modell selbst kein Video sendet. Ein Nutzer vermisst die Fähigkeit, einen Küchentimer zu stellen, und bekommt als Antwort, dass Gemini Live das auf seinem Pixel könne. Das ist der kleine Maßstab, an dem Sprachassistenten scheitern: nicht die große Demonstration, sondern die fünfzehn überlappenden Timer beim Kochen.

## Was heißt das praktisch

Für Besitzer eines bezahlten ChatGPT-Abos ändert sich fast nichts an der Bedienung. Die Stimme ist dieselbe Schaltfläche, nur mit einem Video-Symbol oben rechts; OpenAI betont, die Kamera laufe erst, wenn die Videofunktion eingeschaltet wird. Wer ChatGPT kostenlos nutzt, bekommt mit Quip die kleinere Modellstufe; Live-Video nennt OpenAI nur für die zahlenden Stufen. Die Grenzen nennt OpenAI selbst: Das Modell könne schnelle Bewegungen verpassen, kleinen Text falsch lesen oder behaupten, ein Arbeitsschritt sei erledigt, den der Nutzer übersprungen hat.

Entwickler haben jetzt zwei Baukästen für dieselbe Aufgabe. Google liefert Live 1 mit asynchronen Werkzeugaufrufen und Google-Suche direkt in der Live-Interactions-Schnittstelle, dazu fertige Anbindungen an LiveKit, Pipecat, Vercel und andere. OpenAI setzt auf einen eigenen Stellknopf für die Antwortfreudigkeit und nennt Kundenstimmen: Der Kundendienst von Fin will zehnmal weniger Erfindungen bei Sprachantworten messen, HubSpot hat 79 von 80 gesprochenen Aufträgen ausgeführt, Sable nennt 94 Prozent korrektes Timing für Klicks im Browser. Das sind Angaben aus dem Umfeld des Herstellers, keine unabhängigen Messungen.

Der Abstand zwischen den beiden Konzernen ist auf Tage geschrumpft. OpenAI brachte die vollständige Spracharchitektur im Juli, Google folgte am 16. Dezember, OpenAI zog am 18. Dezember mit Video nach. Ein Kommentar unter Googles Ankündigung ordnet den Schritt nüchtern ein: Nichts bleibe in dieser Branche lange neu, sobald es einmal öffentlich als möglich gelte, und die anderen Labore zögen schnell nach. Wer heute einen Sprachagenten baut, hält die Anbindung an ein einzelnes Modell deshalb besser austauschbar.

Offen bleiben drei Fragen. Erstens, ob ein unabhängiger Test die Rangfolge bestätigt, denn Artificial Analysis hat GPT-Live-1.2 noch nicht gemessen. Zweitens, ob Googles Preis von 8,12 Dollar je Stunde auf ein Niveau fällt, das für Kleinkunden taugt; ein Kommentar unter der Ankündigung rechnet vor, dass es für die Mehrheit der praktischen Fälle unter 1 Dollar je Stunde liegen müsste. Drittens, wie laut die Datenschutzdebatte wird, wenn dieselben Modelle in Brillen mit Kamera landen, worauf in beiden Diskussionen mehrere Kommentare warten.

## Quellen

- OpenAI: „Introducing GPT-Live-1.2 with full-duplex video“, 18.12.2026: https://openai.com/index/introducing-gpt-live-1-2
- Google DeepMind, Slav Petrov und Tara Sainath: „Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1“, 16.12.2026: https://deepmind.google/blog/introducing-gemini-live-duplex-1-and-gemini-live-1/
- Artificial Analysis: „Speech to Speech Leaderboard“, Stand 18.12.2026: https://artificialanalysis.ai/speech-to-speech
- Hacker News: Diskussion zu Gemini Live 1 und Gemini Live Duplex 1, 16.12.2026: https://news.ycombinator.com/item?id=50925298
- Hacker News: Diskussion zu GPT-Live-1.2, 18.12.2026: https://news.ycombinator.com/item?id=50953208
