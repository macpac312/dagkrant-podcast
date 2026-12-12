---
titel: "Simon Willison voegt GraphQL toe aan Datasette, met queries via Datasette Agent"
url: https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/
bron: aitech
kind: aitech
gegenereerd: 2026-12-12T05:37:31
---

© simonwillison.net

Willison werkte datasette-graphql bij: GraphQL-endpoint voor SQLite-data in Datasette.

Nieuw: Datasette Agent stelt de GraphQL-queries zelf samen.

In de demo vindt GPT-6.3 Astra een workaround voor per ongeluk gedenormaliseerde data.

Kleine tools met agents maken data toegankelijk; controle blijft nodig.

GraphQL erbij op dag elf

Simon Willison heeft op 11 december 2026, dag 11 van zijn advent-reeks, een nieuwe versie van de plugin datasette-graphql uitgebracht. De plugin voegt een GraphQL-endpoint toe aan Datasette, zodat gebruikers GraphQL-queries kunnen draaien op SQLite-data. In de nieuwe versie kan Datasette Agent die queries zelf samenstellen. Dat is het eigenlijke nieuws: niet de koppeling met GraphQL, die al bestond, maar dat een AI-agent de brug slaat tussen een vraag in gewone taal en een correcte query. Willison laat het zien in een video, een zogenoemd link post, en vermeldt daarbij dat hij maandelijks een gecureerde e-maildigest van de belangrijkste LLM-ontwikkelingen aanbiedt aan sponsors die tien dollar per maand betalen.

Het moment met GPT-6.3 Astra

Opvallend is een detail uit de demonstratie. Het nieuwe GPT-6.3 Astra van OpenAI bedenkt daar een creatieve workaround voor Willisons per ongeluk gedenormaliseerde pelican-data. Het is een klein voorbeeld van wat een model kan doen wanneer het data niet alleen leest maar ook herstelt: waar een mens de structuur zou moeten ombouwen, zoekt het model een route die toch een antwoord oplevert. Dat is niet zonder keerzijde. Een slimme omweg kan ook een fout in de structuur camoufleren, en de gebruiker ziet dan een werkend antwoord zonder te merken dat de onderliggende data niet klopt. De demo laat daarom twee kanten zien van dezelfde ontwikkeling: agents halen de drempel voor technische tools weg, en ze vragen tegelijk om een vorm van controle die de gebruiker zelf moet aanleren.

In de nieuwe versie kan Datasette Agent GraphQL-queries zelf samenstellen. — samenvatting van Simon Willisons aankondiging

Waar dit in het grotere plaatje past

Het bericht staat niet op zichzelf. OpenAI introduceerde net GPT-6.3 Astra met native audio en video en een persistent mode van meer dan een dag, en een Anthropic-paper schetst scenario's waarin AI rond 2029 explosief versnelt. Tegen die achtergrond is Willisons werk een nuchtere illustratie van de dagelijkse praktijk: kleine, open tools waarin een model een concrete taak overneemt. SQLite is overal, GraphQL is bekend bij ontwikkelaars, en de agent verbindt ze. Dat maakt het een goed voorbeeld van waar de waarde van AI nu zit. Niet in het grote model op zich, maar in de tooling eromheen die het inzetbaar maakt voor mensen die geen querytaal willen leren.

Conclusie

Dit is een klein bericht met een grote strekking. Wanneer een agent queries kan schrijven en data kan repareren, wordt de vraag wie de structuur van de data beheerst belangrijker dan wie de syntaxis kent. Voor verkennend werk met eigen datasets is dat winst; voor serieuze toepassingen blijft menselijke controle noodzakelijk. Willison laat beide zien: de kracht van de agent en de noodzaak om te weten wat hij onder de motorkap doet.

▶ YouTube

Simon Willison voegt GraphQL toe aan Datasette, met queries via Datasette Agent 2026

Bronnen:

 

simonwillison.net ↗
