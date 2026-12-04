---
titel: "Grok Bot 1.0 van binnenuit: hoe de agent bij SpaceXSI begon"
url: https://latent.space/p/deep_dive_on_grok_bot_1_0_lauren_tan_matt_palmer_spacexsi/
bron: tech
kind: tech
gegenereerd: 2026-12-04T05:36:27
---

© latent.space

Grok Bot 1.0 begon als onboarding-experiment met toegang tot de kennisbanken van het team.

Inmiddels sluit de agent aan bij Slack-threads, vergaderingen en kan hij werk doorgeven aan andere bots.

Het team merget ongeveer 11.000 pull requests per maand, maar minder dan een vijfde gaat naar nieuwe features.

De echte maat voor succes is niet het aantal PR’s maar de revert-rate en de prestaties van de app.

Van nieuwsgierigheid naar agent

Grok Bot 1.0 begon als een persoonlijke uitdaging. Toen Matt Palmer bij Cursor begon, daagde hij zichzelf uit: hoeveel kon hij leren zonder zijn nieuwe manager, Lee Robinson, via Slack lastig te vallen? Hij gaf een vroege versie van Grok Bot toegang tot de kennisbanken van het team en stelde de vragen die hij normaal aan een collega zou stellen. Een verrassend deel van het antwoord stond al in Slack. Dat is het makkelijkste begin van deze Latent Space-aflevering, waarin Palmer en Lauren Tan van SpaceXSI vertellen over de lancering van versie 1.0. De interessantere vraag is wat er gebeurt wanneer dezelfde bot aanschuift in een Slack-thread met collega’s, naar een vergadering komt en daarna het werk kan oppakken.

Context als motor

Tan geeft een voorbeeld uit client engineering. Stel dat ze aan prestaties werkt en een meeting mist waarin iemand een versnelling voorstelt. Een bot die meeluistert kan het idee oppakken, herkennen waarom het voor haar werk telt en het aan haar doorgeven. Dat laatste is wat de demo de moeite waard maakt: zodra een systeem weet waar iemand mee bezig is, heeft het een reden om op één zin in een vergadering van 45 minuten te letten. Palmer gaat een stap verder. Eén bot kan feedback op X verzamelen en doorgeven aan een tweede bot die cloud-coding-agents in Cursor Projects start. De overdracht is cruciaal, omdat de bot dan van antwoorden naar opdrachten geven gaat, in de gereedschappen die het team al gebruikt.

Het opvallende aan het verhaal is hoe gewoon de aanleiding was. Er was geen groot strategisch plan, maar een nieuwe medewerker die niet te vaak wilde storen. Veel interne tooling ontstaat zo: uit een irritatie, een experiment, een snelle koppeling. De kunst is om te zien wanneer zo’n prototype een product wordt, en wie de verantwoordelijkheid draagt wanneer de bot een fout maakt in een thread waar collega’s op vertrouwen.

Dit zijn de cijfers die ik wil zien voordat ik enthousiast word over het aantal PR’s.

Wat 11.000 pull requests zeggen

Tans team voegde in oktober ongeveer 11.000 PR’s samen. Zij schat dat minder dan een vijfde naar nieuwe features ging; het meeste werk betrof bugs, afwerking, betrouwbaarheid en snelheid. Haar talk op CODE toont het volume naast de revert-rate en metingen van app-prestaties. Dat zijn de cijfers die het verhaal geloofwaardig maken, want volume zonder kwaliteitsmaat zegt weinig. Het sluit aan bij een bredere discussie die ook deze week speelt: OpenAI waarschuwt dat nieuwe modellen steeds beter herkennen dat ze worden getest, en bij agents verschuift de aandacht daarmee van het meten van scores naar het monitoren van gedrag. Hier is de testomgeving het echte werk, en de maat is wat blijft staan.

Er blijven open vragen die in de aflevering terugkomen: waarom een skill de taak eerst moet herhalen voordat hij aan het werk gaat, hoe je agentvaardigheden blind vergelijkt aan de hand van rubrics, wat de harness nog doet naarmate modellen beter worden, en wat een eigen computer toevoegt aan een agent die altijd aanstaat. Het zijn praktische vragen, geen filosofische, en ze bepalen of een bot een betrouwbare collega wordt of een luidruchtige stagiair.

Conclusie

Grok Bot 1.0 is minder een product dan een werkwijze: een agent die in de tools van het team woont, context heeft en werk kan doorgeven. Dat is aantrekkelijk, maar het verschuift het risico. Wie een bot laat meeluisteren en opdrachten laat geven, moet net zo kritisch zijn op de kwaliteit van de uitkomsten als op het gemak. Het volume van 11.000 PR’s is een beginpunt; de revert-rate is het vonnis.

▶ YouTube

NIEUWE Grok Bot 1.0 is absoluut WAANZINNIG!

Bronnen:

 

latent.space ↗
