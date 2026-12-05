---
titel: "Anthropic publiceert, net als OpenAI en Microsoft AI, zijn pretraining-curve"
url: https://latent.space/p/ainews-anthropic-joins-openai-and-mai-to-shows-its-pretraining-curve/
bron: aitech
kind: aitech
gegenereerd: 2026-12-05T05:38:54
---

© latent.space

Anthropic publiceert zijn pretraining-loss-curve, na OpenAI en Microsoft AI.

Curves zijn niet onderling vergelijkbaar: Anthropic gebruikte een eigen codebase als testset.

Sonnet 3.5, 3.6 en 3.7 hadden bijna gelijke loss, maar de capaciteitsscore steeg 130, 133, 140.

Rekenkracht (FLOP) alleen is een zwakke maat voor regulering, aldus Anthropic.

Waarom een curve nieuws is

Jared Kaplan heeft de pretraining-loss-curve van Anthropic gepubliceerd, van Claude 1 tot en met drie nog niet uitgebrachte interne modellen. Latent Space, die twee weken eerder de curve van OpenAI besprak, noteerde toen dat het succes van deze maat afhing van de vraag of Anthropic zou meedoen. Nu doet het dat, net als Microsoft AI (MAI). Een curve laat zien hoe het verlies daalt naarmate een model meer rekenkracht en data krijgt, en is daarmee het meest directe zicht op de grenzen van opschalen. Er is wel een kanttekening: MAI gebruikte met toestemming de testset van OpenAI, Anthropic gebruikte zijn eigen codebase, dus de curves kunnen niet op dezelfde schaal worden gezet. Ze zijn volgens Latent Space wel ‘close enough’ om patronen te vergelijken.

De les: loss is niet alles

Het opvallendste punt uit de publicatie is dat Anthropic zelf waarschuwt tegen overmatige focus op pretraining-loss. Volgens de grafiek hadden Sonnet 3.5, 3.6 en 3.7 vrijwel dezelfde loss, maar steeg de score op de eigen versie van de Epoch Capabilities Index van 130 naar 133 en vervolgens 140. Het basismodel bleef gelijk, de verbetering kwam uit post-training. Daarmee ondermijnt het bedrijf het simpele beeld dat meer rekenkracht automatisch betere modellen betekent. Bovendien schrijft het dat sturen op FLOP-aantal niet zou hebben gewerkt: de meeste Claude-modellen uit 2026 zouden onder de drempel van SB 53 blijven, zoals die eerder werd voorgesteld.

Bij Sonnet 3.5, 3.6 en 3.7 bleef het basismodel gelijk, terwijl de capaciteitsscore steeg van 130 naar 140.

Gevolgen voor beleid en sector

Voor beleidsmakers heeft dit directe consequenties. Veel regelgeving, ook de Europese, hanteert rekenkracht als maat voor risico: boven een bepaald aantal FLOP gelden strengere verplichtingen. Als capaciteit vooral uit post-training komt, kan een model met een bescheiden trainingsbudget toch ver komen, en ontsnapt het aan zulke drempels. Voor de sector is de publicatie ook een transparantiegebaar, vlak nadat discussie ontstond over hoe open labs zijn over veiligheidstests, zoals bij Apollo en OpenAI. Tegelijk blijft de vergelijkbaarheid beperkt, en kunnen de grafieken geen uitsluitsel geven over de vraag of opschalen tegen een muur loopt. Dat ze bestaan, is wel een verandering: wat eerst bedrijfsgeheim was, wordt een gedeelde basis voor discussie.

Conclusie

Dat drie grote labs hun curve delen is een stap vooruit, maar de grootste boodschap zit in wat Anthropic zelf zegt: loss is een slechte kompas. Wie regels bouwt op rekenkracht, meet de verkeerde grootheid. Het verstandiger aanknopingspunt is wat modellen daadwerkelijk kunnen, en dat vraagt om evaluaties waar onafhankelijke partijen echt bij kunnen.

▶ YouTube

Anthropic publiceert, net als OpenAI en Microsoft AI, zijn pretraining-curve 2026

Bronnen:

 

latent.space ↗
