---
titel: "'Anthropic schortte ons op in de drukste week van het jaar': klacht van ontwikkelaar trekt veel aandacht"
url: https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/
bron: aitech
kind: aitech
gegenereerd: 2026-12-02T05:37:56
---

© weli.dev

Anthropic blokkeerde de API-toegang van weli.dev in de week na Black Friday, zonder uitleg.

Een week eerder waarschuwde de inferentieprovider voor verkeer dat op distillation leek: de testsuite.

Het bedrijf bood een eigen sleutel, logs en een gesprek aan, maar kreeg geen antwoord.

Het stuk haalde op Hacker News ruim 450 punten: afhankelijkheid van één modelaanbieder is een bedrijfsrisico.

Een blokkade op het slechtste moment

Voor webwinkels is de week na Black Friday de drukste van het jaar: klanten vragen waar hun bestelling blijft, sturen retouren in en eisen terugbetalingen. Weli.dev bouwt een AI-supportagent die precies dat werk uit handen neemt, en draait daarvoor op een Claude-model van Anthropic. Volgens de blog van het bedrijf hield dat model op een middag op met antwoorden. Er was geen e-mail vooraf en geen toelichting achteraf; elk verzoek kreeg dezelfde regel terug, en die ene regel is volgens de auteur nog steeds de enige uitleg. Een week eerder had de Trust & Safety-afdeling van de inferentieprovider al gemeld dat een deel van het verkeer 'inconsistent met het gebruiksbeleid van Anthropic' leek. In gewone taal: het zag eruit als distillation, het trainen van een eigen model op de antwoorden van Claude. Weli.dev kreeg 24 uur om te reageren. Het bedrijf zegt zelf geen modellen te trainen en niet eens modellen van eigen makelij te hebben.

Waarom een testsuite op distillation lijkt

Wat de geautomatiseerde filters volgens weli.dev markeerden, was de eigen testsuite. Voor elke wijziging aan de agent draait het team een vaste set gescripte supportgesprekken, meerdere keren, op de huidige en de aangepaste versie, waarna een model de antwoorden beoordeelt. Zo vang je een regressie voordat een klant van een webwinkel er last van heeft. Van buitenaf is dat patroon lastig te onderscheiden van het oogsten van modeluitvoer: veel bijna identieke prompts, in salvo's, op een rij. Dat is het wezenlijke dilemma van misbruikdetectie. Aanbieders van grote taalmodellen hebben goede redenen om distillation tegen te gaan, want het is een manier om de investering van een concurrent af te romen. Maar de signalen waarop ze letten, volume, herhaling en structuur, zijn ook het handschrift van elke serieuze evaluatiepijplijn. Het bedrijf zegt dat het juist die vraag stelde: hoe herkent Anthropic dit verkeer als evaluatie? Het bood een aparte sleutel aan die op een allowlist kon, plus metadata.

Het is moeilijk een negatief te bewijzen, dus ik bood alles aan wat ik had: onze code, lokale logs, productielogs en een gesprek.

Gevolgen: een leverancier die je niet kunt bellen

Voor de sector is de les dubbel. Wie een product bouwt op één modelleverancier, heeft een enkelvoudig storingspunt dat niet technisch maar bestuurlijk is: een beleidsbesluit of een filter kan je bedrijf plat leggen. Voor Nederlandse en Europese aanbieders van AI-diensten pleit dat voor multi-modelarchitecturen en voor contractuele afspraken over escalatie, ook al hebben kleine klanten daar weinig onderhandelingsmacht. Dat de zaak op Hacker News ruim 450 punten en 336 reacties haalde, laat zien hoe herkenbaar dit is. Tegelijk is er een tweede kant: we horen slechts één partij. Anthropic heeft niet publiekelijk gereageerd in het bronmateriaal, en misbruikbestrijding is lastig uit te leggen zonder detectiemethoden prijs te geven. Aanverwant nieuws laat zien hoe fel de strijd om data en modeluitvoer is: het Nederlandse Icecat eist €155 miljoen van OpenAI omdat GPTbot tot 1,4 miljoen keer per dag pagina's zou hebben opgevraagd. Toegang tot data, en tot modellen, wordt overal strenger bewaakt.

Conclusie

Of Anthropic hier terecht of onterecht handelde, valt op basis van één blog niet te beoordelen. Wel is de kern helder: geautomatiseerde handhaving zonder snelle menselijke beroepsroute is voor bedrijven die erop bouwen een operationeel risico. Aanbieders doen er goed aan evaluatieverkeer een formele plek te geven. Afnemers doen er goed aan hun afhankelijkheid te spreiden voordat het hoogseizoen komt.

▶ YouTube

'Anthropic schortte ons op in de drukste week van het jaar': klacht van ontwikkelaar trekt veel aandacht 2026

Bronnen:

 

weli.dev ↗
