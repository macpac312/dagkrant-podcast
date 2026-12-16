---
titel: "Google DeepMind lanceert Gemini Decision 2, Nvidia volgt met eigen beslismodel"
url: https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/
bron: aitech
kind: aitech
gegenereerd: 2026-12-16T05:34:18
---

© deepmind.google

Google DeepMind claimt met Gemini Decision 2 de top van de Artificial Analysis Decision Index (score 79).

Een beslismodel schrijft geen tekst maar geeft in één stap waarschijnlijkheidsscores per antwoordoptie.

Nvidia bracht dezelfde dag Nemotron 3.5 Decision uit: open-weight, 8 miljard parameters, aanpasbaar.

De categorie, in september gedefinieerd door Jev, verschuift van nichetool naar standaardonderdeel van agentsystemen.

Van tekstgenerator naar scorekaart

Google DeepMind presenteerde Gemini Decision 2 als 'frontier decision model'. Het verschil met de chatbots waar het publiek aan gewend is, zit in de uitvoer. Een generatief model schrijft woord voor woord een antwoord. Een beslismodel krijgt een invoer (tekst, beeld, audio, video of pdf) plus vaste vragen en geeft in één stap een kansscore per optie terug. Je kunt honderden ja/nee-, meerkeuze- of rubriekvragen tegelijk op dezelfde invoer loslaten, in milliseconden en volgens Google zonder kosten voor uitvoertokens: $0,10 per miljoen invoertokens, $0 voor uitvoer. Het model scoort volgens het bedrijf gedeeld hoogste op de Artificial Analysis Decision Index met 79 punten, dertien meer dan de voorganger, en haalt een end-to-end-latentie van 120 tot 170 milliseconden. Let wel: dit zijn de eigen cijfers van Google, aangevuld met verwijzingen naar de onafhankelijke index; een bevestiging door derden ontbreekt in het bronmateriaal.

Nvidia en de race om de kleine beslisser

Nvidia bracht dezelfde dag Nemotron 3.5 Decision uit, zijn eerste beslismodel: open-weight, aanpasbaar en 8 miljard parameters groot. Volgens TechCrunch zijn beslismodellen snelle, goedkope vervangers van grote taalmodellen voor simpele, herhaalbare taken, zoals kansen toekennen aan beslissingen, en worden ze veel samen met AI-agents gebruikt. De categorie werd dit jaar gevestigd door het startup TypeSafe AI, opgericht door een voormalig OpenAI-onderzoeker, dat in september het Jev-model uitbracht. In november was een kwart van alle modelverzoeken bij de AI-gateway van Vercel afkomstig van beslismodellen, vooral van Jev zelf. Het onderscheid van Nvidia: de gewichten zijn vrij te downloaden via Hugging Face, gebruikers kunnen het model nabijwerken met eigen data, en het is afgestemd op Nvidia-hardware. Amazon bracht al een klein open-weight beslismodel uit, Microsoft en Google bieden gesloten varianten aan, en ook Cloudflare en Perplexity doen mee.

Open tegenover gesloten, goedkoop tegenover duur

De twee lanceringen bieden twee verschillende antwoorden op dezelfde vraag. Google verkoopt een centraal gehost, multimodaal model met een scherpe prijs en een prestatiebewijs via een externe index. Nvidia levert een compact model dat je zelf kunt draaien, bijsturen en op elke grote cloud kunt hosten: Amazon, Google en Microsoft, plus OpenRouter, Baseten, Lambda en andere neoclouds. Nvidia noemt CrowdStrike, Docusign, SAP, ServiceNow, Harvey en Writer als eerste gebruikers. Voor Europese bedrijven is die keuze relevant: een open-weight model kan binnen de eigen omgeving blijven, wat bij gevoelige documenten of AVG-eisen zwaar kan wegen, terwijl een API-model sneller en breder inzetbaar is.

Wat dit betekent voor agent-systemen

In de bredere agent-economie past dit in een patroon dat ook uit andere cijfers spreekt. OpenAI meldt dat de top 10 procent van de bedrijven 8,1 keer zoveel tokens per gebruiker genereert als het midden, tegen 4,9 keer in mei. Wie zoveel tokens verstookt, wil de goedkoopste route voor de simpele beslissingen: is dit contract ondertekend, hoort deze klacht bij billing of IT, mag deze actie door? Een beslismodel vangt dat af zodat het dure model alleen de moeilijke gevallen krijgt. Daar staat tegenover dat een score een schijnzekerheid kan wekken: een hoge kans is nog geen feit. De door Nvidia beloofde doorverwijzing van lage-kans-beslissingen naar een mens is daarom het belangrijkste ontwerpdetail, niet de snelheid.

Conclusie

Beslismodellen worden het loodgieterswerk van AI-agents: onzichtbaar, snel, goedkoop en overal. De strijd tussen Google en Nvidia gaat daardoor minder over wie het slimste model heeft en meer over wie de standaardlaag levert. Voorlopig lijkt Google voorop te lopen in meetbare prestaties en Nvidia in vrijheid van gebruik. Het is verstandig om de index-score van 79 vooral als Googles eigen vlag te lezen, en pas conclusies te trekken zodra onafhankelijke tests en echte productiedata beschikbaar zijn.

▶ YouTube

Google DeepMind lanceert Gemini Decision 2, Nvidia volgt met eigen beslismodel 2026

Bronnen:

 

deepmind.google ↗

 • 

blog.google ↗

 • 

techcrunch.com ↗
