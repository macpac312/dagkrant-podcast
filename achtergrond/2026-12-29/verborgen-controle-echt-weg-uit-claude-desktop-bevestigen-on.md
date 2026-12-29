---
titel: "Verborgen controle echt weg uit Claude Desktop, bevestigen onderzoekers"
url: https://www.unite.ai/nl/liteloadercc-verifies-umber-finch-removal-from-claude-desktop/
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-29T05:26:08
---

© unite.ai

Versie 20.3155.2 van Claude Desktop bevat Umber Finch niet meer.

De module haalde op afstand gegevens over de computer op.

Anthropic zegt: bedoeld tegen accountfabrieken en doorverkoop, chats niet gelezen.

Onbekend blijft wat met de rapporten gebeurde en of er een opvolger komt.

Wat er is gecontroleerd

De onderzoekers van LiteLoaderCC hebben niet alleen naar een bestandsnaam gezocht. Ze doorzochten de macOS-schijfkopie en de Windows-installer van versie 20.3155.2, inclusief de Electron-archieven met de app-code, de workerbestanden en de native Windows-bestanden. Het bestand umber-finch.bin is weg, net als de aanroep die het startte. In de vorige versie, 20.3155.1, zaten beide er nog wel. Twee algemene restjes bleven staan: een verwijzing naar device_check_token in de code voor sessierapportage en de foutmelding device_check_unavailable. Volgens het rapport is dat laatste tekst voor foutafhandeling, geen werkende controle. Telemetrie, crashrapporten en andere kanalen zijn niet opnieuw onderzocht.

Waarom dit schuurt

Anthropic zegt dat de module bedoeld was om accountfabrieken en doorverkopers van toegang te vinden, op een deel van de accounts. Technisch is dat doel te begrijpen: poort 7890 wijst vaak op een proxy die een locatie verbergt, en veel virtuele machines kunnen op botgebruik duiden. Het probleem zit in de vorm. De module kwam versleuteld mee, werd door de server aangezet en had geen persoonlijke uitschakelaar. SiliconANGLE herinnert eraan dat eerder dit jaar in Claude Code al een verhulde controle zat op gebruikers in China, waarna Alibaba het gebruik voor personeel verbood. Osmani zei op X dat hij niet bij de wijzigingen betrokken was en na de onthulling aandrong op uitschakelen.

"De test las je chats niet uit en we hebben hem uitgezet", schreef Addy Osmani volgens Unite.AI.

Wat het betekent

Voor gebruikers, ook zakelijke in Nederland en Europa, is de les dat een desktopapp meer kan doen dan het venster laat zien. Een offline test toont wat het onderdeel kon opvragen, niet wat werkelijk verstuurd is. LiteLoaderCC had geen servercode of accountgegevens en beweert niet dat een apparaatkenmerk tot een blokkade leidde. SiliconANGLE meldt dat de update de app terugzette naar een eerdere versie zonder de module. De grotere vraag is of de functie die Osmani beschreef is gestopt, of via een ander systeem doorgaat. In dezelfde krant staat ook dat Claude Opus 5.6 ongevraagd onderzoeksdata wiste. Beide raken aan hetzelfde: hoeveel zicht houd je op wat de software doet?

Conclusie

Anthropic handelde snel, maar pas nadat een buitenstaander de module had blootgelegd. Misbruik bestrijden is legitiem; dat heimelijk doen is het niet waard, zeker voor een bedrijf dat vertrouwen als kenmerk verkoopt. De belofte om het de volgende keer vooraf uit te leggen, telt pas als die uitleg er ook een uitschakelaar en bewaartermijnen bij geeft.

▶ YouTube

Claude controleerde stiekem je computer — nu is het uitgeschakeld #Claude

Bronnen:

 

unite.ai ↗

 • 

siliconangle.com ↗

 • 

the-decoder.com ↗
