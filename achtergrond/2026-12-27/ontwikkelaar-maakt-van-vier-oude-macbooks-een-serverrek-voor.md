---
titel: "Ontwikkelaar maakt van vier oude MacBooks een serverrek voor Claude Code"
url: https://wccftech.com/four-retired-macs-claude-code-server-rack/
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-27T05:35:57
---

© wccftech.com

Bas Nijholt draait 15 tot 40 AI-programmeersessies tegelijk.

De knelpost is niet de agent, maar het testen van code.

Vier afgedankte MacBooks staan nu dichtgeklapt in een rek.

Werken met agents verschuift de kosten naar rekenkracht voor controle.

Lichte agents, zware controle

AI-agents zoals Claude vragen zelf weinig van een computer: ze sturen vooral berichten heen en weer over het internet. Het zware werk begint bij wat ze schrijven. Elke sessie start builds, unittests, typechecks, linters en browsercontroles, vaak in herhaling. Met 15 tot 40 sessies tegelijk werd dat te veel voor Nijholts eigen MacBook. Zijn oplossing is praktisch: vier oude MacBooks, dichtgeklapt, verticaal in een rek, die de tests draaien. In totaal heeft hij tien computers, waarvan acht beschikbaar zijn voor de agents, onder meer vijf MacBooks op kantoor, een hoofdmachine voor AI en een container op zijn netwerkopslag.

Waarom de tests zo snel groeien

De schaal van het probleem zie je aan MindRoom, Nijholts chat-app met AI. Het aantal Python-backendtests groeide van ongeveer 30.000 in oktober tot 82.336 in december. Elke extra test maakt een controleronde zwaarder, en met tientallen sessies naast elkaar stapelt dat snel op. Dat maakt het kantoor letterlijk warm: nog voor de opstelling klaar was, liep het op tot 32 graden. De inrichting vraagt ook onderhoud. MacBooks zijn niet gemaakt om met dichte klep wakker te blijven, dus moest hij ze met software dwingen zich als server te gedragen.

De agents zelf zijn licht; het is de code die ze schrijven die steeds opnieuw getest moet worden.

Wat anderen hiervan kunnen leren

Niet iedereen heeft vijf MacBooks liggen, maar de les reikt verder. Wie meerdere agents tegelijk laat programmeren, moet rekenen op meer test- en buildcapaciteit, of dat werk elders onderbrengen. Oude hardware kan daarvoor nuttig zijn in plaats van in een la te liggen. Tegelijk brengt een ontgrendelde, onbeheerde machine risico's mee, vandaar de automatische vergrendeling.

Conclusie

Dit hobbyrek laat zien waar de rekening van programmeren met agents belandt: bij de controle. Hoe sneller code ontstaat, hoe meer tests er nodig zijn. Goed gebruik van agents is daarom ook een kwestie van infrastructuur, niet alleen van een slim model.

▶ YouTube

Ontwikkelaar maakt van vier oude MacBooks een serverrek voor Claude Code 2026

Bronnen:

 

wccftech.com ↗
