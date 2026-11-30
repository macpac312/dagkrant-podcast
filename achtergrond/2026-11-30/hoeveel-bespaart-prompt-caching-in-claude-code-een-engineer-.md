---
titel: "Hoeveel bespaart prompt caching in Claude Code? Een engineer meet het na"
url: https://note.com/famous_ixia5663/n/n7953b80527c2?hl=en
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-11-30T05:42:01
---

© note.com

Claude Code leest niet alles opnieuw: gelijke prompt-delen komen uit de cache.

Een engineer mat dit met ±26.800 vaste tokens en de velden in de JSON-uitvoer.

Cache werkt op prefix: zodra iets vooraan wijzigt, valt alles erna weer weg.

Voor kosten en snelheid loont het de vaste context stabiel te houden.

Leest Claude Code alles steeds opnieuw?

Een Japanse engineer in zijn derde werkjaar vroeg zich af of Claude Code bij elke vraag CLAUDE.md en alle tool-beschrijvingen van voren af aan doorleest. Dat zou verspilling zijn bij herhaalde, vergelijkbare vragen. In werkelijkheid niet: wat gelijk is aan de vorige keer, wordt hergebruikt via prompt caching. Het mechanisme herkent het identieke begin van een prompt en bewaart dat een bepaalde tijd. Het verslag op note laat de proef zien. De engineer schreef een fictieve specificatie van circa 18 KB in CLAUDE.md. Samen met Claude Code zelf kwam de vaste context op ongeveer 26.800 tokens per aanroep. Hij draaide het via de opdrachtregel en keek in het usage-veld van de JSON-uitvoer, waar twee getallen de zaak verhelderen: cache_creation_input_tokens (wat nieuw is weggeschreven) en cache_read_input_tokens (wat uit de cache werd gelezen, een "hit").

Wat de cijfers betekenen

De engineer draaide vijf tests, telkens met licht aangepaste omstandigheden. De uitkomsten daarvan ontbreken in het hier aangeleverde fragment, dus we beperken ons tot opzet en principe. Dat principe is wel goed te duiden. Bij de Anthropic-API wordt gecachte invoer volgens de prijslijst aanzienlijk goedkoper gerekend dan gewone invoer: ruwweg een tiende van de normale prijs voor het lezen, terwijl het schrijven iets duurder is, circa 25% extra bij de standaardlevensduur van vijf minuten. Dat zijn publieke prijsverhoudingen uit algemene kennis, niet uit het verslag. Wie op een abonnement zit (Pro, Max, Team, Enterprise), betaalt er niet per token voor: de engineer testte op Pro, zonder extra kosten, en alleen het gratis plan kan Claude Code niet gebruiken. Voor hen werkt caching vooral door in snelheid en in de ruimte binnen de gebruikslimiet. Bij 26.800 vaste tokens per beurt tikt het hergebruik in een lange sessie hard aan.

Caches worden beoordeeld op prefix-matching vanaf het begin: alles tot het eerste verschil wordt hergebruikt, de rest opnieuw verwerkt.

Gevolgen voor gebruikers

De praktische les volgt uit de prefix-regel. Zet wat zelden verandert vooraan en wat vaak verandert achteraan; wie midden in een sessie CLAUDE.md of toolbeschrijvingen wijzigt, gooit de cache voor de rest van de prompt weg. Dat verklaart ook waarom bedrijven over datagebruik zo in detail spreken: in de beursweek van Anthropic wijzen analisten op een enorme rekening voor rekenkracht, en een enquête onder 66 klanten geeft inzicht in het gebruik. Cache-efficiëntie is in dat licht geen detail maar marge. Tegelijk bouwen gebruikers met Claude Code steeds grotere projecten, zoals een eigen social-mediaalternatief of artifacts die als desktopapp te installeren zijn. Hoe groter de vaste context, hoe meer caching oplevert; een perfecte kostenbesparing is het niet, want het eerste schrijven en elke onderbreking blijven wel kosten.

Conclusie

Prompt caching is geen magie maar boekhouding: wie dezelfde voorkant herhaalt, betaalt die maar één keer, en wie hem verbouwt, begint opnieuw. Het verslag van de engineer is daarom vooral waardevol als meetmethode. Elke gebruiker kan met twee JSON-velden zien of zijn werkwijze de cache raakt of mist, en daar zit de winst.

▶ YouTube

Hoeveel bespaart prompt caching in Claude Code? Een engineer meet het na 2026

Bronnen:

 

note.com ↗
