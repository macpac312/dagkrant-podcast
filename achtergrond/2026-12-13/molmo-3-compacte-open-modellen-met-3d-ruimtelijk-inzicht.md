---
titel: "Molmo 3: compacte open modellen met 3D-ruimtelijk inzicht"
url: https://the-decoder.com/molmo-3-brings-open-source-3d-spatial-understanding-to-compact-vision-models/
bron: aitech
kind: aitech
gegenereerd: 2026-12-13T05:34:18
---

© the-decoder.com

Ai2 brengt Molmo 3 uit in versies van 4 en 8 miljard parameters, met open gewichten, code en trainingsdata.

Het model schat afstanden in meters en ziet welke kant oppervlakken op wijzen.

Afstandsschattingen zitten in 83 procent van de gevallen dicht bij de waarheid, tegen 62 procent bij Gemini 4 Argon.

Op sommige taken blijven gespecialiseerde of grotere modellen voor.

Van herkennen naar begrijpen

Visuele modellen herkennen doorgaans wat er in een foto staat, maar falen vaak bij ruimtelijke vragen: hoe ver staat dat object, welke kant wijst dit oppervlak op, waar zit hetzelfde punt vanuit een andere camerahoek? Het Allen Institute for AI (Ai2) wil dat gat dichten met Molmo 3. Het model schat afstanden in meters, bepaalt de oriëntatie van oppervlakken, koppelt punten tussen camerabeelden en geeft aan wanneer een punt in een van de beelden verborgen is. Op verzoek markeert het een object met een punt, trekt het de contour of tekent een driedimensionale omlijnende doos, zonder een apart model zoals Meta's SAM. Er zijn versies van 4 en 8 miljard parameters, en Ai2 publiceert naast de gewichten ook de code en de trainingsdata, wat verder gaat dan de open-weight-releases van veel andere laboratoria.

Waar het wint en waar niet

Volgens het technisch rapport van Ai2 liggen de afstandsschattingen van Molmo 3 voor losse punten in 83 procent van de gevallen dicht bij de werkelijke waarde, tegen 62 procent voor Gemini 4 Argon. De voorsprong is het grootst wanneer punten tussen meerdere beelden moeten worden gematcht en de afstand moet worden geschat; GPT-6 Astra blijft daar ver achter. Op Ai2's eigen benchmark voor oppervlakte-oriëntatie verslaat het model nipt de specialist Metric3D v2, maar op gevestigde benchmarks als NYUv2 blijven gespecialiseerde modellen voorop. Gemini 4 Argon is nog steeds beter in het markeren en uitsnijden van objecten. Bij vragen over ruimtelijke relaties is Molmo 3 het beste open model, al scoren enkele commerciële modellen hoger. Zelfs de 4B-versie presteert beter dan het veel grotere Qwen3.8-27B. Let op: dit zijn cijfers van de ontwikkelaar zelf.

Betekenis voor de markt

Het resultaat past in een bredere beweging: compacte, gespecialiseerde modellen die op een smal terrein grotere API-modellen overtreffen. Dat is relevant voor robotica, navigatie en hulpmiddelen die op een apparaat draaien, waar latentie en kosten tellen. Tegelijk maakt de openheid van Ai2 het controleerbaar, iets wat bij gesloten aanbieders ontbreekt, en dat is in een week waarin de sector discussieert over transparantie en toezicht een niet te onderschatten voordeel. De kanttekening is dat voorsprongen op eigen benchmarks niet hetzelfde zijn als voorsprong in de praktijk.

Conclusie

Molmo 3 bewijst niet dat klein beter is dan groot, maar dat gerichte training op ruimtelijke taken meer oplevert dan schaal alleen. Dat de data openbaar is, maakt de claim toetsbaar. Voor wie robots, camera’s of apparaten bouwt, is dit het meest bruikbare open uitgangspunt van het moment, met de beperking dat gespecialiseerde modellen op vertrouwde benchmarks nog gelden.

▶ YouTube

Molmo 3: compacte open modellen met 3D-ruimtelijk inzicht 2026

Bronnen:

 

the-decoder.com ↗
