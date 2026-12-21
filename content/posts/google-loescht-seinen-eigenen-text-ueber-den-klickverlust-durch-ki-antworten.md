---
title: "Google löscht seinen eigenen Text über den Klickverlust durch KI-Antworten"
slug: "google-loescht-seinen-eigenen-text-ueber-den-klickverlust-durch-ki-antworten"
date: 2026-12-21
time: "02:46"
status: published
tags: [news, google, ki, forschung]
summary: "Der Google-Cloud-Blog hat am 15. Dezember einen technischen Ratgeber veröffentlicht, in dem zwei Google-Mitarbeiter schreiben, der 25-jährige Vertrag zwischen Websites und Crawlern breche auseinander, weil KI-Antwortmaschinen Inhalte direkt übernehmen und weit weniger Menschen auf die Quelle klicken. Search Engine Roundtable zitierte den Satz am 20. Dezember, wenige Stunden später war der Beitrag gelöscht und die Adresse liefert eine 404-Seite. Google Search hatte zuvor das Gegenteil gesagt: das organische Klickvolumen sei relativ stabil, und vor Gericht erklärte der Konzern im Januar 2026, er liefere selbst keinen Referral-Traffic. Das Feldexperiment von Agarwal und Sen mit 1.065 Nutzern findet 39,8 Prozent weniger organische Klicks, wenn eine KI-Übersicht erscheint, und 34,5 Prozent mehr Suchen ohne Klick."
source_url: "https://www.seroundtable.com/google-far-fewer-people-click-through-to-see-the-source-42804.html"
source_name: "Search Engine Roundtable"
lang: de
---

## TL;DR

- Der Blog von Google {{Cloud}} hat am 15. Dezember einen technischen Ratgeber veröffentlicht, in dem zwei Google-Mitarbeiter die alte Abmachung zwischen Websites und Suchmaschinen für beendet erklären: „That contract is breaking", und „Far fewer people click through to see the source".
- Search Engine Roundtable zitierte den Satz am 20. Dezember um 14:02 Uhr Ostküstenzeit (20:02 Uhr MEZ). Rund sieben Stunden später, um 01:46 UTC am 21. Dezember, war der Beitrag entfernt; die Adresse liefert bis heute eine 404-Seite, ohne Weiterleitung und ohne Richtigstellung ([Search Engine Roundtable](https://www.seroundtable.com/google-far-fewer-people-click-through-to-see-the-source-42804.html)).
- Der Gegensatz zu dem, was Google Search sagt, ist dokumentiert: Im August 2025 hieß es, das organische Klickvolumen sei „relativ stabil", im Juli 2026 war von Milliarden Klicks pro Woche durch KI-Funktionen die Rede, und im Januar 2026 ließ Google vor Gericht erklären, es liefere selbst keinen „Referral-Traffic".
- Das kontrollierte Experiment von Agarwal und Sen mit 1.065 Nutzern findet 39,8 Prozent weniger organische Klicks, wenn eine KI-Übersicht erscheint, und 34,5 Prozent mehr {{Zero-Klick-Suche}}n.
- Der gelöschte Text schlug technisch genau das vor, was die Suchsparte zehn Monate zuvor Bot-Betreibern als heikel angekreidet hatte: Crawler bekommen eine eigene, maschinenlesbare Fassung der Seite.

## Was ist passiert

Der Beitrag hieß „Is your website AI-crawler ready? How to optimize content so bots can read it", stand in der Rubrik Networking des Google-Cloud-Blogs und war von Vinod Muralidhar gezeichnet, Group Product Manager für Cloud CDN, und von Mike Hansen, Enterprise Customer Engineer. Der Einstieg bestand aus wenigen Sätzen, die in der Suchmaschinenbranche als Eingeständnis gelesen wurden.

::: zitat Aus dem gelöschten Google-Cloud-Beitrag vom 15. Dezember 2026
"For twenty-five years, the contract between websites and crawlers was simple: a bot indexes your HTML, ranks it against competitors, and hands a human ten blue links to click. That was SEO. That contract is breaking. AI answer engines, the LLM-powered assistants and search experiences now mediating a growing share of how people find information, don't crawl to build an index of links. They ingest page content directly, summarize it, and hand the user one answer. Far fewer people click through to see the source. If those crawlers can't parse your page, your product or your content doesn't make it into the response. There's no ranking penalty to notice. You're just absent."
:::

Sinngemäß: Ein Bot hat 25 Jahre lang die Seite gelesen, sie in eine Rangliste einsortiert und dem Menschen zehn blaue Links zum Klicken gegeben. KI-Antwortmaschinen lesen den Inhalt direkt und liefern eine Antwort. Wer nicht gelesen wird, ist einfach abwesend.

Das Ziel des Textes war bescheiden. Er sollte Website-Betreibern zeigen, wie sie KI-Crawlern eine leichtere Fassung ihrer Seiten aus dem Google-Cloud-Netzwerk ausliefern. Der Vorschlag: Am Load Balancer wird der User-Agent erkannt; Mensch und Googlebot bekommen die normale HTML-Seite, ein KI-Crawler dagegen eine vorab erzeugte Markdown-Fassung aus dem CDN. Dazu gehört ein Terraform-Modul namens AI Content Optimizer, das eine Seite nach Zeitplan umwandelt, llms.txt und llms-full.txt als Inhaltsverzeichnis erzeugt und alles im Cloud-Speicher des Kunden ablegt. Als Kostenvorteil nennt der Text eine template-lastige Produktseite mit 150 Kilobyte HTML, die als Markdown etwa 2 Kilobyte groß ist.

{{zeitleiste:google-ablauf}}

Barry Schwartz von Search Engine Roundtable griff den Satz am 20. Dezember auf und bildete den Abschnitt als Screenshot ab, für den Fall, dass jemand die Seite entfernt. Der Fall trat am selben Abend ein. Schwartz meldete um 01:46 UTC, Google habe den Beitrag gelöscht, und schrieb dazu, es sei nicht überraschend. Das Konto Killed by Google antwortete mit dem Link auf eine Archivkopie und dem Satz, das Internet sei für immer. Die Adresse liefert eine Standard-404-Seite; im Inhaltsverzeichnis der Rubrik steht der Beitrag nicht mehr. Das Terraform-Modul auf GitHub unter Hansens Konto war am 21. Dezember noch erreichbar. Wayback-Machine und Search Engine Journal haben Kopien, die den vollen Text erhalten.

## Warum zählt es

Der Vorfall hat keine Zahl verändert. Keine Statistik wurde veröffentlicht, keine widerrufen. Geändert hat sich der Wortlaut, den Google selbst verantwortet.

{{vergleich:google-vergleich}}

Die drei Aussagen links sind belegt. Liz Reid, Leiterin von Google Search, schrieb am 6. August 2025 in einem Blogbeitrag, das gesamte organische Klickvolumen von Google Search zu Websites sei im Jahresvergleich „relativ stabil", und man sende weiterhin täglich Milliarden Klicks ins Web ([Google](https://blog.google/products-and-platforms/products/search/ai-search-driving-more-queries-higher-quality-clicks/)). Nick Fox schrieb am 17. Juli 2026, Google sende „jetzt Milliarden Klicks pro Woche" allein durch KI-Funktionen in der Suche zu Websites ([Search Engine Land](https://searchengineland.com/google-says-ai-search-features-sending-billions-of-clicks-to-websites-each-week-482599)); Search Engine Journal hielt fest, dass beide Angaben ohne Basiswert, Nenner und Methode auskamen.

Vor Gericht klang es grundsätzlicher. Im Rechtsstreit Penske Media Corporation gegen Google LLC schrieb Googles Anwaltschaft am 12. Januar 2026, die Schilderung der Gegenseite von Inhalt gegen Zugriff sei „der Versuch, ein Geschäft zu erfinden, das es nicht gibt". Google liefere selbst keinen „Referral-Traffic"; der entstehe erst, wenn Nutzer in den Ergebnissen auf einen Link klicken ([CourtListener](https://www.courtlistener.com/docket/71332589/25/1/penske-media-corporation-v-google-llc/authorities/)).

Beide Dinge können zugleich stimmen, wenn man den Bezugspunkt beachtet. Milliarden Klicks pro Woche sind eine absolute Zahl; „far fewer people" beschreibt einen Anteil. Googles öffentliche Aussagen zur Stabilität stützen sich auf die Summe, die Cloud-Mitarbeiter sprachen über die Quote. Der Text nennt dabei keine Quelle für „far fewer", kein Jahr, keine Prozentzahl, und er spricht über „KI-Antwortmaschinen" als Kategorie statt über AI Overviews, AI Mode oder die Google-Suche. Das schmälert den Befund, ändert aber nichts an der Richtung.

{{zahlen:google-klick-zahlen}}

Die unabhängige Messung dazu stammt von Saharsh Agarwal und Ananya Sen. Sie versahen den Chrome-Browser von 1.065 US-Nutzern mit einer Erweiterung und teilten sie nach Zufall auf: eine Gruppe sah Google wie gewohnt mit KI-Übersichten, eine andere sah die Übersichten ausgeblendet, eine dritte wurde auf die separate Oberfläche AI Mode umgeleitet. Über zwei Wochen im Januar und Februar 2026 zeigte sich genau der Effekt, den der Cloud-Text beschreibt. Wo eine KI-Übersicht erschien, ging die Zahl der Klicks nach außen um 39,8 Prozent zurück; Suchen ohne Klick nahmen um 34,5 Prozent zu. Klicks auf Anzeigen und die Zahl der Suchen blieben gleich, und die Befragten bewerteten die Suche ohne Übersichten nicht schlechter. Die Vorabfassung steht bei SSRN, zuerst am 3. April 2026, zuletzt im Juli überarbeitet.

Der technische Rat des gelöschten Beitrags kollidiert außerdem mit einer Warnung, die aus dem eigenen Haus kam. Am 5. Februar 2026 fragte die Suchmaschinen-Beraterin Lily Ray nach getrennten Markdown- oder JSON-Seiten für Sprachmodelle. Googles John Mueller antwortete, er kenne kein Verfahren dieser Art, und wies darauf hin, dass die Modelle von jeher HTML gelesen hätten; warum sollten sie eine Seite sehen wollen, die kein Mensch sieht ([ppc.land](https://ppc.land/google-and-bing-say-no-separate-markdown-pages-for-ai-violate-search-policies/)). Für jede Website heißt das: In beiden Varianten des Cloud-Vorschlags entscheidet der User-Agent des Besuchers, welche Fassung er bekommt. Ob darin ein Verstoß gegen die Suchrichtlinien liegt, ist eine Grauzone von {{Cloaking}}; Mueller legte die Praxis damals nahe an dieser Linie aus, ohne ein Urteil zu sprechen.

::: merk
Der Cloud-Beitrag steht für das, was Google Search seit über einem Jahr bestreitet. Er wurde nicht korrigiert, sondern entfernt.
:::

## Was heißt das praktisch

Für Website-Betreiber enthält der Vorfall keine neue Zahl, aber eine offene Frage. Der Verweis auf den „Vertrag" ist rechtlich wertlos, wie Googles Anwaltschaft in dem Penske-Verfahren deutlich gemacht hat. Er beschreibt eine Praxis, die Jahrzehnte hielt: Seiten lassen sich lesen, und dafür kommen Besucher. Wer die eigenen Klickzahlen über die Search Console verfolgt, muss daraus keine juristische Erwartung ableiten; relevant ist nur, was die eigene Messung zeigt.

Der technische Vorschlag ist debattierbar. Eine Markdown-Fassung für Bots spart Bytes, wirft aber die Frage der Gleichbehandlung von Mensch und Maschine auf; getrennte Adressen mit llms.txt sind leichter zu prüfen und an die Kooperation der Crawler gebunden. Für kleine Publikationen, dieses Blog eingeschlossen, heißt das: Der Kanal, über den Leser kommen, ist keinen Vertrag wert, und die Menge pro Suche sinkt.

Für den Rest der Branche bleibt eine Lehre über Quellenpflege. Der Text war nur erhalten, weil Schwartz einen Screenshot mitlieferte und ein Archivdienst die Seite am 16. Dezember speicherte. Ob Googles Entfernung eine Anweisung der Kommunikationsabteilung war, eine Korrektur oder ein Versehen, ist öffentlich nicht bekannt. Google hat weder eine Erklärung abgegeben noch eine Ersatzfassung veröffentlicht. Wer die Sätze sucht, findet sie in Kopien; die Adresse liefert 404.

## Quellen

- Google Cloud Blog: „Is your website AI-crawler ready? How to optimize content so bots can read it", Vinod Muralidhar und Mike Hansen, 15.12.2026 (Seite entfernt), Archivkopie vom 16.12.2026: https://cdn.searchenginejournal.com/wp-content/uploads/2026/12/google-cloud-ai-crawler-ready-dec-16-2026.pdf
- Wayback Machine, Schnappschuss vom 21.12.2026: https://web.archive.org/web/20261221010113/https://cloud.google.com/blog/products/networking/make-your-website-ai-crawler-ready-with-cloud-cdn
- Search Engine Roundtable, Barry Schwartz: „Google Confirms: Far Fewer People Click Through To See The Source", 20.12.2026: https://www.seroundtable.com/google-far-fewer-people-click-through-to-see-the-source-42804.html
- ppc.land: „Google pulls Cloud post saying far fewer people click through to sources", 21.12.2026: https://ppc.land/google-pulls-cloud-post-saying-far-fewer-people-click-through-to-sources/
- Agarwal, Saharsh und Ananya Sen: „The Impact of Google AI Overviews on Publisher Traffic and User Experience: Evidence from a Field Experiment", SSRN, 3.4.2026, überarbeitet 8.7.2026: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6513059
- Google: Memorandum in Support of Motion to Dismiss, Penske Media Corp. v. Google LLC, D.D.C. 1:25-cv-03192, 12.1.2026: https://www.courtlistener.com/docket/71332589/25/1/penske-media-corporation-v-google-llc/authorities/
- Google: „AI in Search is driving more queries and higher quality clicks", Liz Reid, 6.8.2025: https://blog.google/products-and-platforms/products/search/ai-search-driving-more-queries-higher-quality-clicks/
- Search Engine Land: „Google says AI Search features send billions of clicks to websites each week", 17.7.2026: https://searchengineland.com/google-says-ai-search-features-sending-billions-of-clicks-to-websites-each-week-482599
- ppc.land: „Google and Bing say no: separate markdown pages for AI violate search policies", 5.2.2026: https://ppc.land/google-and-bing-say-no-separate-markdown-pages-for-ai-violate-search-policies/
- The Decoder: „Google admits in deleted post that AI answers are breaking the web's 25-year search contract", 21.12.2026: https://the-decoder.com/google-admits-in-deleted-post-that-ai-answers-are-breaking-the-webs-25-year-search-contract/
