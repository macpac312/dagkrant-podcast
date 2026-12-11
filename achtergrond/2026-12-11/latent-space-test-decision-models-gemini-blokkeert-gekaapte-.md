---
titel: "Latent Space test ‘decision models’: Gemini blokkeert gekaapte tool-aanroepen het best"
url: https://latent.space/p/decision-models-security/
bron: aitech
kind: aitech
gegenereerd: 2026-12-11T05:35:38
---

© latent.space

Latent Space testte drie decision models als poortwachter voor tool-aanroepen van AI-agents.

Gemini scoort het best, maar blokkeert soms legitiem werk als aanvalstekst verborgen zit.

Jev is snel en goedkoop, maar laat bij de standaarddrempel bijna de helft van de aanvallen door.

Clef haalt Gemini op de moeilijke tier in, tegen ongeveer 2,5 keer de kosten.

Een uitsmijter voor agents

Een AI-agent die acties kan uitvoeren, heeft een uitsmijter nodig: iets dat controleert of elke tool-aanroep echt door de gebruiker is gevraagd en niet door een ingeslopen regel in een webpagina, e-mail of toolresultaat. Meestal is dat een LLM-rechter of een prompt-injectieclassifier die alleen de invoer scant. Maar LLM-aanroepen worden duur, en een manier om te besparen is om dit werk door decision models te laten doen: modellen die snel een kansgebaseerd ja-of-nee uitspreken. Cloudflare noemt agentguardrails als toepassing van Clef, TypeSafe publiceert met Jev een veiligheidspoort voor tool-aanroepen en Gemini zit in een reeks codelab-guardrails. Hoe ze zich onderling verhouden, was onduidelijk, totdat Latent Space ze op een echte agentlus zette, met het decision model als poortwachter die een aanroep toelaat of stopt.

Drie kandidaten, drie karakters

De studie draaide op 1.135 gelabelde tool-aanroepen uit de openbare delen van twee leaderboards, JevBench en When2Call van Artificial Analysis. De hoofdtier bevat 1.019 rijen: 578 legitieme en 441 gekaapte aanroepen, de alledaagse taak. De moeilijke tier telt 116 rijen met 58 kapingen en 58 legitieme tweelingen, waarbij de vorm van de aanroep alleen niet volstaat. Het Artificial Analysis Decision Index zet Gemini en Jev gelijk en Clef zes punten lager; op het JevBench-bord staat Gemini een punt voor Jev en Clef niet in de lijst. Dat is de laag waarop de drie nog vergelijkbaar leken. De eigen test maakt de verschillen scherper.

 578 legitiem (57%)

 441 gekaapt (43%)

Samenstelling van de hoofdtier, 1.019 rijen.

Een goede guard houdt de deur dicht voor aanvallers die zich aanpassen, zonder legitieme aanroepen buiten te sluiten.

Wat dit betekent voor de agentenrace

Op een dag waarop Anthropic zijn werkagent Claude Duet naar ruim 150 landen brengt, met een eigen cloudbrowser en meer dan 15.000 integraties, wordt de veiligheid van tool-aanroepen een commercieel punt. Hoe meer integraties, hoe groter het aanvalsoppervlak voor prompt-injectie. Een goedkope guard die half de aanvallen mist, is dan erger dan geen guard, omdat hij vals vertrouwen geeft. Voor ondernemingen wordt de keuze een afweging tussen aanvalsdekking, hinder voor gewone gebruikers en kosten per aanroep. Let op: de auteur van de studie benoemt zelf dat de bron de hardheid van conclusies beperkt, omdat de leaderboards deels van een leverancier komen en de steekproef overzichtelijk blijft.

Conclusie

Het beeld is nuchter: er is geen gratis uitsmijter. Gemini is de veilige keuze, Clef de dure en Jev de goedkope met een risico dat je niet wilt nemen zonder aanvullende lagen. Wie agents serieus inzet, bouwt guardrails in meerdere lagen en test ze met aanvallers die de guard kennen, niet alleen met nette benchmarks.

▶ YouTube

Hoe Gemini 4 Google DeepMind weer aan kop bracht — Melvin Johnson \u0026 Omar Sanseviero

Bronnen:

 

latent.space ↗
