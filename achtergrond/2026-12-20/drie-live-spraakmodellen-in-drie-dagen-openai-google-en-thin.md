---
titel: "Drie live-spraakmodellen in drie dagen: OpenAI, Google en Thinking Machines"
url: https://latent.space/p/ainews-gpt-live-1-2/
bron: aitech
kind: aitech
gegenereerd: 2026-12-20T05:38:24
---

© latent.space

OpenAI, Google en Thinking Machines brachten binnen enkele dagen live-interactiemodellen uit.

Deze duplex-modellen luisteren en praten tegelijk, zoals mensen in een gesprek.

Volgens Latent Space liggen de kosten onder het minimumloon per uur.

GPT-Live-1.2 voegt video toe en laat een frontend taken doorgeven aan een denkend backend-model.

Drie lanceringen, één richting

Latent Space telde drie lanceringen van live-interactiemodellen in drie dagen. Google bracht op 16 december Gemini Live Duplex 1 en Live 1 uit, het eerste volledig duplex audiovisuele model van het bedrijf, dat debuteerde op de eerste plaats van de Artificial Analysis Speech-to-Speech Index met 90,9 punten. Een dag later volgde Thinking Machines met Inkling Interaction, een model met 410 miljard parameters in totaal en 11,6 miljard actieve, dat een gesprek kan voeren terwijl het gereedschapsaanroepen en achtergrondtaken coördineert. OpenAI sloot aan met GPT-Live-1.2, dat het duplex-audiomodel GPT-Live-1 uitbreidt met video. Latent Space meldt dat dit model de concurrentie op benchmarks overtrof. Alle drie mikken op hetzelfde doel: een stem die niet meer wacht op de beurt, maar meeluistert en reageert terwijl je nog praat. De prijs ligt volgens de bron onder het minimumloon per uur.

Van pijplijn naar duplex

Wat is er nu eigenlijk nieuw? OpenAI's eigen cursus beschrijft hoe de oude pijplijn, spraak naar tekst, taalmodel en tekst naar spraak, plaatsmaakte voor GPT-Realtime met native audio maar vaste beurten, en nu voor GPT-Live met continue audio en video en asynchrone delegatie. Het live-model beslist meerdere keren per seconde of het spreekt, luistert of pauzeert. Met de nieuwe API kan een ontwikkelaar een eigen agent aansluiten; het backend-werk gaat door als de gebruiker onderbreekt en de app bepaalt of een taak wordt afgebroken. Bij delegatie kunnen tot acht videoframes en vijftien seconden recente audio mee, en bij 90 procent van het contextvenster van 128K start het systeem een vervangende stem-engine met maximaal 8.192 tokens gespreksgeschiedenis. Google zet daar 0,39 seconden tot eerste audio tegenover, ruim drie keer sneller dan Gemini 3.8 Live.

Instelling GPT-Live

Waarde

Videobeelden per delegatie

tot 8

Meest recente audio (opt-in)

15 s

Vervangende stem bij vol context

90% van 128K

Gesprekshistorie bij overdracht

8.192 tokens

Delegatie- en contextlimieten uit de GPT-Live API-documentatie.

De frontend ziet, luistert en praat; het denkwerk gaat naar een backend-model dat niet door het gesprek wordt onderbroken.

Wat dit betekent voor gebruikers en ontwikkelaars

Voor gebruikers verandert vooral het ritme van een gesprek: onderbreken, hardop nadenken en iets laten zien kunnen eindelijk door elkaar lopen. De breedte van het aanbod, Google meldt meer dan 70 talen en meer dan 2.000 stemmen voor Live 1, geeft aan dat dit geen demonstratie meer is. Voor ontwikkelaars ligt de belangrijkste verschuiving in de scheiding tussen de snelle, praatzieke frontend en een trager denkend backend-model, waardoor ze het eigen agentsysteem kunnen laten staan. Tegelijk blijft onzeker hoe betrouwbaar het geheel is: de bron geeft geen cijfers over fouten, en Thinking Machines biedt de API aanvankelijk alleen aan geselecteerde partners. Ook de kosten zijn een belofte die nog moet blijken in dagelijks gebruik. Wie de voordelen wil benutten, doet er goed aan te testen hoe het model reageert op onderbrekingen en op stilte. Dat geldt zeker voor toepassingen met een directe consequentie, zoals vertalen of klantcontact, waar een verkeerd begrepen zin meer kost dan een iets tragere reactie.

Conclusie

Spraak is daarmee niet langer een interface bovenop een taalmodel, maar een eigen architectuur met een kijkende, luisterende frontend en een denkende achterkant. Dat de drie grote spelers in dezelfde week uitkomen, wijst op een gedeelde overtuiging dat gesprek en video de volgende gebruikerslaag worden. Het wachten is nu op bewijs buiten benchmarks: hoe vaak het model verkeerd invalt, en wie betaalt als het fout gaat.

▶ YouTube

Drie live-spraakmodellen in drie dagen: OpenAI, Google en Thinking Machines 2026

Bronnen:

 

latent.space ↗
