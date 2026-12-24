---
titel: "Claude 5.6 garandeert geen geldige JSON meer, en mislukte antwoorden kosten geld"
url: https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html
bron: claude-desktop
kind: claude-desktop
gegenereerd: 2026-12-24T05:28:47
---

© notebookcheck.net

Modellen na Claude 5.5 garanderen geen JSON volgens het schema meer.

De API meldt succes en verstopt de fout in een vlag.

Mislukte antwoorden en onzichtbare denktokens worden wel in rekening gebracht.

Eigen validatie, herhaalpogingen en ruimere tokenlimieten worden noodzaak.

Een belofte die wordt ingetrokken

Gestructureerde uitvoer was een van de aantrekkelijkste beloftes van moderne AI-API's: geef een JSON-schema mee en de uitvoer past erin. Voor ontwikkelaars betekende dat minder controlecode en minder brosse tekstontleding. Anthropic heeft zijn documentatie nu stilletjes aangepast, meldt Notebookcheck: op modellen na Claude 5.5 kan de uitvoer het schema missen. De grens volgt het versienummer, niet de releasedatum, waardoor Claude 5.5, Fable 5.2 en Mythos Preview buiten schot blijven. Schemaverzoeken worden ook niet ongevraagd via een alias naar een nieuwer model geleid. Wie niets wijzigt, merkt dus niets; wie overstapt, wel.

De rekening en de bijwerkingen

Vooral de stille vorm van falen is riskant. Een koppeling die alleen naar de statuscode kijkt, schrijft leeg of half materiaal door naar een database of een vervolgstap. Daar komt de factuur bij: ook mislukte antwoorden kosten geld, net als tekst die Claude vóór zijn JSON of tool-aanroep genereert en nooit terugstuurt. Die onzichtbare tokens tellen mee voor de limiet. Zelfs geldige JSON is niet zonder haken. Anthropic waarschuwt dat nieuwere modellen ontbrekende velden kunnen verzinnen, aangeleverde optionele gegevens negeren of lijsten na één item afbreken. Streaming komt in schokkeriger brokken, met pauzes tot 30 seconden, en met ingebouwde webzoekfunctie verdwijnen de bronvermeldingen.

Een antwoord dat ‘geslaagd’ heet maar niet klopt, is lastiger dan een harde fout: niemand slaat alarm.

Wat teams nu moeten doen

Er staan verbeteringen tegenover. Latere modellen schrappen enkele complexiteitsbeperkingen van 5.5, laten veel meer strikte tools toe en volgen vaste voorinstelwaarden trouwer. Let wel op de compilatie: te veel verschillende schema's kunnen het tijdbudget van een organisatie opmaken, waarna zelfs eerder gecompileerde schema's geblokkeerd raken. Wie naar 5.6 gaat, houdt dus het beste het aantal schema's beperkt, valideert elk antwoord zelf, logt mislukkingen en begroot op herhaalpogingen. Voor de Nederlandse organisaties die AI in administratieve ketens hangen, is dit vooral een herinnering dat een model-upgrade een wijziging in de software is die getest moet worden.

Praktisch: wat in de code hoort

Concreet komt het neer op een paar regels extra per koppeling. Kijk na elk antwoord naar de vlag schema_enforcement_failed, niet alleen naar de statuscode. Parse de JSON en toets hem aan het schema, ook als de vlag ontbreekt, en controleer of verplichte velden niet leeg of verzonnen zijn. Sta een beperkt aantal herhaalpogingen toe, want elke poging kost geld, en stuur hardnekkige gevallen naar een mens of een wachtrij. Batchverwerkingen verdienen extra aandacht: daar staat een kapot antwoord gewoon als geslaagd. Wie de garantie echt nodig heeft, kan voorlopig op Claude 5.5 blijven, dat buiten de wijziging valt.

Conclusie

Anthropic ruilt een harde garantie in voor soepeler gebruik, en legt het controlewerk bij de klant. Dat mag, maar dan hoort een mislukking niet als succes te worden gemeld en niet te worden gefactureerd. Tot dat verandert is de enige verstandige houding: vertrouw geen antwoord dat je niet zelf hebt gecontroleerd.

▶ YouTube

Claude 5.6 garandeert geen geldige JSON meer, en mislukte antwoorden kosten geld 2026

Bronnen:

 

notebookcheck.net ↗
