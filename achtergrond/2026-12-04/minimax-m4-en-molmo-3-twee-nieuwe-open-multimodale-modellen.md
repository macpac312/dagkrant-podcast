---
titel: "MiniMax-M4 en Molmo 3: twee nieuwe open multimodale modellen"
url: https://github.com/MiniMax-AI/MiniMax-M4
bron: tech
kind: tech
gegenereerd: 2026-12-04T05:36:27
---

MiniMax brengt MiniMax-M4 uit, een open-weight, natively multimodaal mixture-of-experts-model.

Ai2 voegt aan Molmo 3 3D-begrip en grounding toe: objecten in de ruimte aanwijzen.

Molmo 3 komt in 4B- en 8B-formaat met data en trainingscode, alles open.

Open modellen blijven snel dichter bij gesloten concurrenten komen, vooral op specifieke taken.

Twee open modellen, twee strategieën

In dezelfde week verschenen twee open modellen die elk een andere strategie vertegenwoordigen. Het Chinese MiniMax publiceerde MiniMax-M4, een open-weight, natively multimodaal mixture-of-experts-model. Natively multimodaal betekent dat tekst, beeld en andere vormen vanaf het begin gezamenlijk worden getraind, en niet als losse onderdelen aan elkaar worden gekoppeld; bij een mixture-of-experts wordt per invoer slechts een deel van de parameters geactiveerd, wat efficiënt kan zijn. De release trok op Hacker News honderden reacties, wat duidt op grote belangstelling van ontwikkelaars. Uit de beschikbare bronnen blijkt overigens weinig over de exacte specificaties of benchmarkscores van MiniMax-M4, dus daarover valt hier niets te zeggen. Het Allen Institute for AI (Ai2) deed iets anders en bracht Molmo 3 uit: een vision-languagefamilie met open gewichten, data en code die ruimtelijk begrip toevoegt. Het is de laatste van vier releases uit het pakket Beyond the Model, een week van open onderzoeksreleases voor meer transparantie en verantwoording in AI.

Waarom 3D-begrip ertoe doet

Een visiontaalmodel kan een foto nauwkeurig beschrijven en toch niet begrijpen hoe ver een object staat of of een punt vanuit een andere hoek zichtbaar is. Dat beperkt toepassingen in robotica, augmented reality en 3D-reconstructie. Molmo 3 bundelt daarom meerdere ruimtelijke vaardigheden: afstand schatten, de oriëntatie van een oppervlak bepalen en hetzelfde punt in verschillende camerabeelden terugvinden, ook als het verborgen is. Daarnaast wijst het objecten aan op basis van een natuurlijke beschrijving met punten, segmentatiemaskers of 3D-bounding boxes. Volgens Ai2 verslaat Molmo 3 gesloten modellen als Gemini 4 Argon en GPT-6 Astra op point-to-depth en point-to-normal, en leidt het op multi-view pointingbenchmarks. Onder de open modellen, waaronder Qwen3.8-27B en Qwen3-VL, scoort het het best op 2D-pointing en gemiddeld op ruimtelijke vragen. Als basis voor een robotbesturingsmodel evenaart Molmo 3 4B Qwen-modellen van vergelijkbare grootte en doet het beter bij ruimtelijk lastige taken. Let op: dit zijn eigen metingen van Ai2.

Molmo 3 verslaat gesloten modellen op point-to-depth en point-to-normal. — Ai2, eigen evaluatie

Gevolgen voor Europa en de AI-race

Het belangrijkste is wat open releases betekenen voor het krachtenveld. Wanneer een non-profit als Ai2 gesloten modellen op een deeltaak kan verslaan en alle data en code deelt, wordt het moeilijker voor gesloten labs om hun voorsprong te verzilveren. Tegelijk onderstreept MiniMax de rol van Chinese bedrijven in het open-weight-landschap, op een moment dat Amerikaanse senatoren de handel in chips met China onder een vergrootglas leggen. Voor Europese onderzoekers en bedrijven, ook in Nederland, zijn open modellen een manier om onafhankelijk van Amerikaanse en Chinese platforms te blijven en gespecialiseerde toepassingen te bouwen, bijvoorbeeld voor logistiek, landbouw of industriële robots. De keerzijde: open gewichten maken misbruik moeilijker te beperken, en eigen benchmarks zijn zelden onafhankelijk getoetst. Het gesprek over testen, zoals de eval-awareness die OpenAI beschrijft, geldt dus ook voor open modellen.

Conclusie

De werkelijke spanning in deze berichten zit niet tussen Chinees en Amerikaans, maar tussen open en gesloten. Molmo 3 laat zien dat een kleine, open ploeg op een afgebakend terrein gesloten reuzen kan evenaren of verslaan; MiniMax-M4 laat zien dat de open race breed wordt gelopen. Wie op dit moment een model kiest, moet vooral letten op onafhankelijke metingen en het eigen gebruiksdoel. Open betekent niet automatisch beter, maar het maakt controle en eigen aanpassing mogelijk.

▶ YouTube

MiniMax Launches M4: 2.74 Trillion Open Model: Hands-on Testing

Bronnen:

 

huggingface.co ↗
