---
titel: "Anthropic brengt Rattle uit, een formeel geverifieerde programmeertaal"
url: https://github.com/anthropics/rattle
bron: aitech
kind: aitech
gegenereerd: 2026-12-19T05:36:05
---

Anthropic lanceert Rattle als onderzoekstaal met formele verificatie, voor een tijd waarin AI code schrijft.

Bewijzen blijven geldig als een implementatie wordt vervangen, zolang de specificatie gelijk blijft.

Binnen een dag vond een onderzoeker drie bugs in de 'geverifieerde' parser.

Het bewijs is zo goed als de specificatie waartegen het wordt gevoerd.

Een taal voor machines die code schrijven

Anthropic heeft Rattle uitgebracht als onderzoekstaal met formele verificatie: wiskundig bewijs dat een programma doet wat de specificatie vraagt. De redenering is eenvoudig. Als taalmodellen straks het meeste code schrijven, kunnen mensen die niet meer regel voor regel nalezen; dan moet een machine de correctheid kunnen bewijzen. Het project staat open op GitHub en haalde ruim 600 punten op Hacker News. De bijbehorende demo is zlib-compressie en -decompressie, op drie manieren geïmplementeerd, allemaal bewezen conform dezelfde specificatie. Ze vormen een bewijsstuk voor het kernidee: een implementatie mag worden vervangen zonder dat bewijzen van programma's die haar gebruiken opnieuw hoeven. Dat verschilt van gewone tests, die gedrag steekproefsgewijs controleren. Rattle belooft zekerheid over alle invoer, binnen de grenzen van het contract.

Snelheid en de grenzen van het bewijs

De eerste prestatiecijfers van Anthropic zijn tweeslachtig. Op een AMD EPYC 9R45 draaide de assemblyversie bij het achtereenvolgens decomprimeren van benchmarkbestanden 1,56 keer zo snel als de snelle bibliotheek libdeflate. Bij het decomprimeren van één stukje data van 4 KiB in een vers proces haalde ze slechts 0,36 keer die snelheid. Daarnaast heeft de implementatie beperkingen: geen streaming en geen compressie met een vooraf gedefinieerde woordenlijst. Het referentiegedrag is een decoder van ongeveer 500 regels; of die identiek is aan de echte zlib wordt door testen gecontroleerd, niet bewezen. Dat laatste voert naar het probleem dat een onderzoeker binnen een dag blootlegde: bij drie syntactische eigenaardigheden wijst de geverifieerde parser programma's af die bedoeld lijken te zijn bruikbaar.

Bug in de parser

Wat faalt

1. Hint voor literal

String-, char- of byte-literal na een hint wordt geweigerd

2. Trait 'spec'

Laatste bound met naam spec breekt de traitdeclaratie

3. Target-clause

Na impl Copy als returntype geweigerd, zonder bounds ervoor

Drie bugs gemeld door modulovalue.com.

De parser doet precies wat de specificatie zegt; de specificatie zegt alleen iets anders dan de makers vermoedelijk bedoelden.

Wat dit betekent voor het AI-codeertijdperk

De discussie sluit aan bij het bredere beeld in dezelfde krant. Google brengt met Gemini Helium een model voor coderen en parallelle agents op de markt voor een derde van de prijs, en de investeerder Martin Casado zegt dat verdedigers in cyberveiligheid net zo goed van AI profiteren als aanvallers. Als code goedkoper en sneller ontstaat, wordt verificatie de schaarse schakel. Rattle probeert dat met bewijzen, maar de bugs tonen dat het probleem verschuift in plaats van verdwijnt: van 'klopt de code' naar 'klopt de specificatie'. Sceptici zullen zeggen dat het bewijsproces een schijnzekerheid geeft; voorstanders dat zelfs een lekkende specificatie veel kleiner en leesbaarder is dan miljoenen regels code. Beide kampen hebben gelijk, en het onderzoeksstatus van Rattle suggereert dat dat debat nu pas begint. Ook uit de cryptografie komt het signaal: Microsoft vervroegt zijn quantumveilige deadline naar eind 2027.

Conclusie

Rattle is een serieuze poging om vertrouwen in AI-geschreven code te schalen, en de drie bugs maken het idee niet minder waardevol. Ze leggen precies bloot waar de aandacht moet liggen: bij de specificatie, niet bij het bewijs. Wie verificatie ziet als keurmerk dat testen overbodig maakt, misleidt zichzelf. Wie het ziet als verschuiving van vertrouwen van miljoenen regels naar enkele honderden, ziet de echte winst. Dat de bugs binnen een dag opdoken, bewijst vooral dat openheid werkt.

▶ YouTube

Anthropic brengt Rattle uit, een formeel geverifieerde programmeertaal 2026

Bronnen:

 

xenospectrum.com ↗

 • 

modulovalue.com ↗
