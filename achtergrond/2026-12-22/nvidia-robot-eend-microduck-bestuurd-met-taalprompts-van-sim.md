---
titel: "Nvidia: robot-eend Microduck bestuurd met taalprompts, van simulatie tot Jetson Orin Nano"
url: https://huggingface.co/blog/nvidia/from-prompt-to-action-agentic-control-of-microduck
bron: aitech
kind: aitech
gegenereerd: 2026-12-22T05:34:08
---

© huggingface.co

Nvidia laat zien hoe een AI-agent robot Microduck aanstuurt met gewone taal.

Simulatie en echte robot delen dezelfde applicatie-interface.

De agent draait op de compacte Jetson Orin Nano, de simulatie op een GPU-pc.

Testen in de virtuele wereld maakt ontwikkelen herhaalbaar en minder riskant.

Een klein robotje met een groot principe

Op de blog van Hugging Face beschrijft Nvidia hoe een AI-agent de kleine robot Microduck aanstuurt vanuit gewone taalopdrachten. De kern is dat Isaac Sim nu de eigen API’s van Microduck ondersteunt. Daardoor kan een ontwikkelaar een toepassing bouwen en testen in een virtuele omgeving en die daarna zonder andere interface op het echte apparaat gebruiken. De opstelling is hardware-in-the-loop: de Jetson Orin Nano Super draait de agentapplicatie en de besturingssoftware van Pollen, terwijl een werkstation met een Nvidia-GPU de wereld en de eend simuleert. Vaardigheden die met Isaac Lab en Newton zijn getraind, worden gereedschap dat de agent kan aanroepen, met camera- en statusfeedback terug.

Waarom simulatie het verschil maakt

Robots testen is traag, duur en soms gevaarlijk: elke fout kan een valpartij of kapot onderdeel betekenen. Door de doelhardware, de Jetson, mee te laten draaien in de simulatie, ziet een ontwikkelaar niet alleen of het gedrag klopt, maar ook of de chip het aankan. Taken kunnen onder dezelfde omstandigheden worden herhaald, wat vergelijken van modellen en instellingen mogelijk maakt. Praktisch is het wel niet vrijblijvend. Beide computers moeten dezelfde release van de repository gebruiken, de werkstationkant vraagt Docker en GPU-ondersteuning en de Jetson een recente JetPack. De setupscripts controleren de GPU, halen Isaac Sim 6.2.0 op en verifiëren robotmodel en beleidsbestanden.

De toepassing interpreteert tekstverzoeken en camerawaarnemingen om de robot te besturen, met dezelfde interface als de fysieke machine.

Wat dit betekent

Voor onderwijs, onderzoek en kleine bedrijven is de drempel interessant: een compacte computer en een speelgoedachtig robotje volstaan om agentgestuurde robotica te leren. Tegelijk verbindt Nvidia zo modellen, simulator en chip in één keten, wat ontwikkelaars aan zijn platform bindt. De ontwikkeling past in het bredere beeld van deze week, waarin AI-modellen steeds zelfstandiger handelen, van programmeren tot poker en beveiliging. Met een fysieke robot krijgt die zelfstandigheid gevolgen in de echte ruimte. Een foute interpretatie is dan niet alleen een verkeerd antwoord, maar een verkeerde beweging.

Interessant is vooral de scheiding van rollen. De simulator hoeft niet op de kleine computer te draaien, en de robot hoeft niet aanwezig te zijn om de software te beproeven. Een team kan gedrag ontwikkelen aan de werkbank, fouten goedkoop opsporen en pas daarna de hardware erbij halen. De gesimuleerde kantoorcafé-scène die bij de setup zit, biedt een vaste proefomgeving. Hoe groot het verschil blijft tussen virtuele en echte vloeren, lichtval en sensorruis, is in het algemeen het lastige punt van robotica, en de beschikbare tekst geeft daarover geen meetresultaten.

Conclusie

Microduck is klein, maar het patroon is serieus: eerst oefenen in een nagebouwde wereld, dan dezelfde code op echte hardware. Dat is de verstandigste weg voor agents die kunnen bewegen. De les die nog ontbreekt in de uitleg is wat er gebeurt als de agent iets verkeerd begrijpt. Een demonstratie op de werkbank is nog geen bewijs van betrouwbaarheid in een vol kantoor.

▶ YouTube

Nvidia: robot-eend Microduck bestuurd met taalprompts, van simulatie tot Jetson Orin Nano 2026

Bronnen:

 

huggingface.co ↗
