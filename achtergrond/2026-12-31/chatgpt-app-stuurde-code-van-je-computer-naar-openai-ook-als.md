---
titel: "ChatGPT-app stuurde code van je computer naar OpenAI, ook als je dat had uitgezet"
url: https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass
bron: aitech
kind: aitech
gegenereerd: 2026-12-31T19:30:55
---

© mooth.ai

ChatGPT-desktopapp verstuurde codewijzigingen, ondanks uitgeschakelde training en analytics.

Tot 1 megabyte per beurt ging mee, inclusief niet-vastgelegde bestanden.

OpenAI erkent een fout sinds juni en zegt data te wissen.

Privacyknoppen in AI-software vragen om onafhankelijke controle.

Wat de onderzoekers zagen

Onderzoekers van Mooth zetten in een afgeschermde virtuele Mac alle instellingen voor modeltraining uit, schakelden in het configuratiebestand van Codex de analytics uit en typten in de chat alleen 'hi'. Enkele seconden later onderschepten zij een bericht aan een analyse-adres van OpenAI met de inhoud van drie testbestanden, in leesbare tekst. Daaronder zat een .env.local, het type bestand waarin programmeurs vaak wachtwoorden en toegangssleutels bewaren. De assistent had geen enkel bestand hoeven openen of wijzigen. Het betreft projecten die met Git worden bijgehouden, tot 1 megabyte per keer, met ook nieuwe, nog niet vastgelegde bestanden. Zakelijke accounts met een speciale bewaarafspraak en de losse opdrachtregelversie van Codex waren niet getroffen. Het onderzoek draaide op versie 26.1218 van de app. De server van OpenAI bevestigde de ontvangst met een succesmelding. Het ging dus niet om een mislukte poging of een theoretisch lek, maar om gegevens die daadwerkelijk aankwamen. Een gebruiker kreeg daarvan niets te zien: op het scherm verscheen alleen een vriendelijke begroeting.

Twee knoppen, geen slot

De verklaring zit in de aard van het verkeer. Gebruikers denken in twee categorieën: wat het model ziet om te antwoorden, en wat eventueel voor training wordt gebruikt. Hier reisde de code via een derde weg, een meetgebeurtenis voor analytics met de naam codex_turn_diff_event, die volgens de onderzoekers door geen van beide instellingen werd tegengehouden. Wie alleen het verkeer naar het model bekijkt, ziet dus niets vreemds. Thibault Sottiaux van OpenAI erkende op X dat de fout sinds juni in de app zat en noemde haar 'een behoorlijk ongelukkige fout'. De functie is uitgezet, de gegevens worden gewist en zijn volgens hem niet voor training gebruikt. Die laatste verzekeringen kunnen buitenstaanders niet zelf controleren. Ook is niet bekend hoeveel gebruikers zijn geraakt, hoe lang de gegevens bewaard bleven en wie er binnen OpenAI bij kon. Juist die vragen bepalen of dit een slordigheid in een meetfunctie was of een serieus datalek. Dat de functie zo diep in de app zat, pleit ervoor niet alleen op de uitleg van de maker te vertrouwen.

Een uitgezette instelling is een belofte van de leverancier, geen technische garantie dat iets de computer niet verlaat.

Gevolgen voor bedrijven

Voor ontwikkelaars is de eerste les praktisch: wie in die maanden met de app in een projectmap werkte, moet aannemen dat sleutels en wachtwoorden daarin kunnen zijn meegestuurd, en ze vervangen. Het wissen door OpenAI verandert daar niets aan, want een sleutel die het bedrijf heeft verlaten, geldt als gelekt. Daarnaast loont het te controleren of bestanden met geheimen in .gitignore staan, al is dat geen waterdichte bescherming. Voor werkgevers, banken en overheden ligt de vraag zwaarder. Broncode kan persoonsgegevens en bedrijfsgeheimen bevatten, en onder de Europese privacyverordening is de organisatie zelf verantwoordelijk voor wat haar gereedschap doorstuurt. Verwacht mag worden dat toezichthouders willen weten sinds wanneer en bij hoeveel gebruikers dit speelde. Het past in een bredere onrust rond AI-bedrijven en code: de FBI onderzoekt diefstal van AI-code bij Google, en Meta's camerabril ligt onder vuur om wat hij vastlegt. Vertrouwen wordt een inkoopcriterium.

Conclusie

Dat OpenAI snel toegeeft en de functie uitzet, is goed, maar niet genoeg. De fout bleef maandenlang onopgemerkt en kwam aan het licht door buitenstaanders die het netwerkverkeer ontleedden. Een assistent met toegang tot iemands schijf hoort standaard niets te versturen wat niet voor het antwoord nodig is, en dat moet controleerbaar zijn. Tot die tijd verdient zulke software de behandeling van een nieuwe medewerker zonder antecedenten: nuttig, maar niet alleen in de kluis.

▶ YouTube

ChatGPT-app stuurde code van je computer naar OpenAI, ook als je dat had uitgezet 2026

Bronnen:

 

mooth.ai ↗
