---
titel: "Datasette Agent: AI-assistent die data in SQLite analyseert"
url: https://simonwillison.net/2026/Dec/5/datasette-agent/
bron: aitech
kind: aitech
gegenereerd: 2026-12-06T05:40:23
---

© simonwillison.net

Simon Willison toont Datasette Agent: een AI-assistent die data in SQLite analyseert.

De demo koppelt de agent aan Datasette Charts, inclusief annotaties bij een grafiek.

De plug-in datasette-llm krijgt een eigen commando voor API-sleutels en modellen.

Een previewinstantie met GitHub-login laat iedereen het uitproberen.

Een assistent bij de database

In dag vier van zijn Datasette-adventsreeks presenteert Simon Willison Datasette Agent, een AI-assistent die helpt data in SQLite-databases te analyseren en te verkennen. De presentatie is een video, opgenomen op de previewinstantie agent.datasette.io. Daar log je in met GitHub, wat volgens Willison puur dient om misbruik te ontmoedigen. Het idee is eenvoudig en toch een verschuiving. Datasette is al jaren een manier om een SQLite-bestand direct bruikbaar en doorzoekbaar te maken. Met de agent hoeft de gebruiker geen SQL te kennen: je stelt een vraag in gewone taal, de assistent onderzoekt de tabellen, formuleert de queries en legt uit wat hij vond. Willison heeft ook de homepage van datasette.io bijgewerkt om de adventskalender te tonen.

Grafieken met uitleg

Het meest in het oog springende onderdeel van de demo is de koppeling met Datasette Charts. De assistent maakt niet alleen een grafiek, maar kan er ook annotaties aan toevoegen. In de video vraagt Willison de agent een annotatie te plaatsen die een gat in de gevisualiseerde data verklaart. Dat is waardevoller dan het lijkt: een grafiek zonder context nodigt tot verkeerde conclusies, en een ontbrekende periode kan een storing, een wijziging in de dataverzameling of een echte daling zijn. Een agent die dat onderzoekt en vastlegt, doet het werk van een analist. Een tweede winst is herhaalbaarheid: omdat de analyse in een SQLite-bestand en in grafieken landt, kunnen anderen de vraag opnieuw stellen en de uitkomst vergelijken. Tegelijk blijft het zaak te controleren of de verklaring klopt. De bronnen tonen een demo, geen evaluatie: er staan geen cijfers over nauwkeurigheid of kosten in.

Een AI-assistent die data in een SQLite-database kan analyseren en verkennen, met annotaties in de grafiek.

Verwante techniek en gevolgen

Een tweede bericht dezelfde dag gaat over de onderliggende plumbing. Datasette Agent haalt altijd datasette-llm binnen, dat zelf LLM meebrengt. Datasette-llm voegt nu een subcommando datasette llm toe waarmee alle standaard LLM-commando’s beschikbaar zijn, zodat je een API-sleutel kunt configureren zonder LLM zelf op je PATH te hebben. Dat lost een praktisch probleem op voor wie Datasette via Homebrew of uv tool installeerde. Voor een brede lezerskring is dit relevanter dan het klinkt: het verlaagt de drempel voor journalisten, onderzoekers en kleine organisaties met data in SQLite. Zij kunnen binnen enkele minuten vragen stellen aan eigen gegevens. In Nederland, waar open data van overheden vaak als bestand wordt aangeboden, is dat een voor de hand liggende toepassing, mits gevoelige data niet naar een extern model gaat.

Conclusie

Datasette Agent is geen revolutie maar een vooruitgeschoven voorbeeld van waar data-analyse naartoe gaat: vraag, onderzoek en uitleg in één gesprek. De kracht zit in de combinatie met een eenvoudige, controleerbare basis: een SQLite-bestand en een grafiek met een annotatie die je kunt nalopen. Dat sluit aan bij de bredere trend van dit moment: agents die niet in een zwaar, voorgeschreven harnas zitten maar direct met gewone gereedschappen werken. Hier is dat gereedschap een database en een grafiekbibliotheek. Daarmee blijft de mens eindverantwoordelijk, al is de verleiding groot dat niet meer te controleren.

▶ YouTube

Datasette Agent - an AI assistant for analyzing data in SQLite (Datasette Advent Day 4)

Bronnen:

 

simonwillison.net ↗

 • 

simonwillison.net ↗
