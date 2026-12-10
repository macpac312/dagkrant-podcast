---
titel: "Simon Willison draait lokale modellen als Qwen in Datasette"
url: https://simonwillison.net/2026/Dec/9/running-local-llms/
bron: aitech
kind: aitech
gegenereerd: 2026-12-10T05:36:09
---

© simonwillison.net

Willisons plugin datasette-llama-server start llama-server uit llama.cpp als subprocess.

Draait elk GGUF-model van Hugging Face met een OpenAI-compatibele API.

Demo met Qwen 3.5 4B (2,7 GB) en Qwen 4 35B-A3B (58,8 GB), volledig offline.

Geen cloud nodig: analyseren en apps bouwen met Datasette Agent en Apps.

Cloudvrij analyseren

Simon Willison, bekend van Datasette en veel gebruikte tooling rond taalmodellen, heeft een nieuwe plugin uitgebracht: datasette-llama-server. De plugin start een llama-server-proces uit het open-source project llama.cpp en maakt zo lokaal draaiende modellen bruikbaar via Datasette Agent. In een video, onderdeel van zijn Datasette Advent-kalender (dag 9), laat hij twee modellen zien: Qwen 3.5 4B van 2,7 GB en Qwen 4 35B-A3B van 58,8 GB. Hij gebruikt ze om data te verkennen, vragen te beantwoorden en zelfs een dashboard te bouwen met Datasette Apps. Het belangrijkste punt: zodra de modellen eenmaal zijn geïnstalleerd, kan alles offline draaien. Voor wie met gevoelige data werkt, is dat het verschil tussen "mag dit naar een externe API" en "het blijft op mijn laptop".

Het ontwerp: een dunne laag over een sterk fundament

Technisch is de plugin bescheiden, en dat is een kracht. De hoofdrol is voor llama-server, dat volgens Willison een kleinood is: het serveert elk GGUF-model van Hugging Face met een OpenAI-compatibele API, zowel in de chat-completion- als de responses-variant, plus een nette JavaScript-interface. Daarnaast heeft de server HTTP-endpoints om nieuwe modellen te laden en de status te controleren, en die maken de plugin mogelijk. Wie de plugin installeert, krijgt in Datasette een pagina om het subprocess te beheren, modellen te kiezen en nieuwe vanaf Hugging Face te installeren. Omdat de API OpenAI-compatibel is, hoeft de rest van de Datasette-software niet te weten of er een lokaal of extern model achter zit. Die ontkoppeling is de echte les: wie de interface standaardiseert, kan de modelkeuze later vrij laten.

Wie de plugin installeert, krijgt in Datasette een nieuwe pagina om een llama-server-subprocess te beheren, inclusief het installeren van modellen vanaf Hugging Face.

Wat lokaal wel en niet oplost

Lokale modellen hebben een prijs. Het kleine Qwen-model past in 2,7 GB en draait op bijna elke moderne machine, maar zal bij complexe analyse eerder stranden. Het grote model van 58,8 GB vraagt een flinke werkstation, in de demo een Mac. Het is een afweging tussen privacy, kosten en kwaliteit. Frontier-modellen als Claude of die van OpenAI blijven in de cloud superieur; wie ze wil gebruiken, kan via dezelfde Datasette Agent een externe API aanroepen. Voor de Nederlandse praktijk is interessant dat dit precies de route is die organisaties met AVG-gevoelige gegevens zoeken: eigen data, eigen hardware, een open ecosysteem. De bronnen zeggen niets over prestaties of nauwkeurigheid van de lokale modellen; die claim moet de lezer zelf testen.

Conclusie

De plugin laat zien hoe volwassen het open ecosysteem rond lokale modellen is geworden: een dun stuk code is genoeg om een database-tool in een privé AI-analist te veranderen. Het is geen vervanging van de cloud, maar een geloofwaardig alternatief voor werk waarbij de data de deur niet uit mag.

▶ YouTube

Optimaliseer Qwen3.8 27B lokaal met uw eigen dataset: stapsgewijze handleiding

Bronnen:

 

simonwillison.net ↗

 • 

simonwillison.net ↗
