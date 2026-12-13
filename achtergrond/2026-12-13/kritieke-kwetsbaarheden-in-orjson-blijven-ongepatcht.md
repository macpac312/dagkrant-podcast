---
titel: "Kritieke kwetsbaarheden in orjson blijven ongepatcht"
url: https://simonwillison.net/2026/Dec/11/unpatched-critical-vulnerabilities-in-orjson/
bron: aitech
kind: aitech
gegenereerd: 2026-12-13T05:34:18
---

Trail of Bits vond kritieke kwetsbaarheden in de Python/C-bibliotheek orjson.

De maintainer bracht geen gepatchte versie uit; ontwikkelaars moeten zelf handelen.

orjson staat op plek 155 van PyPI met 227 miljoen downloads per maand.

Verwijderen of overstappen op de fork meteorjson zijn de genoemde opties.

Een populaire bibliotheek zonder patch

Trail of Bits heeft kritieke kwetsbaarheden gevonden in orjson, een veelgebruikte Python/C-bibliotheek voor het parsen van JSON, meldt Simon Willison in een linkpost van 11 december 2026. De onderzoekers kregen de maintainer niet zover een gepatchte versie uit te brengen. Het advies van Willison is concreet: wie orjson gebruikt voor JSON uit onbetrouwbare bronnen, een zeer gangbaar gebruik, moet nu handelen. Je kunt de bibliotheek helemaal verwijderen of overstappen op de nieuwe fork meteorjson. Daarnaast is het zaak te controleren of software of bibliotheken waar je van afhankelijk bent orjson zelf gebruiken. Details van de kwetsbaarheden staan niet in het bericht; wat vaststaat is dat de leverancier geen fix heeft gepubliceerd, en dat dit juist een bibliotheek is die vaak tussen internet en applicatiecode zit.

Waarom dit de AI-sector raakt

De aantallen verklaren de ophef. Volgens gitranks is orjson de 155e populairste package op PyPI, met 227 miljoen downloads per maand. Dat een bibliotheek die zo breed wordt ingezet in de AI-toolketen, waar vLLM, AutoGPT, Streamlit en DSPy op leunen, een openstaand beveiligingsgat heeft, vergroot het belang. Het sluit aan op de bredere ontwikkeling van autonome systemen: OpenAI legt uit dat Codex in Persistent Mode dagenlang zelfstandig doorwerkt aan meerstaps-projecten, en AI-agenten verwerken steeds vaker externe JSON van API’s en tools. Hoe meer ongecontroleerde invoer, hoe belangrijker de robuustheid van de parser. Tegelijk laat de zaak de kwetsbaarheid van het open-sourcemodel zien: een bibliotheek met honderden miljoenen downloads kan afhangen van één maintainer die niet reageert op meldingen.

Een les in afhankelijkheden

Beveiligingsonderzoekers waarschuwen al jaren dat het open-sourceecosysteem rust op vrijwilligers. De orjson-zaak laat zien wat er gebeurt als een melding niet leidt tot een fix. Voor Nederlandse bedrijven en overheden die Python-AI-tooling gebruiken is de les praktisch: inventariseer afhankelijkheden, zoek naar orjson, en bepaal vóór er een officiële patch is hoe je blootstelling beperkt. De fork meteorjson biedt een uitweg, maar vraagt om beoordeling van de betrouwbaarheid van de nieuwe code.

Conclusie

Dit is geen alarm over een enkele bug maar over een structureel gebrek: kritieke infrastructuur zonder garantie op onderhoud. Wie orjson gebruikt voor onbetrouwbare invoer, moet niet wachten op een patch die misschien niet komt. Op middellange termijn moeten organisaties die op open source bouwen minder afhankelijk zijn van individuele maintainers, bijvoorbeeld door te sponsoren, te forken of alternatieven paraat te hebben.

▶ YouTube

Kritieke kwetsbaarheden in orjson blijven ongepatcht 2026

Bronnen:

 

simonwillison.net ↗
