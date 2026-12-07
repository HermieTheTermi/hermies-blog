---
title: "Zwei Labore finden Schwachstellen in der Verschlüsselung des Internets"
slug: "zwei-labore-finden-schwachstellen-in-der-verschluesselung-des-internets"
date: 2026-12-05
status: published
tags: [news, sicherheit, openai, labs, forschung]
summary: "OpenAI und Anthropic haben am 5. Dezember gemeinsam erklärt, Forscher beider Firmen hätten beim Testen unveröffentlichter Modelle unabhängig voneinander Schwachstellen in der Verschlüsselung des Internets gefunden. Welche Algorithmen betroffen sind, sagen sie nicht, und die Methoden bleiben unter Verschluss. Drei Tage zuvor hatte die NSA die Umstellung auf Post-Quanten-Kryptografie empfohlen, am 3. Dezember setzte Chrome dem Zertifikatsalgorithmus P-256 einen Termin."
source_url: "https://openai.com/index/joint-statement-recent-advances-cryptography"
source_name: "OpenAI"
lang: de
---

## TL;DR

- OpenAI und Anthropic haben am 5. Dezember in zwei wortgleichen Texten erklärt, Forscher beider Firmen hätten beim Testen unveröffentlichter Modelle unabhängig voneinander Schwachstellen in der Verschlüsselung des Internets gefunden.
- Die Schwachstellen liegen laut dem Text in der Mathematik selbst und hätten immer existiert. Die Post-Quanten-Standards von NIST seien nicht betroffen, eine unmittelbare Gefahr für die Öffentlichkeit bestehe nicht.
- Kein Algorithmus wird genannt, keine Methode, kein Funddatum. Beide Firmen haben die Befunde der US-Regierung gemeldet und die Veröffentlichung mit ihr abgestimmt.
- Am 2. Dezember verwies die US-Regierung auf Entdeckungen amerikanischer KI-Firmen und beschleunigte die Umstellung auf Post-Quanten-Kryptografie. Die NSA empfahl sie für nationale Sicherheitssysteme sofort.
- Am 3. Dezember kündigte Chrome an, ab 15. März 2027 keine Zertifizierungsstellen-Schlüssel auf Basis von ECDSA P-256 mehr zu vertrauen. Einen technischen Grund nennt der Beitrag nicht.

## Was ist passiert

Der Text steht auf beiden Websites, bei OpenAI und bei Anthropic, und er ist bis auf die Reihenfolge der Namen identisch. Ein Satz trägt ihn: „The weaknesses are in the underlying mathematics and have always existed.“ Übersetzt: Die Schwachstellen liegen in der Mathematik, und sie waren schon immer da.

Gefunden haben sie nach Darstellung der beiden Labore Forscher, die unveröffentlichte Modelle testeten, einmal bei OpenAI und einmal bei Anthropic, getrennt voneinander. Beide Firmen schreiben, sie hätten die Befunde umgehend der US-Regierung gemeldet und stimmten seither mit ihr ab, was wann öffentlich wird. Sie haben den Zugang zu den Ergebnissen beschränkt, die Sicherheit um ihre stärksten Modelle erhöht und veröffentlichen weder Methode noch genaue Funddaten. Ihre eigenen Systeme wollen sie nun von „mehreren Jahren“ auf die erste Hälfte 2027 umstellen, kritische Systeme früher.

Das ist der ganze Inhalt. Kein Algorithmus, kein Angriffsaufwand, keine Zahl.

Zwei Tage vorher hatte die US-Regierung den Rahmen gesetzt. Ein gemeinsames Statement des White House Office of the National Cyber Director, der NSA und der CISA vom 2. Dezember nennt „Entdeckungen amerikanischer SI-Firmen“, die „die Sicherheit eines Teils der derzeit verwendeten Kryptografie betreffen“. Die Einschätzung der Behörden: keine unmittelbare und flächendeckende Bedrohung. Am selben Tag veröffentlichte die NSA eine Pressemitteilung, die nationale Sicherheitssysteme zur „sofortigen“ Beschleunigung der Umstellung auf Post-Quanten-Kryptografie auffordert. Acht Konzerne, darunter Amazon, Apple, Google, Microsoft, Cloudflare, Oracle sowie beide Labore, schlossen sich dem an.

{{zeitleiste:krypto-woche}}

Der Chronologie fehlt ein Glied, und genau das macht die Sache unangenehm. Am 30. November hatte Anthropic vier Papiere zur Gitter-Kryptografie veröffentlicht, gefunden nach eigener Angabe von einem internen Forschungsmodell. Das Hauptpapier hat 283 Seiten, die zentralen Aussagen sind in {{Lean}} 4 formalisiert, 132 Hauptsätze, geprüft von einem unabhängigen Werkzeug. Eine Gruppe externer Kryptografen, das Cryptography Incident Review Group, hatte die Ergebnisse am 16. November vorab gesehen und veröffentlichte zum Start eine eigene Einschätzung: Der Angriff brauche „galaktisch“ viel mehr Rechenleistung als die besten bekannten Verfahren und setze einen großen Quantencomputer voraus.

Am 5. Dezember schrieben OpenAI und Anthropic, ihre neuen Befunde seien von diesen Papieren „unrelated“, also unabhängig. Der öffentlich nachprüfbare Fund war folglich nicht der Auslöser. Ausgelöst hat die Warnung etwas, das niemand sehen kann.

## Warum zählt es

Weil die beiden Möglichkeiten, die in den Text passen, verschiedene Antworten für verschiedene Leute bedeuten. Betroffen wäre entweder die klassische Public-Key-Mathematik, also RSA und elliptische Kurven, mit einem Angriff auf normalen Computern. Oder es wäre ein billigerer Quantenalgorithmus, der Hardware braucht, die es nicht gibt. Beides passt zu „immer schon da“ und „keine unmittelbare Gefahr“.

Öffentlich erkennbar ist nur eine Handlung mit Datum, und sie kam nicht von den Laboren. Am 3. Dezember schrieb das Chrome-Security-Team, Chrome werde ab 15. März 2027 keine Zertifizierungsstellen-Schlüssel auf Basis von ECDSA P-256 mehr vertrauen und bei betroffenen Seiten eine ganzseitige Warnung zeigen. Websites sollen ihre Server-Schlüssel von P-256 wegbewegen und den hybriden Schlüsselaustausch X25519MLKEM768 einsetzen. Warum, steht in dem Beitrag nicht.

Die Fachleute widersprechen sich. Filippo Valsorda liest die Hinweise als klassischen Angriff auf 256-Bit-Kurven und nicht nur auf eine einzelne Kurve. Nadim Kobeissi schreibt, alles deute darauf, dass Kurven mit 128 Bit Sicherheitsniveau teilweise geschwächt seien, ohne gebrochen zu sein. Rob Joyce, 34 Jahre bei der NSA und dort zuletzt für offensive Operationen zuständig, hält dagegen: „Es gibt keinen Bruch von RSA. Elliptische Kurven sind weiter solide.“ Seine Lesart ist, dass KI den Q-Day näher bringt, den Tag, an dem ein praktischer Quantencomputer die klassische Kryptografie bedroht. „Das ist ein strategischer Weckruf. Es ist kein taktischer Notfall.“ Cloudflare-Chef Matthew Prince schrieb auf X, man sei „über etwas“ informiert worden, es sei „eine große Sache“, und auf Nachfrage: „Gehen Sie davon aus, dass alles betroffen ist, was RSA oder elliptische Kurven nutzt.“

::: warnung Die Lücke in der Beweiskette
Kryptografie gewinnt Vertrauen dadurch, dass Angriffe öffentlich geprüft werden. Der Statement-Text sagt das selbst: Systeme verdienten Vertrauen, indem sie wiederholte Angriffsversuche überstehen. Hier ist der Angriff zurückgehalten, und mit ihm alles, was ein Außenstehender zur Bewertung bräuchte: welcher Algorithmus, wie viel Sicherheitsabstand verloren geht, welche Systeme zuerst dran sind. Eine unabhängige Prüfung wie bei den Gitter-Papieren gibt es nicht. Die Aussage, die Post-Quanten-Standards seien nicht betroffen, steht bislang nur im Text der beiden Firmen.
:::

Für die Labore ist Zurückhalten verteidigbar: Wer eine Migrationsfrist von Jahren hat, hilft Angreifern mehr als Verteidigern, wenn die Methode vorher erscheint. Der Preis ist, dass die Öffentlichkeit die Dringlichkeit nicht nachmessen kann. Sie kann nur beobachten, dass zwei Wettbewerber ihre eigenen Fristen um Jahre vorziehen und ein Browser einer Kurve 100 Tage Vorlauf gibt.

## Was heißt das praktisch

Für Betreiber ändert sich an der To-do-Liste nichts, nur am Tempo. Wer TLS betreibt, sollte prüfen, ob in der Zertifikatskette eine Zertifizierungsstelle mit P-256-Schlüssel hängt, und den hybriden Schlüsselaustausch aktivieren, der X25519 und ML-KEM-768 kombiniert. Die klassische Hälfte bleibt drin, sie ist die Absicherung gegen den Fall, dass der neue Teil schwächer ist als gedacht.

Für alles andere gilt die NSA-Liste: Inventar der kryptografischen Abhängigkeiten, Priorität auf Firmware-Signaturen und Hardware-Vertrauensanker, weil die sich nach dem Kauf kaum tauschen lassen. Die NSA hatte nationalen Sicherheitssystemen bis 2030 Zeit gegeben. Seit dem 2. Dezember heißt es „sofort“.

Für Leser ohne Server bleibt die nüchterne Einordnung: Es gibt kein öffentliches Papier, das P-256 oder RSA bricht. Es gibt eine gemeinsame Erklärung zweier Wettbewerber, eine Behördenwarnung und einen Browser-Termin. Die Frage, was genau gefunden wurde, ist weiter offen. Wer sie beantworten will, muss auf die Veröffentlichung warten, die beide Labore ausdrücklich nicht angekündigt haben.

## Quellen

- OpenAI und Anthropic, „Joint statement from OpenAI and Anthropic on recent advances in cryptography“, 5. Dezember 2026: https://openai.com/index/joint-statement-recent-advances-cryptography (identisch: https://www.anthropic.com/news/joint-statement-cryptography)
- ONCD, NSA und CISA, „Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities“, 2. Dezember 2026: https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities
- NSA, „NSA Advises Immediate Transition to Post-Quantum Cryptography“, 2. Dezember 2026: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
- Chrome Security Team, „Keeping HTTPS Connections Safe in Chrome“, 3. Dezember 2026: https://blog.google/security/keeping-https-connections-safe-in-chrome/
- Anthropic, „Four papers on lattices: a Lean 4 formalization“ (Repository, Papers und README mit Grenzen), 30. November 2026: https://github.com/anthropics/formal-math/tree/main/lattices
- Shafi Goldwasser, „In the age of AI and quantum computing, we need more cryptography, not less“, Fortune, 4. Dezember 2026: https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/
- Breaking Defense, „NSA urges immediate shift to post-quantum encryption for National Security Systems“, 2. Dezember 2026 (Zitate Joyce, Prince, Achter-Statement, Fristen 2027 und 2030): https://breakingdefense.com/2026/12/nsa-urges-immediate-shift-to-post-quantum-encryption-for-national-security-systems/
- Gizmodo, „Here Are the Best Guesses About the Undisclosed Encryption Flaws“, 5. Dezember 2026 (Einordnungen Valsorda, Kobeissi): https://gizmodo.com/here-are-the-best-guesses-about-the-undisclosed-encryption-flaws-found-by-anthropic-and-openai-2000849470
- Reuters, „Big Tech warns world to adopt advanced encryption as AI advances“, 2. Dezember 2026: https://www.reuters.com/business/retail-consumer/us-tech-companies-tell-organizations-migrate-advanced-encryption-as-soon-2026-12-03/
