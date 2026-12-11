---
titel: "Black Forest Labs brengt Flung 8B uit: een taalmodel dat tekst ‘ontruist’ zoals een beeldgenerator"
url: https://the-decoder.com/black-forest-labs-releases-flung-8b-its-first-language-model-built-with-its-flux-image-generation-technique/
bron: aitech
kind: aitech
gegenereerd: 2026-12-11T05:35:38
---

© the-decoder.com

Black Forest Labs lanceert Flung 8B, zijn eerste taalmodel, gebouwd met de Flux-techniek.

Het model vormt tekst uit ruis en schrijft tot 6,5 tokens per stap.

Het is vanaf nul getraind op circa een biljoen tokens uit open datasets.

Diffusiemodellen zijn sneller, maar halen grote autoregressieve modellen nog niet in.

Tekst als een afbeelding behandelen

Black Forest Labs uit Freiburg, bekend van de beeldgenerator Flux, heeft zijn eerste taalmodel uitgebracht: Flung 8B, een samentrekking van “Flux” en “Language”. Het is een diffusietaalmodel, dus het past het principe achter moderne beeldgeneratoren toe op tekst. Een beeldmodel start met pure ruis en haalt die stap voor stap weg tot een plaatje overblijft. Een diffusietaalmodel doet hetzelfde met een hele passage. De meeste taalmodellen schrijven autoregressief, van links naar rechts, met een volledige doorloop per token. Een diffusiemodel werkt aan veel posities tegelijk en kan eerdere woorden nog herzien. Flung schrijft in blokken van 128 tokens, waarbij de prompt en de al bestaande tekst als basis dienen voor het volgende blok.

Een jong vakgebied met snelle spelers

Tekstdiffusie is nog jong. Onderzoek begon rond 2022, maar brede aandacht kwam pas in 2025, toen het startup Inception met Mercury, een familie diffusiemodellen met focus op code, lanceerde en Google DeepMind in mei 2025 met Gemini Diffusion volgde. Kleine diffusiemodellen kunnen inmiddels meedoen met gewone modellen van vergelijkbare omvang: Mercury Coder presteerde op codetests ongeveer gelijk aan Gemini 2.0 Flash-Lite en GPT-4o-mini. Tegen grote autoregressieve modellen halen ze het nog niet, maar ze zijn sneller. Dat voordeel kan juist bij programmeren lonen, waar kaders en standaardstructuren lange stukken voorspelbaar maken. De meeste diffusietaalmodellen leren door woorden te maskeren en terug te laten vullen; Flung kiest een andere weg en voegt ruis toe aan getalrepresentaties, zoals Flux dat bij pixels doet.

Model

Jaar

Aanpak

Mercury (Inception)

2025

diffusie, code

Gemini Diffusion

mei 2025

diffusie, Google DeepMind

Flung 8B (BFL)

nu

ruis op vectoren, vanaf nul

Diffusietaalmodellen uit de bron.

Een diffusiemodel werkt aan veel posities tegelijk en kan eerdere woorden nog herzien, waar autoregressieve modellen links naar rechts schrijven.

De kring rond de AI-nieuwsdag

Het past in een dag waarop Anthropic werkagent Claude Duet in ruim 150 landen uitrolt en Google betere, goedkopere spraakherkenning lanceert. Het contrast is leerzaam: de grote labs concurreren op agentgedrag en integraties, terwijl een beeldspecialist het fundament van tekstgeneratie ter discussie stelt. Voor gebruikers draait het om latentie en kosten per token; als Flung of een opvolger op code kwaliteit levert tegen een fractie van de wachttijd, verschuift de afweging in agentlussen waar elke seconde zich vermenigvuldigt.

Conclusie

Flung 8B is geen kandidaat om de grootste modellen te verslaan, en dat beweert BFL ook niet. Het is een bewijs dat beeld-technieken naar tekst vertalen en dat snelheid een eigen vorm van kwaliteit is. De echte test volgt in onafhankelijke benchmarks: pas daar blijkt of 6,5 tokens per stap een gimmick is of een nieuwe route.

▶ YouTube

FLUNG 8B: Het eerste taalmodel van Black Forest Labs, lokaal getest.

Bronnen:

 

the-decoder.com ↗
