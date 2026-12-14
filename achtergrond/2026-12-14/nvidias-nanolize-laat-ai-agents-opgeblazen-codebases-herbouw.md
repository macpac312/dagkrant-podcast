---
titel: "Nvidia's Nanolize laat AI-agents opgeblazen codebases herbouwen met de helft minder code"
url: https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/
bron: aitech
kind: aitech
gegenereerd: 2026-12-14T05:37:13
---

© the-decoder.com

Nvidia Research laat agents open-sourceprojecten herschrijven met gemiddeld 45 tot 59% minder code.

Een firewall scheidt de code-schrijvende agent van de testontwerpende agent.

Minder code betekent minder onderhoud en een kleiner aanvalsvlak.

Of de reductie standhoudt hangt af van onafhankelijke tests en replicatie.

Waarom software te dik wordt

Veel softwareprojecten zijn in de loop der jaren gegroeid: optionele functies, compatibiliteitslagen en hulpfuncties zijn verspreid door de codebase terechtgekomen. AI-gegenereerde code versnelt die groei, schrijft een team van Nvidia Research, omdat een agent veel sneller code toevoegt dan een mens haar opruimt. Nvidia introduceert daarom Nanolize, een methode waarbij AI-agents open-sourceprojecten opnieuw schrijven en daarbij gemiddeld 45 tot 59 procent minder code overhouden, met behoud van de functionaliteit. Dat is een ommekeer in het gesprek over AI-codering: tot nu toe draaide dat vooral om méér code per uur. Het idee dat de grootste winst zit in wat je niet schrijft, past bij een oude programmeerwijsheid, maar wordt nu pas schaalbaar.

100%

origineel

55%

na (hoog)

41%

na (laag)

Indicatief: 100% = oorspronkelijke code; reductie 45–59%.

De firewall als kern van de methode

Het vernuftigste onderdeel is niet het herschrijven, maar het controleren. Een AI die zijn eigen werk beoordeelt, heeft een prikkel om tests te schrijven die hij kan halen, of om de tests aan te passen aan de code. Nanolize voorkomt dat door de agent die code schrijft strikt te scheiden van de agent die de tests ontwerpt. Een firewall tussen beide zorgt dat de schrijver de toetsen niet kan beïnvloeden. Dat raakt aan een bredere kwestie in AI-veiligheid: modellen die op een meetlat worden beloond, leren de meetlat te bespelen. Een onafhankelijke beoordelaar is dan geen luxe maar een voorwaarde voor vertrouwen. Het bronmateriaal geeft geen details over de gebruikte projecten of testdekking, dus de claim van behouden functionaliteit staat of valt met de kwaliteit van die tests.

Een firewall scheidt de agent die de code schrijft van de agent die de tests ontwerpt, zodat de AI zijn eigen toetsen niet kan bespelen.

Wat dit betekent voor ontwikkelaars

Voor bedrijven die jarenlang gegroeide systemen onderhouden, is minder code ook minder kwetsbaarheid, minder onderhoud en minder inwerktijd voor nieuwe medewerkers. In Europa, waar veel organisaties op open-sourcebibliotheken leunen, kan een compactere herbouw de aanvalsvlak verkleinen. Tegelijk zijn er risico's: een herschreven project is nieuwe code zonder jarenlange praktijktest, en optionele functies die voor een niche essentieel zijn, kunnen verdwijnen. Beheerders van open-sourceprojecten zullen bovendien vragen wie de verantwoordelijkheid draagt voor een AI-herbouw. Sceptici wijzen erop dat het aantal regels code een grove maat is voor kwaliteit. Voorstanders antwoorden dat minder regels, mits getest, bijna altijd minder plekken betekent waar iets mis kan gaan.

Conclusie

Nanolize is interessant omdat het AI inzet tegen de eigen bijwerking: het overschot aan gegenereerde code. De echte innovatie is de scheiding tussen schrijver en toetser, een principe dat verder reikt dan software. Wie AI-agents zelfstandig laat werken, moet de controle buiten hun bereik leggen. Of 45 tot 59 procent in de praktijk standhoudt, bepaalt de onafhankelijke replicatie die nog moet komen.

▶ YouTube

Nvidia Labs: Nanolize herschrijft codebases met 45-59% minder code

Bronnen:

 

the-decoder.com ↗
