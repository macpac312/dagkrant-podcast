---
titel: "Nieuw advies van Anthropic voor Claude Code: minder regels in CLAUDE.md, meer harde grenzen"
url: https://news.google.com/rss/articles/CBMijAFBVV95cUxQcTJtd213cHhuNTJGRTYwV05JN0U4T0NHd093T2NjbXAxY3pqLXhZc3B5dTMzYVNoc0pLYldrcnNzZ2czdmtycVBKeUNhaV9ONTBKTEhlS1NHSTFySXFCZHE0Y0VTSTFycHNyYkxfajdYZ0d3TVUtMjBGdzk5SUVXaEw3SS1weTlpc3dsVQ?oc=5
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-25T12:34:39
---

Anthropic herzag zijn draaiboek voor Claude Code: minder tekst, meer harde grenzen.

Oude waarschuwingen en stappenplannen kunnen nieuwere modellen juist hinderen.

Wat nooit mag, hoort in instellingen, controles en tests.

Instructiebestanden vragen voortaan onderhoud, net als code.

Waarom een lang handboek tegenvalt

CLAUDE.md is het bestand waarin ontwikkelaars vastleggen hoe Claude zich in hun project moet gedragen. In de praktijk groeit zo'n bestand als een personeelshandboek: na elk incident een regel erbij, liefst met nadruk. Dat was begrijpelijk toen modellen instructies makkelijk over het hoofd zagen en je ze bij de hand moest nemen. Het herziene draaiboek van Anthropic zegt nu dat die aanpak kan averechts werken. Nieuwere modellen volgen aanwijzingen nauwkeuriger op, en wie schreeuwt of elke stap voorschrijft, krijgt dat ook letterlijk terug. De raad is daarom om alleen op te schrijven wat niet uit de code blijkt: een vreemde afhankelijkheid van een oud systeem, de precieze manier waarop getest wordt.

Een verzoek is geen slot

De tweede helft van het advies is misschien belangrijker. Een zin in een instructiebestand blijft een verzoek: het model leest en weegt het. Een verboden commando in de instellingen is iets anders, dat wordt technisch tegengehouden. Bij schaalbare agents, die zelfstandig commando's uitvoeren, telt dat onderscheid. Anthropic onderzocht ook hoe goed mensen zelf controleren. Onder 1.053 betaalde testers herkende ongeveer 14 procent het gevaarlijke commando; de automatische modus hield 89 procent tegen. Dat is onderzoek van het bedrijf zelf, en 89 procent is geen waterdichte bescherming.

Schrijf op wat het model niet kan weten, en dwing af wat het nooit mag doen.

Gevolgen voor teams

Voor organisaties die agents breed inzetten, wordt het instructiebestand iets dat je periodiek moet opschonen, ook na een modelwissel. Wat vorig jaar hielp, kan nu in de weg zitten. Dat vraagt eigenaarschap: wie beslist wat erin blijft, en wie beheert de harde grenzen? In gereguleerde sectoren is dat tweede het belangrijkst, omdat een auditor meer heeft aan een afgedwongen regel en een testresultaat dan aan een dringende alinea. Een kort bestand is bovendien makkelijker te lezen voor collega's die niet met de agent zijn opgegroeid.

Waar de twijfel zit

Er is ruimte voor kritiek. Minder tekst is niet vanzelf beter: wie ijverig schrapt, kan ook een regel weggooien die om goede reden bestond, zoals een afspraak over gevoelige gegevens die nergens in de code staat. Verwijder daarom in stappen en kijk na elke ronde of het gedrag verslechtert. Ook het advies zelf is gebonden aan het model: wat voor het huidige Claude geldt, hoeft niet te kloppen voor een ander product of een volgende versie. Teams die meerdere agents naast elkaar gebruiken, zitten dan met een instructiebestand dat voor het ene model te luid en voor het andere te karig is. Dat pleit voor het tweede deel van de raad, dat wel overdraagbaar is. Een test die faalt, een verbod op een commando en een controle vóór samenvoegen werken ongeacht welk model de code schrijft. Zij zijn ook na een modelwissel nog geldig, en dat maakt ze de stevigste investering.

Conclusie

Het advies is goede engineering, en eigenlijk oud nieuws uit de veiligheidskunde: vertrouw niet op opletten als je iets kunt blokkeren. Voor wie een lang bestand vol uitroeptekens heeft opgebouwd, is de les ongemakkelijk. Dat werk was nuttig voor het vorige model. Nu loont het om te schrappen, mits de belangrijke grenzen eerst elders echt vastliggen.

▶ YouTube

Nieuw advies van Anthropic voor Claude Code: minder regels in CLAUDE.md, meer harde grenzen 2026
