---
titel: "Mistral lanceert Vibe, een codeeragent voor grote codebases"
url: https://mistral.ai/products/vibe/
bron: aitech
kind: aitech
gegenereerd: 2026-12-06T05:40:23
---

© mistral.ai

Mistral lanceert Vibe, een codeeragent voor grote, oudere codebases.

In de demo onderzoekt Vibe een SSRF-aanval op EC2, schrijft een fix en opent een pull request.

De aankondiging kreeg ruim 350 punten op Hacker News.

Vibe moet het opnemen tegen Claude Code en Codex; bewijs ontbreekt nog.

Wat Mistral aankondigt

Mistral heeft Vibe gelanceerd, een codeeragent die het bedrijf omschrijft als gebouwd voor "chonky codebases": grote, vaak oudere softwareprojecten. Daarmee neemt Mistral het op tegen Claude Code en Codex, die dezelfde markt van zelfstandige codeeragenten bedienen. Mistral mikt op de ongemakkelijke werkelijkheid van veel bedrijven: miljoenen regels code, jaren geschiedenis en kennis die in hoofden en tickets verspreid zit. Op Hacker News kreeg de aankondiging ruim 350 punten, een teken van belangstelling onder ontwikkelaars, al zegt populariteit nog niets over prestaties. De marketing noemt Vibe een agent voor "long-horizon tasks", vertrouwd met de kennis en tools van de gebruiker, en belooft dat je het gewenste resultaat beschrijft en Vibe het afmaakt. Benchmarks of kostenvergelijkingen met concurrenten staan niet in de aankondiging.

De demo als bewijsstuk

De getoonde demo is tamelijk concreet. Een documentpreviewdienst op EC2 haalt elke URL op die een gebruiker plakt, om thumbnails te renderen. Een red team meldt dat het de IAM-rolgegevens van de dienst eruit trok. Vibe redeneert dat een dienst die door gebruikers opgegeven URL’s ophaalt een SSRF-oppervlak is, dat de keten vrijwel zeker eindigt bij het metadata-adres 169.254.169.254, en dat een egress-allowlist dit niet had gestopt: metadataverkeer is link-local en DNS-rebinding kan het antwoord tijdens het ophalen omdraaien. De agent geeft een CloudTrail-zoekopdracht om dit te bevestigen en wijst erop dat sessies met de previewrol buiten de VPC het bewijs zijn. Daarna vraagt de gebruiker om een fix, met regressietests en een pull request. Resultaat: PR #481 met drie gewijzigde bestanden, 104 toevoegingen en 12 verwijderingen, die ontbrekende controle op het opgeloste IP aanpakt.

De fetcher volgt elke redirect en niets controleert naar welk IP de hostnaam wordt omgezet.

Waar het op aankomt

Dit is een nuttig voorbeeld, maar het is een door de maker gekozen demo. Het probleem is bovendien klassiek en goed gedocumenteerd, waarbij de agent verwijst naar AWS-documentatie, de OWASP-cheatsheet en MITRE ATT&CK. De echte test is of Vibe hetzelfde doet in een chaotische codebase met slechte tests en ontbrekende documentatie. Wie de agent gebruikt, moet bovendien weigeren blind te vertrouwen: een agent die zelf tests schrijft en draait, kan ook zijn eigen aannames bevestigen, dus menselijke review van de PR blijft nodig. Daar zullen ontwikkelaars de komende weken naar kijken. Strategisch past Mistral in een Europese wens om niet afhankelijk te zijn van Amerikaanse aanbieders. Voor Nederlandse bedrijven met veel legacy-code, van banken tot overheidsdiensten, is een Europese codeeragent aantrekkelijk, mits databescherming en kosten kloppen. Tegelijk laat het onderzoek van Microsoft zien dat de software rond het model steeds minder bepalend wordt, wat de ruimte voor een kleiner bedrijf vergroot als het model zelf sterk genoeg is.

Conclusie

Vibe is vooral een positionering: wie de grote, lastige codebases wint, wint de volwassen softwarewereld. De demo overtuigt als illustratie, niet als bewijs. Zolang er geen onafhankelijke metingen zijn, blijft de vraag of Mistral een eigen niche vindt of vooral meebeweegt met Claude Code en Codex. Wie nu kiest, kan het best een eigen oude module als proef gebruiken en meten hoeveel review-uren de agent bespaart. Het grootste voordeel van de concurrentie is dat ontwikkelaars er nu zelf kunnen proberen.

▶ YouTube

Mistral lanceert Vibe, een codeeragent voor grote codebases 2026

Bronnen:

 

mistral.ai ↗
