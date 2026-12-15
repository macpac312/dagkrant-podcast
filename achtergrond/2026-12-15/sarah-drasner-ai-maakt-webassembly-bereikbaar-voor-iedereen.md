---
titel: "Sarah Drasner: AI maakt WebAssembly bereikbaar voor iedereen"
url: https://simonwillison.net/2026/Dec/14/sarah-drasner/
bron: aitech
kind: aitech
gegenereerd: 2026-12-15T05:34:31
---

AI neemt veel van de toolchain- en bindingfrictie weg die teams van WebAssembly weghield.

Tegelijk groeit de vraag naar snelle, draagbare sandboxes voor code van AI-agents.

Een platformteam van Google-formaat is volgens Sarah Drasner niet meer nodig.

Wie WASM een paar jaar geleden afwees, moet het opnieuw bekijken.

Je hebt geen platformteam van Google-formaat meer nodig om erom te geven. — Sarah Drasner, via Simon Willison

Een oud idee, een nieuwe rekensom

Simon Willison citeerde op 14 december 2026 een korte passage van Sarah Drasner, uit haar stuk 'Recalculating How We Use WebAssembly'. Haar punt is nuchter: AI heeft de rekensom van WebAssembly veranderd. WASM is een compact binair formaat waarmee code uit allerlei programmeertalen veilig en vrijwel overal kan draaien, in de browser maar ook op servers en aan de rand van het netwerk. De technologie is al jaren beschikbaar, maar de praktische drempel was hoog. Teams moesten een eigen toolchain inrichten en bindings schrijven om WASM-modules aan andere talen te koppelen. Dat werk was zo bewerkelijk dat het vooral organisaties met een groot platformteam lukte. De rest schreef WASM af als interessant maar onpraktisch.

Wat er veranderd is

Volgens Drasner absorbeert AI een groot deel van die frictie. Wat vroeger weken ging kosten aan configuratie en koppelcode, kan nu grotendeels door een assistent worden geschreven. Dat verlaagt de kosten van WASM aanzienlijk. Tegelijk ontstaat er een nieuwe vraag: agents schrijven en voeren code uit, en die code moet ergens veilig draaien. Een sandbox die snel opstart en overal werkt, is precies waar WASM goed in is. Dat sluit aan op het andere nieuws van de dag: OpenAI en Google lanceren AI-systemen die zelfstandig een computer bedienen of taken uitvoeren, en Perplexity meldt dat 74 procent van zijn tokens naar agenttaken gaat. Hoe meer code een agent zelf produceert of uitvoert, hoe belangrijker de plek waar die code mag draaien.

Kanttekeningen en gevolgen

Drasner schrijft een opiniestuk, geen onderzoek, en de bron bevat geen cijfers. Of AI-gegenereerde bindings betrouwbaar genoeg zijn voor productiecode, is een open vraag; wie ze zonder controle overneemt, haalt nieuwe risico's binnen. Voor Europese bedrijven is er een tweede kant: een draagbare sandbox maakt het eenvoudiger om rekenwerk te verplaatsen tussen clouds, aan de rand van het netwerk en op eigen hardware, wat meer ruimte geeft aan wie minder afhankelijk wil zijn van één grote platformleverancier. De uitspraak dat je 'geen platformteam van Google-formaat' nodig hebt, is in dat licht ook een boodschap aan kleinere ontwikkelteams en start-ups.

Conclusie

De les is breder dan WebAssembly. Technologieën die om praktische redenen werden afgeschreven, kunnen opnieuw interessant worden als AI de kosten verlaagt. Drasner heeft een punt zolang agents code produceren die iemand moet isoleren. Het gevaar is dat een tool die dankzij AI makkelijk is geworden, onvoldoende wordt begrepen. Wie WASM nu opnieuw bekijkt, doet er goed aan eerst te meten wat de wisseling oplevert, en niet alleen te geloven dat de frictie weg is.

▶ YouTube

Sarah Drasner: AI maakt WebAssembly bereikbaar voor iedereen 2026

Bronnen:

 

simonwillison.net ↗
