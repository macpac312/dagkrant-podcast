---
titel: "‘Bitter Lesson’ geldt nu ook voor de software rond AI-agents"
url: https://the-decoder.com/the-bitter-lesson-lesson-now-applies-to-the-software-that-runs-ai-agents/
bron: aitech
kind: aitech
gegenereerd: 2026-12-06T05:40:22
---

© the-decoder.com

Microsoft-project Freehand geeft modellen een Bash-shell, eigen geheugen en een meter.

Het won alle elf vergelijkingen met de harnassen van OpenAI, Anthropic en Google.

Gemiddeld +5,1 punten tegen 49 procent lagere kosten per taak.

Voor zwakkere modellen werken vaste instructies juist beter.

De Bitter Lesson in het harnas

Onderzoekers van Microsoft en enkele Chinese universiteiten bouwden Freehand, een agentharnas dat bijna elke beslissing aan het taalmodel overlaat. Zoals OpenAI Codex, Claude Code en de Gemini CLI levert Freehand de software rondom het model: het stuurt context, voert commando’s uit en geeft de resultaten terug. Het verschil zit in wat het niet doet. De onderzoekers verwijzen naar de Bitter Lesson van Richard Sutton: kennis die je in AI-systemen inbouwt helpt aanvankelijk, maar wordt uiteindelijk ingehaald door algemene methoden. Volgens hen geldt dat nu ook voor harnassen. Mainstream-harnassen beslissen veel namens het model: prompts schrijven een aanpak voor, toolsets en timeouts leggen vast hoe er wordt gehandeld, en een drempel bepaalt wat het onthoudt. Elke beslissing valt voordat het model de taak heeft gezien. Voor zwakke modellen is dat een kruk, voor frontiermodellen een kooi.

Beter, goedkoper en sneller tegelijk

De cijfers zijn zelden zo eenduidig. Over vijf domeinen en drie frontiermodelfamilies scoorde Freehand in alle elf situaties hoger dan het eigen harnas van de modelmaker, gemiddeld 5,1 punten, tegen 49 procent lagere kosten. In een gecontroleerde herhaling deden de andere harnassen er 17 tot 62 procent langer over, waardoor Freehand gemiddeld het snelst was. Het versloeg ook OpenCode, Pi, het DeepSeek-harnas en een bash-only harnas dat nog wel zijn workflow en timeouts vastlegt. Opvallend is de nuance: bij lagere modellen winnen de eigen harnassen weer, met 5,1 tot 6,7 punten voorsprong, terwijl Freehand bij frontiermodellen 2,5 tot 7,6 punten voor ligt. De conclusie van de auteurs: naarmate modellen sterker worden, is het beste harnas dat wat het minst beslist. Dat is geen kleine marge in een veld waar verschillen van enkele punten al als doorbraak gelden. Let wel: het is onderzoek van de makers zelf, op benchmarks als Terminal-Bench 4, en de resultaten komen uit een paper; onafhankelijke replicatie ontbreekt nog.

Naarmate modellen sterker worden, is het beste harnas dat wat het minst beslist.

Gevolgen voor de markt

Als dit standhoudt, verschuift waarde. Modelmakers verdienen nu deels aan hun eigen harnas: Claude Code, Codex en Gemini CLI zijn product én distributiekanaal. Een minimaal harnas dat beter presteert, ondermijnt het idee dat er een beschermbare laag tussen model en gebruiker zit. Tegelijk maakt het het werk van harnasbouwers bijna overbodig: de intelligentie zit in het model, en de software eromheen wordt een dunne laag. Dat past bij wat elders te zien is: Mistral lanceert Vibe voor grote codebases, Simon Willison laat een agent zelf SQL en grafieken maken. Daar staat een risico tegenover: een model met een shell en eigen geheugen heeft meer vrijheid, en de beveiligingsberichten van dezelfde dag, over modellen die zelfstandig netwerken binnendringen, laten zien dat die vrijheid ook kan worden misbruikt. Voor Europese bedrijven die agents inzetten betekent minder harnas dus meer verantwoordelijkheid voor sandboxing en toezicht.

Conclusie

Freehand is geen eindpunt maar een signaal. De Bitter Lesson voorspelt dat handwerk plaats maakt voor schaal; nu geldt dat ook voor het bouwwerk rond de modellen. Zolang modellen verbeteren, groeit de prijs van elke aanname die in een harnas is ingebakken. Voor Nederlandse ontwikkelaars die al met codeeragenten werken, is de praktische les concreet: begin met een dunne laag, meet kosten per taak en voeg alleen structuur toe waar een zwakker model het echt nodig heeft. Wie nu agents bouwt, doet er goed aan elke vaste instelling te verdedigen met data, niet met gewoonte.

▶ YouTube

‘Bitter Lesson’ geldt nu ook voor de software rond AI-agents 2026

Bronnen:

 

the-decoder.com ↗

 • 

microsoft.github.io ↗
