---
titel: "Ook Rabobank grijpt in: spaarrekening openen, aanpassen of sluiten kan tijdelijk niet"
url: https://nos.nl/l/2646070
bron: financieel
kind: financieel
gegenereerd: 2027-01-01T12:38:19
---

© nos.nl

🔬 Wat deze deep dive toevoegt

Bij meerdere financiële instellingen maakten aanvallers accounts aan en logden daarmee in

Sommige tijdelijke e-mailadressen bevatten namen van medewerkers met specialistische kennis

ABN AMRO noemt zijn dienstverlening normaal, terwijl dochter NIBC haar website offline haalde

Wat het artikel niet vertelt

De voordeur heeft het niet overal gehouden. Bij meerdere financiële instellingen maakten aanvallers accounts aan en logden daarmee in; pas de autorisatielaag, die bepaalt wat een ingelogde gebruiker mag, hield hen tegen (

BeveiligingNieuws, op basis van het NCSC

). Welke instellingen dat zijn, zegt het NCSC niet. Rabobank verklaarde eerder deze week dat pogingen bij haar 

niet waren geslaagd

.

Het gereedschap heet 

Artex

, een AI-tool waarvoor het NCSC in november al waarschuwde. Eén IP-adres vuurde ruim duizend verzoeken af. Sommige tijdelijke e-mailadressen bevatten namen van medewerkers met specialistische kennis. Ook de Belgische banken Degroof Petercam, Beobank en Nagelmackers hebben veel hinder (

Computable, 30 december 2026

).

Het rijtje BNG, NIBC, ASN, Rabobank suggereert één golf, maar volgens datzelfde bericht wijst niets erop dat de problemen bij Ayvens, BNG en NIBC met de nepaccounts samenhangen. Softwarebedrijf Centric wees naar een 

fout in het softwaresysteem JBoss

, al leek de oorzaak later breder. DNB heeft 

geen gemeenschappelijke oorzaak

 vastgesteld.

Waarom blokkeert Rabobank ook het sluiten van rekeningen en het 

wijzigen van de naam van de rekeninghouder

? Tegen nepregistraties helpt dat niet, tegen misbruik van bestaande accounts wel. ASN zette voor bestaande klanten het wijzigen van pincode en daglimiet uit. Dat wijst op een tweede zorg, kaping van echte rekeningen, en past bij de ‘password spraying’ die beveiligers zien: een handvol wachtwoorden, uitgeprobeerd op heel veel accounts. Rabobank bevestigt die lezing niet.

Opvallend is ook wie openblijft. ING meldt geen problemen en ABN AMRO noemt zijn dienstverlening 

vrijdagochtend normaal

, terwijl dochter NIBC, met 

zo’n 300.000 Nederlandse spaarders

, haar website offline haalde. Zien de twee andere grootbanken minder aanvallen, hebben zij betere filters of accepteren zij meer risico? Die vraag bepaalt of Rabobank voorzichtig is of kwetsbaar, en niemand heeft haar publiekelijk gesteld.

Historisch precedent

Verenigd Koninkrijk, 2016: 21 uur te laat.

 In een novemberweekend haalden criminelen £ 2,26 miljoen weg bij Tesco Bank. Volgens toezichthouder FCA gebruikten ze waarschijnlijk een algoritme dat geldige pasnummers produceerde: ook toen gokte software duizendvoudig tot het raak was. De fraudeafdeling stuurde haar alarm naar een verkeerd mailadres en bereikte pas na 21 uur de specialisten. Daarna blokkeerde de bank online betalingen voor al haar betaalrekeningen, hoewel er 8.261 van de 131.000 waren geraakt. De boete in 2018 bedroeg £ 16,4 miljoen, ruim zeven keer de buit. De FCA strafte niet het ingrijpen, maar de traagheid ervan en de voorzienbare gaten ervoor.

Nederland, 2018: de Rus die uit Oosterhout kwam.

 Eind januari legden ddos-aanvallen ABN AMRO, ING, Rabobank en de Belastingdienst beurtelings plat. De verdenking ging snel richting Rusland, maar kort daarna pakte de politie een achttienjarige uit Oosterhout op, die zei dat je voor zo'n veertig euro een week lang kunt aanvallen. Banken, providers en overheid bundelden daarop hun kennis in een anti-ddos-coalitie. De les geldt ook nu: een golf bewijst nog geen grote tegenstander.

Duitsland, 2021: een deur die jaren op een kier bleef.

 Onlinebank N26 groeide hard met rekeningen die klanten in minuten openden, ook klanten met valse bedoelingen. Toezichthouder BaFin legde eerst een boete van € 4,25 miljoen op wegens te laat gemelde verdachte transacties en begrensde daarna de instroom op 50.000 nieuwe klanten per maand. Die rem ging er pas in juni 2024 af, ruim tweeënhalf jaar later. N26 koos daar niet zelf voor, Rabobank wel. Toch wijst de zaak op een risico: een aanmeldstop is in een uur ingevoerd, maar heropenen vergt bewijs dat de controle aan de poort deugt.

Mechanisme onder de motorkap

Een nepaccount levert op zichzelf weinig op; de waarde zit in de geldige sessie erna. Wie is ingelogd, staat voorbij de buitenste verdediging en kan testen of het systeem bij elk verzoek controleert 

van wie

 een rekening is. Gebrekkige toegangscontrole staat al sinds 2021 bovenaan de OWASP-lijst van risico's voor webapplicaties. Verander een rekeningnummer in een verzoek, en een slordige koppeling toont andermans gegevens.

Openen, wijzigen en sluiten veranderen stamgegevens en zetten vaak een keten in gang, van identiteitscontrole tot klantadministratie. Storten en opnemen gebruiken bestaande gegevens en een vaste route. Een bank die de eerste groep uitzet, verkleint dus het aanvalsoppervlak zonder het geldverkeer te raken. Dat is een gevolgtrekking: Rabobank geeft die uitleg niet, en volgens het NCSC wijst niets erop dat de aanvallen 

op specifieke systemen zijn gericht (Bright)

.

De Europese DORA-verordening duwt dezelfde kant op: artikel 11 verlangt dat banken bij een incident onverwijld plannen activeren om de schade in te dammen. Is een incident als ernstig aangemerkt, dan moet de eerste melding binnen vier uur bij de toezichthouder liggen, en uiterlijk 24 uur na ontdekking. Een tussenrapport volgt binnen 72 uur, een eindrapport binnen een maand. Het publiek krijgt die stukken niet te zien. DNB noemt tijdelijk uitschakelen 

een mogelijk passende voorzorgsmaatregel (BeveiligingNieuws)

, maar laat herstel en klantcommunicatie aan de bank.

Het depositogarantiestelsel blijft buiten spel: dat dekt tot 100.000 euro per persoon per bank bij een faillissement, 

niet bij een tijdelijke storing

.

Contrair perspectief

Het sterkste bezwaar tegen de blokkade staat in de waarschuwing van het NCSC zelf: ook waar aanvallers al waren ingelogd, 

hield de autorisatielaag stand

. Het centrum adviseert CAPTCHA's, limieten op het aantal registratiepogingen en het weren van verdachte netwerken (

BeveiligingNieuws

). Sluiting van het loket staat niet in die weergave van het advies.

ING en ABN AMRO houden hun diensten open. ABN AMRO meldde vrijdagochtend dat alles normaal verloopt, terwijl dochter NIBC haar website offline had gehaald (

Reformatorisch Dagblad

). Binnen één concern valt de afweging dus verschillend uit. Critici kunnen daaraan toevoegen dat een aanvaller zo leert dat goedkope verkenning genoeg is om een grootbank functies te laten uitschakelen. Ook treft de maatregel klanten die al geïdentificeerd zijn: wie zijn rekening wil sluiten, is geen anonieme nieuwkomer.

Daar staat tegenover dat een aanvaller die al kan inloggen nog maar één laag hoeft te breken. Aanvallers zochten bovendien via 

verborgen functies

 naar manieren om verplichte controles over te slaan (

Computable, 30 december 2026

). Een CAPTCHA dicht zo'n gat niet. Zolang een bank niet weet of haar eigen registratieproces die zwakte heeft, is uitzetten verdedigbaar. Het bezwaar wint aan kracht met elke dag dat Rabobank geen einddatum noemt en niet uitlegt waarom ook opzeggen dicht moest.

Scenario's

Peildatum is 31 januari 2027. Doet zich meer tegelijk voor, dan telt de zwaarste uitkomst: een inbraak gaat boven een lange sluiting. De kansen zijn een eigen inschatting, geen modeluitkomst.

Scenario

Kans

Waarom

Impact

1. Weer open

Rabobank heropent in januari en houdt de functies open; geen bevestigde inbraak.

60%

Ayvens zette zijn diensten binnen enkele dagen 

stap voor stap terug (RD, december 2026)

.

Klein: dagen tot weken uitstel en een strengere aanmelding.

2. Open, dicht, open

De blokkade duurt voort of keert terug; geen bevestigde inbraak.

32%

NIBC sloot zijn spaarplatform 

twee keer in één week (31 december 2026)

.

Middelgroot: een maand zonder nieuwe spaarrekeningen. ING en ABN AMRO kunnen die spaarders opvangen.

3. Binnen

Rabobank bevestigt dat aanvallers bij klantgegevens of geld kwamen.

8%

Bij andere instellingen hield pas de autorisatielaag hen tegen.

Groot voor klanten, beperkt voor het kapitaal: € 100 miljoen schade kost 0,04 procentpunt CET1, een eigen rekensom vóór belasting op 

€ 256,4 miljard risicogewogen activa (Rabobank, 30 september 2026)

.

Het eerste ijkpunt is maandag 4 januari, de vroegste dag waarop BNG uit de storing kan komen. Schuift die datum op, of beperkt ook ING of ABN AMRO het openen van rekeningen, dan wint scenario 2 terrein. Een melding dat aanvallers ergens voorbij de autorisatielaag kwamen, maakt scenario 3 waarschijnlijker.

Betekenis voor Rabobank en de A-IRB-hypotheekmodellen

Een spaarblokkade raakt hypotheekmodellen maar zijdelings. Ook een cyberverlies verhoogt de RWA niet direct: 

CRR3

 baseert de eis voor operationeel risico op bedrijfsomvang, niet op eigen verliezen.

Wel rust Rabobank op een dun hypotheekgewicht. Dat daalde in 2024 licht en zakte in 2025 in één sprong 

naar 6,54% (Pillar 3, eind 2025)

; Nederland daalde veel minder, Europa bleef tot medio 2025 vrijwel vlak. CRR3 is de waarschijnlijke oorzaak, al geeft de bank geen verklaring en telden eerdere jaren mkb mee. Kleine verschuivingen in PD wegen daardoor relatief zwaar.

Risicogewicht hypotheken: Rabobank tegenover de rest

2023

2024

2025

nu

sinds 2023

Rabobank

 · A-IRB woninghypotheken risicogewicht (RWEA density)

1

 

30 juni 2026 · 

bron ↗

11,05%

10,18%

6,54%

6,21%

−4,84 pp

ING

 · A-IRB woninghypotheken risicogewicht (RWEA density)

2

 

30 juni 2026 · 

bron ↗

13,03%

13,36%

12,87%

12,97%

−0,06 pp

ABN AMRO

 · A-IRB woninghypotheken risicogewicht (RWEA density)

3

 

30 juni 2026 · 

bron ↗

9,5%

10,0%

10,6%

10,4%

+0,9 pp

ASN Bank

 · A-IRB woninghypotheken risicogewicht (RWEA density)

4

 

30 juni 2026 · 

bron ↗

19,74%

18,41%

19,07%

20,07%

+0,33 pp

Nederland

 · IRB-risicogewicht woninghypotheken, debiteur in NL

5

 

Q3 2026 · 

bron ↗

10,83%

10,87%

9,81%

9,80%

−1,03 pp

EU

 · IRB-risicogewicht hypotheken, alle EBA-banken 

juni 2025 · 

bron ↗

12,81%

13,41%

–

12,90%

+0,09 pp

Openbare cijfers; de jaren zijn standen per jaareinde, tenzij anders vermeld; pp = procentpunt. Peildata en definities kunnen per bron verschillen; houd de muis op “bron” voor rapport en tabel.

1

 Rabobank: eind 2023 en 2024 inclusief kleine zakelijke klanten, vanaf 2025 volgens CRR3 zonder mkb.

2

 ING: eind 2025 en later volgens CRR3 (woningzekerheid); eind 2023 en 2024 volgens de oude CR6-indeling.

3

 ABN AMRO: eind 2025 en later volgens CRR3 (woningzekerheid); eind 2023 en 2024 volgens de oude CR6-indeling.

4

 ASN: eind 2025 en later volgens CRR3 (woningzekerheid); eind 2023 en 2024 volgens de oude CR6-indeling; vanaf 2025 vallen NHG-garanties buiten deze tabel, dus over die grens niet vergelijkbaar.

5

 ECB: eind 2023 en 2024 volgens de oude indeling (vastgoedzekerheid zonder mkb), vanaf 2025 volgens CRR3 (woningzekerheid).

Het scherpste kanaal is de definitie van wanbetaling: wie zijn buffer bij een afgesloten bank heeft staan, kan zijn termijn elders missen. De EBA-richtsnoeren uit 2016 zonderen technische achterstanden door falend betalingsverkeer uit, maar een onbereikbare spaarrekening bij een ándere bank past daar niet vanzelf onder. Bij Rabobank is 

0,11% langer dan 90 dagen achter (30 juni 2026)

; op zo'n kleine basis valt ruis snel op.

Om na te gaan:

Krijgen achterstanden door storingen elders een eigen code? Wie op 29 december achterop raakte, bereikt op 29 maart 2027 dag 90.

Is de backtest zonder die gevallen te herhalen? Buitenstaanders kunnen dat niet controleren: Rabobank liet de 

waargenomen wanbetaling over 2025 leeg (CR9)

.

Eigen rekensom: stel dat ruis in de PD het risicogewicht met een tiende verhoogt, van 6,21% naar 6,83%. Over 

€ 214,9 miljard EAD (30 juni 2026)

 geeft dat € 1,3 miljard extra RWA en, op de stand van september, ongeveer 0,1 procentpunt minder CET1.

Waarschijnlijk komt het niet zover: betalen en opnemen bij Rabobank werkt, en de PD is gekalibreerd op 

ruim zeven jaar data (jaarrapport over 2025)

. Een storing van enkele weken verdwijnt daarin vrijwel.

▶ YouTube

Ook Rabobank grijpt in: spaarrekening openen, aanpassen of sluiten kan tijdelijk niet 2026

Bronnen:

 

nos.nl ↗

Webbronnen (via webzoeken):

 

BeveiligingNieuws, op basis van het NCSC 

(beveiligingnieuws.nl)

 ↗

 • 

niet waren geslaagd 

(dutchreview.com)

 ↗

 • 

Computable, 30 december 2026 

(computable.nl)

 ↗

 • 

fout in het softwaresysteem JBoss 

(rd.nl)

 ↗

 • 

geen gemeenschappelijke oorzaak 

(hartvannederland.nl)

 ↗

 • 

wijzigen van de naam van de rekeninghouder 

(rd.nl)

 ↗

 • 

zo’n 300.000 Nederlandse spaarders 

(live.euronext.com)

 ↗

 • 

op specifieke systemen zijn gericht (Bright) 

(bright.nl)

 ↗

 • 

een mogelijk passende voorzorgsmaatregel (BeveiligingNieuws) 

(beveiligingnieuws.nl)

 ↗

 • 

twee keer in één week (31 december 2026) 

(transport-online.nl)

 ↗

 • 

€ 256,4 miljard risicogewogen activa (Rabobank, 30 september 2026) 

(rabobank.com)

 ↗

 • 

CRR3 

(eur-lex.europa.eu)

 ↗

 • 

bron ↗ 

(ing.com)

 ↗

 • 

bron ↗ 

(assets.ctfassets.net)

 ↗

 • 

bron ↗ 

(corporate.asnbank.nl)

 ↗
